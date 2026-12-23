---
title: "Testing Required PXE Booting without the OS Deployment"
date: "2015-04-08T15:50:27-07:00"
lastmod: "2015-04-08T16:08:38-07:00"
url: "/2015/04/08/testing-required-pxe-booting-without-the-os-deployment/"
slug: "testing-required-pxe-booting-without-the-os-deployment"
wp_id: 205
categories: ["1E", "ConfigMgr", "OSD"]
tags: ["1E", "ConfigMgr", "OSD", "PXE", "PXE Everywhere", "PXE Lite"]
description: "If you have ever had the need to test the PXE booting capabilities using System Center 2012 Configuration Manager using a Required Deployment, but did not want the OS Deployment part, then this blog is for you. With..."
comments: true
---

<p><a href="/wp-content/uploads/2015/04/network-windows-client-icon1.png"><img loading="lazy" style="display:inline;" title="Network-Windows-Client-icon" src="/wp-content/uploads/2015/04/network-windows-client-icon_thumb1.png" alt="Network-Windows-Client-icon" width="73" height="73" /></a></p>
<p>If you have ever had the need to test the PXE booting capabilities using System Center 2012 Configuration Manager using a Required Deployment, but did not want the OS Deployment part, then this blog is for you.  With Available Deployments, the user has to press an additional key to get the system to PXE boot.  Once the system boots into WinPE, the wizard is displayed with the list of available Task Sequences.  This makes it nice and easy to test PXE booting functionality and network connectivity of your boot image without starting an actual Task Sequence.  However, with a Required Deployment, no additional key press is required and when you are in WinPE, it is off to the races.  Not a big deal if you are testing on virtual machines, but what if you want to test on a new physical device that you need to roll out and you do not want to go through the whole OSD process?</p>
<p>You could simply put a pause in the beginning of a full Task Sequence, but why bother since there is likely more policies that need to be download.  Also, why take the risk?  Here is a simple three step Task Sequence that you can use to do all of the Required (and Available) PXE boot testing without the OS Deployment.</p>
<p>Start by creating a new custom task sequence and add the boot image you want to test with under the Advanced tab of the Task Sequence Properties:</p>
<p><a href="/wp-content/uploads/2015/04/01-required-pxe.jpg"><img loading="lazy" style="background-image:none;padding-top:0;padding-left:0;display:inline;padding-right:0;border-width:0;" title="01 Required PXE" src="/wp-content/uploads/2015/04/01-required-pxe_thumb.jpg" alt="01 Required PXE" width="369" height="387" border="0" /></a></p>
<p>Next, edit the Task Sequence and add a Apply Operating System Image step, selecting an existing image package.  This step is required to make CM think that it is an OSD Task Sequence.</p>
<p><a href="/wp-content/uploads/2015/04/02-required-pxe.jpg"><img loading="lazy" style="background-image:none;padding-top:0;padding-left:0;display:inline;padding-right:0;border-width:0;" title="02 Required PXE" src="/wp-content/uploads/2015/04/02-required-pxe_thumb.jpg" alt="02 Required PXE" width="371" height="336" border="0" /></a></p>
<p>Click on the Options tab in order to create a condition so that the step will always evaluate to false.  This can be done by testing for a Task Sequence variable name NEVERTRUE equals TRUE (or if you want to mess with your coworker you can use their NAME equals AWESOME – but just in case they really are awesome you might not want to do this <img class="wlEmoticon wlEmoticon-smile" src="/wp-content/uploads/2015/04/wlemoticon-smile.png" alt="Smile" />):</p>
<p><a href="/wp-content/uploads/2015/04/03-required-pxe.jpg"><img loading="lazy" style="background-image:none;padding-top:0;padding-left:0;display:inline;padding-right:0;border-width:0;" title="03 Required PXE" src="/wp-content/uploads/2015/04/03-required-pxe_thumb.jpg" alt="03 Required PXE" width="373" height="338" border="0" /></a></p>
<p>Create a second step using the Run Command Line step so the TS will pause.  Having this pause is useful when multi-tasking and you look away and miss it.  It also gives you the option to do other cool stuff like dump the Task Sequence variables.  Enter the following for the command line: cmd.exe /c &#8220;start /wait cmd.exe&#8221;<br />
(Be careful of “smart” quotes if copy and pasting.)</p>
<p><a href="/wp-content/uploads/2015/04/04-required-pxe.jpg"><img loading="lazy" style="background-image:none;padding-top:0;padding-left:0;display:inline;padding-right:0;border-width:0;" title="04 Required PXE" src="/wp-content/uploads/2015/04/04-required-pxe_thumb.jpg" alt="04 Required PXE" width="376" height="340" border="0" /></a></p>
<p>Set continue on error on the Options tab.</p>
<p><a href="/wp-content/uploads/2015/04/05-required-pxe.jpg"><img loading="lazy" style="background-image:none;padding-top:0;padding-left:0;display:inline;padding-right:0;border-width:0;" title="05 Required PXE" src="/wp-content/uploads/2015/04/05-required-pxe_thumb.jpg" alt="05 Required PXE" width="380" height="344" border="0" /></a></p>
<p>Create a third step using the Run Command Line step so the TS will reboot WinPE.  Enter the following for the command line: wpeutil reboot<br />
Set continue on error on the Options tab on this step as well.</p>
<p><a href="/wp-content/uploads/2015/04/06-required-pxe.jpg"><img loading="lazy" style="background-image:none;padding-top:0;padding-left:0;display:inline;padding-right:0;border-width:0;" title="06 Required PXE" src="/wp-content/uploads/2015/04/06-required-pxe_thumb.jpg" alt="06 Required PXE" width="382" height="346" border="0" /></a></p>
<p>Save your changes and then then test it by creating a Required Deployment to a <strong>test</strong> collection to enjoy non destructive Required PXE Booting!</p>
<p>Originally posted on <a href="/">http://miketerrill.net/</a></p>
