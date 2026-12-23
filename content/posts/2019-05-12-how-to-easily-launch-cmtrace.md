---
title: "How to easily launch CMTrace"
date: "2019-05-12T20:39:13-07:00"
lastmod: "2019-05-12T20:39:13-07:00"
url: "/2019/05/12/how-to-easily-launch-cmtrace/"
slug: "how-to-easily-launch-cmtrace"
wp_id: 1148
categories: ["ConfigMgr", "OSD", "PowerShell", "Windows 10"]
tags: ["CB", "CMTrace", "ConfigMgr", "OSD", "PowerShell", "Win10", "Windows 10", "Windows PowerShell"]
description: "Over the years I have gotten in the habit of dropping CMTrace.exe into the System32 directory so that it is in the path and easy to launch. I had also been adding it to WinPE since before it was called CMTrace. In..."
comments: true
---

<p>Over the years I have gotten in the habit of dropping CMTrace.exe into the System32 directory so that it is in the path and easy to launch. I had also been adding it to WinPE since before it was called CMTrace. In Configuration Manager Current Branch 1802, the ConfigMgr Team granted one of my UserVoice items and starting in that release it is automatically added to WinPE and can be launched from the command prompt:</p>
<p><a href="https://docs.microsoft.com/en-us/sccm/osd/get-started/manage-boot-images" target="_blank" rel="noopener">Manage boot images with Configuration Manager<img loading="lazy" data-attachment-id="1149" data-orig-size="880,200" class="alignnone size-large wp-image-1149" src="/wp-content/uploads/2019/05/001-cmtrace.jpg" alt="" width="700" height="159" sizes="auto, (max-width: 700px) 100vw, 700px" /></a></p>
<p>In Configuration Manager Current Branch 1806, the ConfigMgr Team started installing CMTrace with the Configuration Manager client:</p>
<p><a href="https://docs.microsoft.com/en-us/sccm/core/support/cmtrace" target="_blank" rel="noopener">CMTrace<img loading="lazy" data-attachment-id="1150" data-orig-size="858,60" class="alignnone size-large wp-image-1150" src="/wp-content/uploads/2019/05/002-cmtrace.jpg" alt="" width="700" height="49" sizes="auto, (max-width: 700px) 100vw, 700px" /></a></p>
<p>Unfortunately, the %WinDir%\CCM directory is not in the path, so hitting the Windows key and typing CMTrace does not launch it. Either the path needs to be fully qualified or it has to be launch from finding it in Windows Explorer. Instead of adding %WinDir%\CCM to the path, or copying CMTrace to %WinDir%\System32, I had a better idea &#8211; how about just creating a NTFS hard link to the original CMTrace.exe (in %WinDir%\CCM) into %WinDir%\System32. A NTFS hard link is just another pointer to the content that is already on the disk else where. This can be done using either the command line utility called fsutil or by the PowerShell cmdlet New-Item with the -ItemType HardLink parameter. Since it is easy to use PowerShell in a Configuration Item, this makes it really easy.</p>
<p>I was going to originally show this at the <a href="https://mmsmoa.com/" target="_blank" rel="noopener">MMSMOA</a> 2019 Tips and Tricks session, but I wanted to give others a chance to get up on stage and show case their tips for a change to win a top of the line Surface Book 2 (plus, they said MVPs were not eligible to win). After getting home I was going to create a quick blog, but then got to questioning the original robustness of my first solution. I figured I would give it to my colleague <a href="https://twitter.com/gwblok" target="_blank" rel="noopener">Gary Blok</a> (who is a great bug finder) and he would find something wrong with it. So I improved it a bit to account for a few more scenarios that I could think of, these included if another version had already been copied to the %WinDir%\System32 directory.</p>
<p>Download the CI here: <a href="https://1drv.ms/u/s!ApeSspcdSGMlh6dJxzPTpXHYnJ4J-Q" target="_blank" rel="noopener">CMTrace &#8211; System32.cab</a></p>
<p>Create a new Operating System CI:</p>
<p><a href="/wp-content/uploads/2019/05/003-ci.jpg"><img loading="lazy" data-attachment-id="1151" data-orig-size="604,591" class="alignnone size-full wp-image-1151" src="/wp-content/uploads/2019/05/003-ci.jpg" alt="" width="604" height="591" sizes="auto, (max-width: 604px) 100vw, 604px" /></a></p>
<p>Create a new Setting:</p>
<p><a href="/wp-content/uploads/2019/05/004-ci.jpg"><img loading="lazy" data-attachment-id="1152" data-orig-size="654,621" class="alignnone size-full wp-image-1152" src="/wp-content/uploads/2019/05/004-ci.jpg" alt="" width="654" height="621" sizes="auto, (max-width: 654px) 100vw, 654px" /></a></p>
<p>Add the Discovery Script:</p>
<p><a href="/wp-content/uploads/2019/05/005-ci.jpg"><img loading="lazy" data-attachment-id="1153" data-orig-size="596,607" class="alignnone size-full wp-image-1153" src="/wp-content/uploads/2019/05/005-ci.jpg" alt="" width="596" height="607" sizes="auto, (max-width: 596px) 100vw, 596px" /></a></p>
<pre class="brush: powershell; notranslate">
$source = &quot;C:\Windows\CCM\CMTrace.exe&quot;
$target = &quot;C:\Windows\System32\CMTrace.exe&quot;

If (!(Test-Path $target)) {
    Write-Output &quot;Non-compliant&quot;
    }
Elseif ((Get-FileHash $source).hash -ne (Get-FileHash $target).hash) {
    Write-Output &quot;Non-compliant&quot;
    }
Else {Write-Output &quot;Compliant&quot;}

</pre>
<p>Add the Remediation Script:</p>
<p><a href="/wp-content/uploads/2019/05/006-ci.jpg"><img loading="lazy" data-attachment-id="1154" data-orig-size="596,607" class="alignnone size-full wp-image-1154" src="/wp-content/uploads/2019/05/006-ci.jpg" alt="" width="596" height="607" sizes="auto, (max-width: 596px) 100vw, 596px" /></a></p>
<pre class="brush: powershell; notranslate">
$source = &quot;C:\Windows\CCM\CMTrace.exe&quot;
$target = &quot;C:\Windows\System32\CMTrace.exe&quot;

If (!(Test-Path $target)) {
    New-Item -Path $target -ItemType HardLink -Value $source -Force
    }
Elseif ((Get-FileHash $source).hash -ne (Get-FileHash $target).hash) {
    Remove-Item $target -Force
    New-Item -Path $target -ItemType HardLink -Value $source -Force
    }

</pre>
<p>Add the Compliance Rule:</p>
<p><a href="/wp-content/uploads/2019/05/007-ci.jpg"><img loading="lazy" data-attachment-id="1155" data-orig-size="606,632" class="alignnone size-full wp-image-1155" src="/wp-content/uploads/2019/05/007-ci.jpg" alt="" width="606" height="632" sizes="auto, (max-width: 606px) 100vw, 606px" /></a></p>
<p>Create a Baseline and add the CI. Deploy it to machines or a User/User Group. Once it is run, the results should look something like this:</p>
<p><a href="/wp-content/uploads/2019/05/008-ci.jpg"><img loading="lazy" data-attachment-id="1156" data-orig-size="1177,804" class="alignnone size-large wp-image-1156" src="/wp-content/uploads/2019/05/008-ci.jpg" alt="" width="700" height="478" sizes="auto, (max-width: 700px) 100vw, 700px" /></a></p>
<p>&nbsp;</p>
<p>We can see that this is hard linked to the CMTrace.exe in the %WinDir%\CCM directory by running the following command:</p>
<p><a href="/wp-content/uploads/2019/05/009-hard-link.jpg"><img loading="lazy" data-attachment-id="1158" data-orig-size="807,88" class="alignnone size-large wp-image-1158" src="/wp-content/uploads/2019/05/009-hard-link.jpg" alt="" width="700" height="76" sizes="auto, (max-width: 700px) 100vw, 700px" /></a></p>
<p>No more hunting to run CMTrace, just WinKey + cmtrace + Enter.</p>
<p>Originally posted on <a href="/">https://miketerrill.net/</a></p>
