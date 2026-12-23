---
title: "How to create a HP BiosConfiguration Utility Package in ConfigMgr"
date: "2016-03-21T06:15:42-07:00"
lastmod: "2016-03-21T06:15:42-07:00"
url: "/2016/03/21/how-to-create-a-hp-biosconfiguration-utility-package-in-configmgr/"
slug: "how-to-create-a-hp-biosconfiguration-utility-package-in-configmgr"
wp_id: 410
categories: ["ConfigMgr", "OSD", "Windows 10"]
tags: ["BIOS", "ConfigMgr", "Hewlett-Packard", "HP", "MDT", "Microsoft Deployment Toolkit", "OSD", "PXE", "PXE Everywhere", "PXE Lite", "SecureBoot", "UEFI", "Win10", "Windows 10", "WinPE"]
description: "HP has a utility that is similar to the Dell’s Command | Configure utility (see How to create a Dell Command-Configure Package in ConfigMgr) called the HP BIOS Configuration Utility that allows for reading and..."
comments: true
---

<p><a href="/wp-content/uploads/2016/01/01-hp-logo.jpg" rel="attachment wp-att-415"><img loading="lazy" data-attachment-id="415" data-orig-size="530,77" class="alignnone size-medium wp-image-415" src="/wp-content/uploads/2016/01/01-hp-logo.jpg" alt="01 HP Logo" width="300" height="44" sizes="auto, (max-width: 300px) 100vw, 300px" /></a></p>
<p>HP has a utility that is similar to the Dell&#8217;s Command | Configure utility (see How to create a Dell Command-Configure Package in ConfigMgr) called the HP BIOS Configuration Utility that allows for reading and setting BIOS/UEFI values on HP systems. The latest release (version 4.0.13.1 at the time of this blog post) can be found on the <a href="http://www8.hp.com/us/en/ads/clientmanagement/download.html" target="_blank">HP Client Management Solutions </a>page in the Download Library. The HP BIOS Configuration Utility can be used to enable and standardize BIOS/UEFI settings automatically across the enterprise, yielding a consistent, standard environment. Now that Windows 10 is here, organizations are going to want to configure UEFI as the default so that they can leverage features like Secure Boot, Device Guard and Credential Guard.</p>
<p>The HP BIOS Configuration Utility is only command line (in other words, there is not a GUI component like Dell&#8217;s Command | Configure utility). However, the HP BIOS Configuration Utility can output an answer file that can then be used to apply to other systems. For this post, I am going to show you how to create a basic ConfigMgr Package that can be used as part of an OSD Task Sequence</p>
<p>The first thing you need to do is download it from the <a href="http://www8.hp.com/us/en/ads/clientmanagement/download.html" target="_blank">HP Client Management Solutions </a>page (or search on HP BIOS Configuration Utility) and install it on a HP system.</p>
<p>Next, create a directory on your ConfigMgr Package repository share where you store the source files for your ConfigMgr Packages (for example \\ContentSource\Packages\HP\BIOS Configuration Utility-WinPE\4.0.13.1).</p>
<p>Locate the install directory and copy the contents of the installation directory (minus the link to the User&#8217;s Guide) to the Package share. On a x64 system, the default install location is C:\Program Files (x86)\Hewlett-Packard\BIOS Configuration Utility.</p>
<p><a href="/wp-content/uploads/2016/01/01-default-install-directory.jpg" rel="attachment wp-att-412"><img loading="lazy" data-attachment-id="412" data-orig-size="511,196" class="alignnone wp-image-412" src="/wp-content/uploads/2016/01/01-default-install-directory.jpg" alt="01 Default Install Directory" width="386" height="148" sizes="auto, (max-width: 386px) 100vw, 386px" /></a></p>
<p>Create a file in the root of the Package directory called BCU.cmd. Use the following for the contents of the file:</p>
<pre class="brush: powershell; notranslate">
@ECHO OFF

set cmdline=%*

ECHO == Seting BIOS Settings ==
 
REM Determine Arch
IF &quot;%PROCESSOR_ARCHITECTURE%&quot; == &quot;AMD64&quot; GOTO :X64
GOTO X86
 
:X64
SET BCU=&quot;BiosConfigUtility64.exe&quot;
GOTO RunBCU
 
:X86
SET BCU=&quot;BiosConfigUtility.exe&quot;
GOTO RunBCU
 
:RunBCU
ECHO --Running command %BCU% %CMDLINE%
%BCU% %CMDLINE%
 
EXIT /B %errorlevel%

</pre>
<p>This file handles the logic to run the correct exe based on the currently detected platform. The final Package source directory should look like the following:</p>
<p><a href="/wp-content/uploads/2016/01/02-hp-bios-config-package-source-directory.jpg" rel="attachment wp-att-413"><img loading="lazy" data-attachment-id="413" data-orig-size="677,176" class="alignnone wp-image-413" src="/wp-content/uploads/2016/01/02-hp-bios-config-package-source-directory.jpg" alt="02 HP BIOS Config Package Source Directory" width="412" height="107" sizes="auto, (max-width: 412px) 100vw, 412px" /></a></p>
<p>Create a Package in ConfigMgr like you normally would and distribute it to the Distribution Points. A Program is not required, so that can be skipped.</p>
<p>In a future post, I will show how this can be used in an OSD Task Sequence.</p>
<p>Originally posted on <a href="/">http://miketerrill.net</a></p>
