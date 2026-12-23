---
title: "How to create a Dell Command-Configure Package in ConfigMgr"
date: "2015-08-24T00:30:50-07:00"
lastmod: "2015-08-23T10:47:18-07:00"
url: "/2015/08/24/how-to-create-a-dell-command-configure-package-in-configmgr/"
slug: "how-to-create-a-dell-command-configure-package-in-configmgr"
wp_id: 339
categories: ["ConfigMgr", "OSD"]
tags: ["CCTK", "ConfigMgr", "Dell", "MDT", "Microsoft Deployment Toolkit", "OSD", "PXE", "PXE Everywhere", "PXE Lite", "SecureBoot", "UEFI", "Win10", "Windows 10", "WinPE"]
description: "Dell recently released the Dell Command | Configure utility (previously known as the Dell Client Configuration Toolkit – CCTK) that allows IT Pros to configure and manage Dell Enterprise client systems. The latest..."
comments: true
---

<p><a href="/wp-content/uploads/2015/08/000-logo.jpg"><img loading="lazy" style="background-image:none;padding-top:0;padding-left:0;display:inline;padding-right:0;border:0;" title="000 Logo" src="/wp-content/uploads/2015/08/000-logo_thumb.jpg" alt="000 Logo" width="244" height="46" border="0" /></a></p>
<p>Dell recently released the Dell Command | Configure utility (previously known as the Dell Client Configuration Toolkit &#8211; CCTK) that allows IT Pros to configure and manage Dell Enterprise client systems.  The latest release (version 3.1 at the time of this blog) includes support for Windows 10 and WinPE 10.  The Command | Configure utility can be used to enable and standardize BIOS settings automatically across the enterprise, yielding a consistent, standard environment.  Now that <strong>Windows 10</strong> is here, organizations are going to want to configure UEFI as the default so that they can leverage features like <strong>Secure Boot</strong> and <strong>Device Guard</strong>.</p>
<p>Like the CCTK, there is a GUI component and a command line component that can be installed.  For this post, I am going to show you how to create a basic Package that can be used as part of an OSD Task Sequence under WinPE.</p>
<p>The first thing you need to do is download from <a href="http://en.community.dell.com/techcenter/enterprise-client/w/wiki/7532.dell-command-configure" target="_blank">here</a> (or search on Dell Command Configure) and install it on a Dell system that is already running Windows 7/8/8.1/10.</p>
<p>Next create a directory on your ConfigMgr Package repository share where you store the source files for your ConfigMgr Packages (for example \\ContentSource\Packages\Dell\Command-Configure-WinPE\3.1.0.250).</p>
<p>Locate the install directory and copy the X86 and X86_64 sub folders to the Package share.  On an x64 system, the default location is C:\Program Files (x86)\Dell\Command Configure.</p>
<p><a href="/wp-content/uploads/2015/08/001-install-directory.jpg"><img loading="lazy" style="background-image:none;padding-top:0;padding-left:0;display:inline;padding-right:0;border:0;" title="001 Install Directory" src="/wp-content/uploads/2015/08/001-install-directory_thumb.jpg" alt="001 Install Directory" width="315" height="90" border="0" /></a></p>
<p>Create a file in the root of the Package directory called cctk.cmd.  Use the following for the contents of the file:</p>
<pre class="brush: powershell; notranslate">

@ECHO OFF

set cmdline=%*

ECHO == Seting BIOS Settings ==

REM Determine Arch
IF &quot;%PROCESSOR_ARCHITECTURE%&quot; == &quot;AMD64&quot; GOTO :X64
GOTO X86

:X64
SET CCTKPath=&quot;x86_64&quot;
GOTO RunCCTK

:X86
SET CCTKPath=&quot;x86&quot;
GOTO RunCCTK

:RunCCTK
ECHO --Running command %CCTKPath%\cctk.exe %CMDLINE%
%CCTKPath%\cctk.exe %CMDLINE%

EXIT /B %errorlevel%

</pre>
<p>Next, create another file in the root of the Package directory called HAPIInstall.cmd.  Use the following for the contents of the file:</p>
<pre class="brush: powershell; notranslate">

@echo off
REM Determine Arch
IF &quot;%PROCESSOR_ARCHITECTURE%&quot; == &quot;AMD64&quot; GOTO :X64
GOTO X86

:X64
x86_64\hapi\hapint.exe -i -k C-C-T-K -p &quot;hapint.exe&quot;
GOTO END

:X86
x86\hapi\hapint.exe -i -k C-C-T-K -p &quot;hapint.exe&quot;
GOTO END

:END

</pre>
<p>Both of these files handle the logic to install either x86 or x64 based on the currently detected platform.  The final Package source directory should look like the following:</p>
<p><a href="/wp-content/uploads/2015/08/002-package-source-directory.jpg"><img loading="lazy" style="background-image:none;padding-top:0;padding-left:0;display:inline;padding-right:0;border:0;" title="002 Package Source Directory" src="/wp-content/uploads/2015/08/002-package-source-directory_thumb.jpg" alt="002 Package Source Directory" width="318" height="76" border="0" /></a></p>
<p>Create a Package in ConfigMgr like you normally would and distribute to the Distribution Points.  A Program is not required, so that can be skipped.</p>
<p>In an upcoming post, I will show how this can be used in an OSD Task Sequence.</p>
<p>Originally posted on <a href="/">http://miketerrill.net</a></p>
