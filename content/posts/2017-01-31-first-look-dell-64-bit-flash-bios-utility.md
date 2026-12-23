---
title: "First look – Dell 64-bit Flash BIOS Utility"
date: "2017-01-31T21:19:28-07:00"
lastmod: "2017-02-14T20:48:45-07:00"
url: "/2017/01/31/first-look-dell-64-bit-flash-bios-utility/"
slug: "first-look-dell-64-bit-flash-bios-utility"
wp_id: 727
categories: ["AZSMUG", "ConfigMgr", "OSD", "Windows 10"]
tags: ["BIOS", "ConfigMgr", "Dell", "FlashUpDateWin64", "Microsoft Deployment Toolkit", "OSD", "SCCM", "UEFI", "WinPE"]
description: "Update 2/14/2017: Dell has publicly posted a download link to the 64-bit BIOS Installation Utility (now called Flash64W.exe) and you can find it here:..."
comments: true
---

<p><a href="/wp-content/uploads/2016/05/dell-laptop.jpg"><img loading="lazy" data-attachment-id="557" data-orig-size="640,418" class="alignnone size-thumbnail wp-image-557" src="/wp-content/uploads/2016/05/dell-laptop.jpg" alt="Dell Laptop" width="150" height="98" sizes="auto, (max-width: 150px) 100vw, 150px" /></a></p>
<p><strong>Update 2/14/2017</strong>: Dell has publicly posted a download link to the 64-bit BIOS Installation Utility (now called Flash64W.exe) and you can find it here: <a href="http://en.community.dell.com/techcenter/enterprise-client/w/wiki/12237.64-bit-bios-installation-utility" target="_blank">http://en.community.dell.com/techcenter/enterprise-client/w/wiki/12237.64-bit-bios-installation-utility</a></p>
<p>Now that the cat is out of the bag that Dell has a 64-bit Flash BIOS Utility, I can finally blog about it. Earlier this week, Warren Byle of Dell announced the following on Twitter:</p>
<blockquote class="twitter-tweet">
<p dir="ltr" lang="en"><a href="https://twitter.com/kidmystic">@kidmystic</a> <a href="https://twitter.com/Dell">@Dell</a> we have a 64-bit BIOS payload installer tool that is currently only available through a support call. Ask for flash64w.exe</p>
<p>— Warren Byle (@WarrenByle) <a href="https://twitter.com/WarrenByle/status/826196826168639488">January 30, 2017</a></p></blockquote>
<p>So there you have it, the wait is over (of course, after you get off the phone with Dell support) and you can now flash the Dell BIOS in 64-bit. You are probably thinking &#8216;big deal, I could do that already &#8211; flash the BIOS on 64-bit Windows 10&#8217;. Yea, you are right since full 64-bit Windows has a 32-bit subsystem, but the real magic is being able to flash the BIOS under WinPE. If your system is running UEFI (or you have a UEFI conversion Task Sequence), then it needs to boot the native architecture (in this case 64-bit). By only having a 32-bit flash BIOS utility before meant that we were unable to flash under WinPE x64. The Dell 64-bit Flash BIOS Utility is a much welcome (and needed) addition to the IT toolbox (thanks Warren)!</p>
<p>Using the tool is pretty simple, you use it in addition to the BIOS exe that you have already downloaded. I&#8217;ll cover off how I use it in a Configuration Manager Package in another post, but for now, here is how you use it:</p>
<p><a href="/wp-content/uploads/2017/01/001-flashupdatewin64.jpg"><img loading="lazy" data-attachment-id="728" data-orig-size="452,413" class="alignnone size-full wp-image-728" src="/wp-content/uploads/2017/01/001-flashupdatewin64.jpg" alt="001-flashupdatewin64" width="452" height="413" sizes="auto, (max-width: 452px) 100vw, 452px" /></a></p>
<p>I used the following command line under WinPE x64 to silently flash a Dell OptiPlex 7040 from version 1.4.5 to 1.5.4:</p>
<p>FlashUpDateWin64.exe /b=OptiPlex_7040_1.5.4.exe /s /f /l=1.5.4.txt</p>
<p>Which wrote the following output:</p>
<p>***BIOS flash started on 1/31/2017 at 18:38:32***<br />
Command: F:\FlashUpDateWin64.exe /b=OptiPlex_7040_1.5.4.exe /s /f /l=1.5.4.txt</p>
<p>1.4.5 INSTALLED (Dell System OptiPlex 7040)<br />
&#8211; Gigabit Ethernet : 0.8<br />
&#8211; Intel Management Engine (VPro) Update : 11.0.18.1002<br />
&#8211; System BIOS with BIOS Guard  : 1.4.5<br />
1.5.4 UPDATE ( OptiPlex 7040)<br />
&#8211; System BIOS with BIOS Guard  : 1.5.4<br />
&#8211; Gigabit Ethernet : 0.8<br />
&#8211; Intel Management Engine (VPro) Update : 11.0.18.1002<br />
&#8211; System Map : 1.0.1<br />
&#8211; PCR0 XML : 0.0.0.1</p>
<p>Exit Code = 2 (Reboot Required)<br />
***BIOS flash finished at 1/31/2017 at 18:38:41***</p>
<p>I hope you are as excited as me about this new *SHINY* utility from Dell. Happy 64-bit BIOS flashing!</p>
<p>Originally posted on <a href="/">https://miketerrill.net/</a></p>
