---
title: "WinPE Computer Name MININT-xxxxxxx"
date: "2026-04-16T20:27:20-07:00"
lastmod: "2026-04-16T20:38:06-07:00"
url: "/2026/04/16/winpe-computer-name-minint-xxxxxxx/"
slug: "winpe-computer-name-minint-xxxxxxx"
wp_id: 1701
categories: ["ConfigMgr", "MEMCM", "OSD", "PowerShell"]
tags: ["2Pint Software", "ConfigMgr", "DeployR", "OSD", "PowerShell", "SCCM", "UEFI"]
description: "April 16, 2026 If you have done any kind Windows operating system deployment using Configuration Manager, or Microsoft Deployment Toolkit, you have probably noticed that when the system boots the WinPE boot image, it..."
comments: true
---

<p class="wp-block-paragraph">April 16, 2026</p>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2026/04/image.png"><img loading="lazy" width="1024" height="586" data-attachment-id="1705" data-orig-size="1024,586" src="/wp-content/uploads/2026/04/image.png" alt="" class="wp-image-1705" sizes="auto, (max-width: 1024px) 100vw, 1024px" /></a></figure>



<p class="wp-block-paragraph">If you have done any kind Windows operating system deployment using Configuration Manager, or Microsoft Deployment Toolkit, you have probably noticed that when the system boots the WinPE boot image, it gives the computer name MININT-xxxxxxx. This is a randomly generated computer name to prevent naming conflicts. Back in my Configuration Manager OSD days (now I pretty much only use <a href="https://2pintsoftware.com/">2Pint Software</a> <a href="https://2pintsoftware.com/products/deployr">DeployR</a>), it would bug me because the status messages would get registered with the MININT name. That made it nearly impossible to link a status message back to a physical device. If there was only a way that I could create my own computer name in WinPE to something I could link back to the computer, it would make troubleshooting much easier when needed.</p>



<p class="wp-block-paragraph">The first thing I thought of was just making it what the computer would actually be named. However, there was a problem with this approach. We were using the MAC address as part of the name. For laptops (even ones with ethernet adapters), we would use the Wi-Fi MAC address. WinPE does not have the necessary components for the wireless network stack (WinRE would be needed). Other things made this more complicated, like building in docks, and shared network adapters. </p>



<p class="wp-block-paragraph">Time to find another property that was unique and readily available at boot up (that was the other challenge is sometimes the system would get named before the network stack would be initialized). In comes the UUID. After all, it is supposed to be unique, right? Well, it is rather long, longer than a computer name (15 characters). But in most cases, a partial UUID would get us close, if not spot on to the device being built. Since a Windows computer name cannot consist of entirely numbers, I decided to prefix it with &#8216;OSD&#8217;. The computer name became OSD + the first 12 of the UUID.</p>



<p class="wp-block-paragraph">Next came how to implement this so that it was set before the TS engine took over. It turns out that WinPE will also process an unattend.xml file (thanks Michael Niehaus for the tip). With a little bit of PowerShell (make sure it is added to WinPE), this becomes easy to implement. When I create my WinPE boot images, I create a ProgramData\OSD file and put files in there. The <a href="https://github.com/materrill/miketerrill.net/blob/master/WinPE/Set-WinPEComputerName.ps1">Set-WinPEComputerName.ps1</a> can be found on my GitHub.</p>



<p class="wp-block-paragraph">To launch it, create an entry in the Winpeshl.ini file that looks like the following:</p>



<p class="wp-block-paragraph"><code>[Launch]</code><br><code>%windir%\System32\WindowsPowerShell\v1.0\powershell.exe,-executionpolicy bypass -noprofile -windowstyle hidden -file "x:\ProgramData\OSD\Set-WinPEComputerName.ps1"</code></p>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2026/04/image-1.png"><img loading="lazy" width="1024" height="768" data-attachment-id="1707" data-orig-size="1024,768" src="/wp-content/uploads/2026/04/image-1.png" alt="" class="wp-image-1707" sizes="auto, (max-width: 1024px) 100vw, 1024px" /></a></figure>



<p class="wp-block-paragraph">You might notice that I also call it and OSD ID, however, more on that for another time&#8230;</p>



<p class="wp-block-paragraph">Originally posted on <a href="/">https://miketerrill.net</a></p>
