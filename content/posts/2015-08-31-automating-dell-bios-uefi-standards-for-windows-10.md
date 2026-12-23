---
title: "Automating Dell BIOS-UEFI Standards for Windows 10"
date: "2015-08-31T00:30:12-07:00"
lastmod: "2016-05-25T20:56:33-07:00"
url: "/2015/08/31/automating-dell-bios-uefi-standards-for-windows-10/"
slug: "automating-dell-bios-uefi-standards-for-windows-10"
wp_id: 347
categories: ["1E", "ConfigMgr", "OSD", "Windows 10"]
tags: ["1E", "CCTK", "ConfigMgr", "Dell", "MDT", "Microsoft Deployment Toolkit", "Nomad", "OSD", "PXE", "PXE Everywhere", "PXE Lite", "SecureBoot", "UEFI", "Win10", "Windows 10", "WinPE"]
description: "If you are starting to deploy Windows 10 (or are currently deploying Windows 8/8.1), then now is the time to make the switch to UEFI. A system needs to be configured for UEFI (without Compatibility Support Module..."
comments: true
---

<p><a href="/wp-content/uploads/2015/08/uefi_logo.png"><img loading="lazy" style="background-image:none;padding-top:0;padding-left:0;display:inline;padding-right:0;border:0;" title="Uefi_logo" src="/wp-content/uploads/2015/08/uefi_logo_thumb.png" alt="Uefi_logo" width="156" height="179" border="0" /></a></p>
<p>If you are starting to deploy Windows 10 (or are currently deploying Windows 8/8.1), then now is the time to make the switch to UEFI.  A system needs to be configured for UEFI (without Compatibility Support Module being enabled) in order to take advantage of Secure Boot (and other Windows 10 security features like Device Guard).  Secure Boot prevents loading of drivers and OS loaders that are not signed with a certified digital signature, thus preventing malware and root kits that alter the boot process.</p>
<p>The first version of Windows that support Secure Boot was Windows 8 and Windows Server 2012.  If you were one of the many companies that either skipped Windows 8/8.1 or only deployed it in limited quantities, then chances are you deployed your systems for legacy BIOS mode.  This means that your Windows 7 systems have MBR partitioned disks and in order to make the switch to UEFI, these systems need to be re-partitioned.  This is one of the limitations of using the Windows 10 In-place upgrade method, as it does not support changing the disk partitioning structure.  The quickest approach to getting to Windows 10 is the In-place upgrade path and it might make sense to do this on the systems that qualify.  For the ones that don&#8217;t (including brand new systems), then you definitely want to start configuring them for UEFI and Secure Boot <strong>now</strong>!</p>
<p>In my previous post, <a href="/2015/08/24/how-to-create-a-dell-command-configure-package-in-configmgr/" target="_blank">How to create a Dell Command-Configure Package in ConfigMgr</a>, I showed how you could set up the Dell Command-Configure Package in order to use it in OSD Task Sequences.  Now, I am going to show you an example on how it can be used in WinPE via PXE boot (of course, I use <strong><a href="http://www.1e.com/blogs/2015/08/21/1e-nomad-6-0-launches-today/" target="_blank">1E PXE Everywhere 3.0</a></strong> which is part of <strong><a href="http://www.1e.com/nomad-windows-software-deployment/" target="_blank">Nomad 6.0</a></strong>) to enforce these standards.  This will not only increase standardization in your environment, but also prevent costly mistakes made by manual processes.</p>
<p>The first thing we need to do is create a custom Task Sequence.  For this example, I am going to give it the name of <strong>BIOS-UEFI Configuration for Windows 10</strong>.</p>
<p><a href="/wp-content/uploads/2015/08/001-create-ts.jpg"><img loading="lazy" style="background-image:none;padding-top:0;padding-left:0;display:inline;padding-right:0;border:0;" title="001 Create TS" src="/wp-content/uploads/2015/08/001-create-ts_thumb.jpg" alt="001 Create TS" width="244" height="226" border="0" /></a></p>
<p><strong>NOTE</strong>: This Task Sequence example will only work on systems that already have a formatted disk.  We will cover handling bare disks at another time.</p>
<p>Once created, edit the Task Sequence.  For those of you using Nomad, create the <strong>Set Nomad as Download Program</strong> (new in Nomad 6.0) and <strong>Install and Configure Nomad in Windows PE</strong> as the first two steps.  Otherwise, add an <strong>Apply Operating System Image</strong> step called <strong>Dummy Step to trick CM </strong>and put a Task Sequence variable condition on the step so that the TS variable <strong>NEVERTRUE</strong> equals <strong>TRUE</strong>.</p>
<p><a href="/wp-content/uploads/2015/08/002-nevertrue-equals-true.jpg"><img loading="lazy" style="background-image:none;padding-top:0;padding-left:0;display:inline;padding-right:0;border:0;" title="002 NeverTrue equals True" src="/wp-content/uploads/2015/08/002-nevertrue-equals-true_thumb.jpg" alt="002 NeverTrue equals True" width="244" height="221" border="0" /></a></p>
<p>This is very important for two reasons &#8211; 1. it will make CM set this as an OSD TS so that we can boot into WinPE and run it, 2. the condition will always evaluate to false and allow the step to be skipped (cause we really do not want to apply an OS image yet).</p>
<p>Next, add a Group called <strong>Dell BIOS-UEFI Configuration </strong>and put a WMI condition on the group with the following query:</p>
<pre class="brush: powershell; notranslate">

Select * From Win32_ComputerSystem WHERE Manufacturer LIKE &quot;%DELL%&quot;

</pre>
<p><a href="/wp-content/uploads/2015/08/003-dell-group-conditions.jpg"><img loading="lazy" style="background-image:none;padding-top:0;padding-left:0;display:inline;padding-right:0;border:0;" title="003 Dell Group conditions" src="/wp-content/uploads/2015/08/003-dell-group-conditions_thumb.jpg" alt="003 Dell Group conditions" width="244" height="221" border="0" /></a></p>
<p>This way it will only apply to Dell systems if you use other OEMs in your environment and it will make it easier to copy and paste into other Task Sequences.</p>
<p>Each of the following steps in this group will be <strong>Run Command Line</strong> steps that reference the Package <strong>Dell Command-Configure-WinPE 3.1.0.250</strong>.  I have split out each of the steps in order to make the solution modular.  In other words, not all settings may apply to all Dell models and conditions can be set on the individual steps accordingly.  So, be sure to test against all models that you support.  Another reason for splitting out the steps is that you will get output from each of the commands.  I have included steps that will attempt to get the current setting prior to the step that actually sets the value.  Some of the output can be read from the status messages that are sent back to ConfigMgr, while others will only be reflected in the smsts.log.  For the steps that get the current values, I have made those &#8216;continue on error&#8217; in order to prevent the Task Sequence from failing from non-zero return values.  Getting the Secure Boot value is one that returns a non-zero exit code (along with the text &#8220;The option &#8216;secureboot&#8217; is not enabled&#8221;, if it is not enabled) and will cause the Task Sequence to fail at that point.  In other words, we do not care if it fails reading a value, but we do care if it fails setting a value.</p>
<p>Also, these settings are ones that I would set, so please research each one using the Dell Command-Configure documentation and set the values that work for your environment.</p>
<p>Here is a list of the settings:<br />
<strong>NOTE</strong>: each of the commands use a double dash, which is hard to see from the screen shots.</p>
<pre class="brush: powershell; notranslate">

Name: Install Dell HAPI Drivers
Command line: HAPIInstall.cmd

Name: Current Active Boot List
Command line: cctk.cmd bootorder --activebootlist

Name: Enable UEFI
Command line: cctk.cmd bootorder --activebootlist=uefi

Name: Current Legacy ROM Setting
Command line: cctk.cmd --legacyorom

Name: Disable Legacy ROMs
Command line: cctk.cmd --legacyorom=disable

Name: Current Secure Boot Setting
Command line: cctk.cmd --secureboot

Name: Enable Secure Boot
Command line: cctk.cmd --secureboot=enable

Name: Current Wake On Lan Setting
Command line: cctk.cmd --wakeonlan

Name: Enable Wake On Lan
Command line: cctk.cmd --wakeonlan=enable

Name: Current UEFI PXE Setting
Command line: cctk.cmd --uefinwstack

Name: Enable UEFI Network Stack
Command line: cctk.cmd --uefinwstack=enable

Name: Current SATA-RAID Setting
Command line: cctk.cmd --embsataraid

Name: Set SATA Operation - AHCI
Command line: cctk.cmd --embsataraid=ahci

Name: Set PXE Boot on next boot
Command line: cctk.cmd --forcepxeonnextboot=enable

</pre>
<p><a href="/wp-content/uploads/2015/08/004-enable-uefi.jpg"><img loading="lazy" style="background-image:none;padding-top:0;padding-left:0;display:inline;padding-right:0;border:0;" title="004 Enable UEFI" src="/wp-content/uploads/2015/08/004-enable-uefi_thumb.jpg" alt="004 Enable UEFI" width="244" height="221" border="0" /></a></p>
<p>Outside of the Dell BIOS-UEFI Configuration Group, I put a Run Command Line step called <strong>Pause</strong> with the condition that the Task Sequence variable <strong>PAUSE</strong> equals <strong>TRUE</strong>.  This is useful for testing and/or troubleshooting as it will launch a command line and prevent the Task Sequence from finishing.  Simply put the <strong>PAUSE </strong>variable on either the collection targeted or a device that is being tested.</p>
<p>The last step is a Set Task Sequence Variable step called <strong>Restart WinPE</strong>.  This sets the Task Sequence variable <strong>SMSTSPostAction</strong> to the value <strong>wpeutil reboot</strong>.  This allows the Task Sequence to finish cleanly.</p>
<p>Hopefully you have found this information useful and it gets you well on your way for standardizing your environment&#8217;s BIOS-UEFI settings. By making the change to UEFI, it will allow you to take full advantage of the security features in Windows 10.  Now when you boot into WinPE and run the OSD Task Sequence wizard, it will detect that the system is running UEFI (_SMSTSBootUEFI = TRUE) and the disk will be partitioned and formatted accordingly.</p>
<p>You can also download an export of the Task Sequence (updated for CM 1511) here: <a href="https://onedrive.live.com/redir?resid=2563481D97B29297!79424&amp;authkey=!AB9lNOgQatR0Mf8&amp;ithint=file%2czip" target="_blank">Dell BIOS-UEFI Configuration for Windows 10 x64.zip</a></p>
<p>Originally posted on <a href="/">http://miketerrill.net/</a></p>
