---
title: "Adding Windows 10 Version, BIOS Mode and Secure Boot State to BGInfo"
date: "2018-02-11T19:43:20-07:00"
lastmod: "2018-02-11T19:43:20-07:00"
url: "/2018/02/11/adding-windows-10-version-bios-mode-and-secure-boot-state-to-bginfo/"
slug: "adding-windows-10-version-bios-mode-and-secure-boot-state-to-bginfo"
wp_id: 990
categories: ["ConfigMgr", "OSD", "Windows 10"]
tags: ["1703", "BIOS", "CB", "CBB", "ConfigMgr", "GPT", "MBR", "MBR2GPT", "OSD", "SCCM", "SecureBoot", "UEFI", "Win10", "Windows 10"]
description: "Recently, my team has been doing a lot of testing for our next big Windows 10 In-place Upgrade. We are designing and developing a new process that I call Windows as a Service in the Enterprise (and we plan on sharing..."
comments: true
---

<p>Recently, my team has been doing a lot of testing for our next big Windows 10 In-place Upgrade. We are designing and developing a new process that I call Windows as a Service in the Enterprise (and we plan on sharing this at MMSMOA in May). As part of our testing, we need to test both physical systems and virtual, both legacy BIOS and UEFI. Since the days seem to run together, often times I find myself wondering not only what system I am looking at, but what OS it is currently running and how it is configured. Sure this is easy to find from System Information, but typing msinfo32 gets old. Having used BGInfo in the past, I thought this would be a perfect solution to just display this information on the desktop.</p>
<p>I took the time one weekend to figure out how I could use BGInfo to display the friendly version of Windows 10 &#8211; the YYMM one, not the OS build (I can barely remember my phone number these days let alone a bunch of Windows 10 build numbers &#8211; see <a href="https://twitter.com/skatterbrainzz" target="_blank" rel="noopener">sKatteRbrainZ</a>&#8216;s blog <a href="https://skatterbrainz.wordpress.com/2018/01/19/my-first-day-as-microsoft-ceo/" target="_blank" rel="noopener">My First Day as Microsoft CEO</a> for a funny laugh about Windows 10 versions, names and other things that don&#8217;t make sense). Also, being called the &#8216;UEFI guy&#8217; at times, I wanted to display if a system was running legacy BIOS (bad) or UEFI (good) and if Secure Boot was On (good) or Off (bad).</p>
<p>First things first, you want to be sure that you download the latest version of <a href="https://docs.microsoft.com/en-us/sysinternals/downloads/bginfo" target="_blank" rel="noopener">BGInfo</a> that works with Windows 10 (at the time of this writing, the latest version is 4.25). Running BGInfo, we see that there are a few built in fields that we can use (but not what we are looking to add) and also a Custom button:</p>
<p><a href="/wp-content/uploads/2018/02/001-bginfo.jpg"><img loading="lazy" data-attachment-id="994" data-orig-size="545,468" class="alignnone wp-image-994 size-full" src="/wp-content/uploads/2018/02/001-bginfo.jpg" alt="" width="545" height="468" sizes="auto, (max-width: 545px) 100vw, 545px" /></a></p>
<p>Looking at the possibilities, we see the options to select Environment variable, Registry, WMI Query, Version information for a file, Time stamp of a file, Contents of a file, or VB Script file (wait &#8211; no PowerShell option?? Quick, some tell Mark Russinovich to update this thing before Jeffrey Snover finds out).</p>
<p><a href="/wp-content/uploads/2018/02/002-bginfo.jpg"><img loading="lazy" data-attachment-id="995" data-orig-size="415,272" class="alignnone size-full wp-image-995" src="/wp-content/uploads/2018/02/002-bginfo.jpg" alt="" width="415" height="272" sizes="auto, (max-width: 415px) 100vw, 415px" /></a></p>
<p>The friendly version of Windows 10 is actually easy to get since it is stored in the registry value ReleaseId under HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion.</p>
<p><a href="/wp-content/uploads/2018/02/003-bginfo.jpg"><img loading="lazy" data-attachment-id="996" data-orig-size="1193,647" class="alignnone size-medium wp-image-996" src="/wp-content/uploads/2018/02/003-bginfo.jpg" alt="" width="300" height="163" sizes="auto, (max-width: 300px) 100vw, 300px" /></a></p>
<p>Simply add a new custom user defined field and call it Version pointing to that registry value.</p>
<p><a href="/wp-content/uploads/2018/02/004-bginfo.jpg"><img loading="lazy" data-attachment-id="997" data-orig-size="415,272" class="alignnone size-full wp-image-997" src="/wp-content/uploads/2018/02/004-bginfo.jpg" alt="" width="415" height="272" sizes="auto, (max-width: 415px) 100vw, 415px" /></a></p>
<p>Next, add a field called Manufacturer and another one called Model. These are handy to have when connecting to systems remotely, you quickly know what make/model you are on. Both will be WMI queries:<br />
SELECT Manufacturer FROM Win32_ComputerSystem<br />
SELECT Model FROM Win32_ComputerSystem</p>
<p><a href="/wp-content/uploads/2018/02/005-bginfo.jpg"><img loading="lazy" data-attachment-id="998" data-orig-size="460,290" class="alignnone size-full wp-image-998" src="/wp-content/uploads/2018/02/005-bginfo.jpg" alt="" width="460" height="290" sizes="auto, (max-width: 460px) 100vw, 460px" /></a></p>
<p>Now it is time to add the BIOS Mode. At first I thought this was going to be another easy WMI query. Back in Configuration Manager 1702, the CM team added this information to WMI under the class SMS_Firmware (and then added Secure Boot state in 1706). This was known as the Mike Terrill feature per <a href="https://twitter.com/djammmer" target="_blank" rel="noopener">David James</a>:</p>
<div class="embed-twitter">
<blockquote class="twitter-tweet" data-width="500" data-dnt="true">
<p lang="en" dir="ltr">Yep &#8211; we call this the Mike Terrill feature. 🙂  UEFI is hugely important, so we&#39;ll keep giving admins more&amp;more data/scenarios</p>
<p>&mdash; david james (@djammmer) <a href="https://twitter.com/djammmer/status/822591797914468352?ref_src=twsrc%5Etfw">January 20, 2017</a></p></blockquote>
<p><script async src="https://platform.twitter.com/widgets.js" charset="utf-8"></script></div>
<p>However, my hopes were shattered once I found out that BGInfo can only use the default namespace. So with that out and PowerShell no where to be found, I had to resort to good old VBScript. The trick was to use the Secure Boot registry key to determine both the BIOS mode and the Secure Boot state.</p>
<p>BIOSMode.vbs:</p>
<pre class="brush: vb; notranslate">
Const HKEY_LOCAL_MACHINE  = &amp;H80000002
strComputer = &quot;.&quot;
hDefKey = HKEY_LOCAL_MACHINE
strKeyPath = &quot;SYSTEM\CurrentControlSet\Control\SecureBoot\State&quot;
Set oReg = GetObject(&quot;winmgmts:{impersonationLevel=impersonate}!\\&quot; &amp; strComputer &amp; &quot;\root\default:StdRegProv&quot;)

If oReg.EnumKey(hDefKey, strKeyPath, arrSubKeys) = 0 Then
  echo &quot;UEFI&quot;
Else
  echo &quot;BIOS&quot;
End If
</pre>
<p>&nbsp;</p>
<p>SecureBoot.vbs:</p>
<pre class="brush: vb; notranslate">
Const HKEY_LOCAL_MACHINE = &amp;H80000002 
strComputer = &quot;.&quot;  
hDefKey = HKEY_LOCAL_MACHINE
Set oReg = GetObject(&quot;winmgmts:{impersonationLevel=impersonate}!\\&quot; &amp; strComputer &amp; &quot;\root\default:StdRegProv&quot;) 
strKeyPath = &quot;SYSTEM\CurrentControlSet\Control\SecureBoot\State&quot; 
strValueName = &quot;UEFISecureBootEnabled&quot; 
oReg.GetDWORDValue hDefKey,strKeyPath,strValueName,dwValue 

If dwValue = 0 Then 
	Echo &quot;OFF&quot;
ElseIf dwValue = 1 Then 
	Echo &quot;ON&quot;
Else
	Echo &quot;NA&quot;
End If
</pre>
<p>Place both scripts where BGInfo can access them when it is run (I use C:\Program Files\BGInfo\) and create a new custom user defined field for each (BIOS Mode and Secure Boot). Once done the User Defined Fields will look like the following:</p>
<p><a href="/wp-content/uploads/2018/02/006-bginfo.jpg"><img loading="lazy" data-attachment-id="1002" data-orig-size="460,290" class="alignnone size-full wp-image-1002" src="/wp-content/uploads/2018/02/006-bginfo.jpg" alt="" width="460" height="290" sizes="auto, (max-width: 460px) 100vw, 460px" /></a></p>
<p>Lastly, add, order and position the desired fields that you want to be displayed and the Apply button to test it. I have selected the following fields:</p>
<p><a href="/wp-content/uploads/2018/02/007-bginfo.jpg"><img loading="lazy" data-attachment-id="1003" data-orig-size="545,468" class="alignnone size-full wp-image-1003" src="/wp-content/uploads/2018/02/007-bginfo.jpg" alt="" width="545" height="468" sizes="auto, (max-width: 545px) 100vw, 545px" /></a></p>
<p>This looks like the following when run on different configurations of Windows 10:</p>
<p><a href="/wp-content/uploads/2018/02/008-bginfo.jpg"><img loading="lazy" data-attachment-id="1004" data-orig-size="393,304" class="alignnone size-full wp-image-1004" src="/wp-content/uploads/2018/02/008-bginfo.jpg" alt="" width="393" height="304" sizes="auto, (max-width: 393px) 100vw, 393px" /></a> <a href="/wp-content/uploads/2018/02/009-bginfo.jpg"><img loading="lazy" data-attachment-id="1005" data-orig-size="399,300" class="alignnone size-full wp-image-1005" src="/wp-content/uploads/2018/02/009-bginfo.jpg" alt="" width="399" height="300" sizes="auto, (max-width: 399px) 100vw, 399px" /></a> <a href="/wp-content/uploads/2018/02/010-bginfo.jpg"><img loading="lazy" data-attachment-id="1006" data-orig-size="392,300" class="alignnone size-full wp-image-1006" src="/wp-content/uploads/2018/02/010-bginfo.jpg" alt="" width="392" height="300" sizes="auto, (max-width: 392px) 100vw, 392px" /></a></p>
<p>Download BGInfo file and scripts (rename to .vbs after unzipping) <a href="https://1drv.ms/u/s!ApeSspcdSGMlhvchxU9fjj-3udOUgg" target="_blank" rel="noopener">here</a>.</p>
<p>Hopefully you find this as useful as me when doing your Windows 10 In-place Upgrade testing. If you have other suggestions on fields you have added, tell me about them in the comments below.</p>
<p>Originally posted on <a href="/">https://miketerrill.net/</a></p>
