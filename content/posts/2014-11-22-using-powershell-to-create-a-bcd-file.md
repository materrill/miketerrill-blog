---
title: "Using PowerShell to Create a BCD File"
date: "2014-11-22T09:09:06-07:00"
lastmod: "2015-09-03T08:45:51-07:00"
url: "/2014/11/22/using-powershell-to-create-a-bcd-file/"
slug: "using-powershell-to-create-a-bcd-file"
wp_id: 152
categories: ["1E", "ConfigMgr", "OSD", "PowerShell"]
tags: ["1E", "BCD", "ConfigMgr", "MDT", "Microsoft Deployment Toolkit", "Nomad", "OSD", "PowerShell", "PXE", "PXE Everywhere", "PXE Lite", "Windows PowerShell"]
description: "Recently, I was curious to see if I could get 1E PXE Everywhere (included with 1E Nomad) to boot a MDT Lite Touch boot image. Since PXE Everywhere integrates with System Center Configuration Manager, it automatically..."
comments: true
---

<p>Recently, I was curious to see if I could get <a href="http://www.1e.com/nomad-windows-software-deployment/new-release-nomad5.5/" target="_blank">1E PXE Everywhere</a> (included with 1E Nomad) to boot a MDT Lite Touch boot image.  Since PXE Everywhere integrates with System Center Configuration Manager, it automatically creates the necessary BCD files based on the ConfigMgr boot images.  So that left me with using the command line utility bcdedit to generate the BCD file that I needed for the MDT Boot Image.  Not that there is anything wrong with bcdedit, it just requires a bit of typing out long commands.  It returns a GUID when the OSLOADER is create that then needs to be used in some of the follow up commands.  This is where I thought it would be nice to have a simple PowerShell cmdlet to do it for me &#8211; the only problem is one does not currently exist.  So after a bit of playing around with the syntax, I came up with the following function below.  It still calls bcdedit, but because of the way PowerShell uses certain characters, it is necessary to use various escape techniques.</p>
<p>This is a quick script to get the job done, so there is not any type of error handling or logging.  Also, I follow the PXE Everywhere naming convention of boot.xxxxx.bcd, so feel free to modify the script to your needs or preferences.</p>
<pre class="brush: powershell; notranslate">
#Create-BCD
#Author: Mike Terrill
#Version 1.0

#Disclaimer:
#Your use of these example scripts or cmdlets is at your sole risk. This information is provided “as-is”, without any warranty, whether express or implied, of accuracy,
#completeness, fitness for a particular purpose, title or non-infringement. I shall not be liable for any damages you may sustain by using these examples, whether direct,
#indirect, special, incidental or consequential.

#Usages:
#Create-BCD Name Platform TFTPBlockSize
#Example:
#Create-BCD LiteTouchPE x64 8192
#Will create a BCD file called boot.LiteTouchPE_x64.bcd with a TFTPBlockSize of 8192

function Create-BCD {
    &#x5B;CmdletBinding()]
    param (
    &#x5B;Parameter(Mandatory=$true,ValueFromPipeline=$true)]&#x5B;string]$Name,
    &#x5B;Parameter(Mandatory=$true,ValueFromPipeline=$true)]&#x5B;string]$Platform,
    &#x5B;Parameter(Mandatory=$true,ValueFromPipeline=$true)]&#x5B;int]$TFTPBlockSize
    )

    $ImageName = $Name + &quot;_&quot; + $Platform
    $BCDFileName = &quot;boot.$ImageName.bcd&quot;
    bcdedit /createstore $BCDFileName
    bcdedit /store $BCDFileName /create &quot;{bootmgr}&quot;
    bcdedit /store $BCDFileName /set --%{bootmgr} description &quot;Boot Manager&quot;
    bcdedit /store $BCDFileName /set --%{bootmgr} fontpath \Boot\Fonts
    bcdedit /store $BCDFileName /create --%{ramdiskoptions} /d &quot;Windows PE&quot;
    bcdedit /store $BCDFileName /set --%{ramdiskoptions} ramdisksdidevice boot
    bcdedit /store $BCDFileName /set --%{ramdiskoptions} ramdisksdipath \boot.sdi
    #Grab the output that contains the GUID
    $x = bcdedit /store $BCDFileName /create /d &quot;$ImageName&quot; /application OSLOADER
    $GUID = $x|%{$_.split(' ')&#x5B;2]}
    bcdedit /store $BCDFileName /default $GUID
    cmd /c &quot;bcdedit /store $BCDFileName /set {default} device ramdisk=&#x5B;boot]\Images\$ImageName\boot.$ImageName.wim,{ramdiskoptions}&quot;
    cmd /c &quot;bcdedit /store $BCDFileName /set {default} osdevice ramdisk=&#x5B;boot]\Images\$ImageName\boot.$ImageName.wim,{ramdiskoptions}&quot;
    bcdedit /store $BCDFileName /set --%{default} systemroot \WINDOWS
    bcdedit /store $BCDFileName /set --%{default} winpe Yes
    bcdedit /store $BCDFileName /set --%{default} detecthal Yes
    cmd /c &quot;bcdedit /store $BCDFileName /set {ramdiskoptions} ramdisktftpblocksize $TFTPBlockSize&quot;
    }
</pre>
<p>Using the example inputs will generate the following output (bcdedit /store boot.LiteTouchPE_x64.bcd /enum all):</p>
<pre class="brush: powershell; notranslate">
Windows Boot Manager
--------------------
identifier              {bootmgr}
description             Boot Manager
fontpath                \Boot\Fonts
default                 {default}

Windows Boot Loader
-------------------
identifier              {default}
device                  ramdisk=&#x5B;boot]\Images\LiteTouchPE_x64\boot.LiteTouchPE_x64.wim,{ramdiskoptions}
description             LiteTouchPE_x64
osdevice                ramdisk=&#x5B;boot]\Images\LiteTouchPE_x64\boot.LiteTouchPE_x64.wim,{ramdiskoptions}
systemroot              \WINDOWS
detecthal               Yes
winpe                   Yes

Setup Ramdisk Options
---------------------
identifier              {ramdiskoptions}
description             Windows PE
ramdisksdidevice        boot
ramdisksdipath          \boot.sdi
ramdisktftpblocksize    8192

</pre>
<p>And if you were wondering if I got 1E PXE Everywhere to boot a MDT LiteTouch boot image &#8211; the answer is absolutely!</p>
<p>Originally posted on <a href="/">http://miketerrill.net/</a></p>
