---
title: "Speeding up OSD tip #100 – WIM Sizes"
date: "2026-05-10T08:50:26-07:00"
lastmod: "2026-05-10T08:50:26-07:00"
url: "/2026/05/10/speeding-up-osd-tip-100-wim-sizes/"
slug: "speeding-up-osd-tip-100-wim-sizes"
wp_id: 1710
categories: ["ConfigMgr", "MEMCM", "OSD", "PowerShell"]
tags: ["OSD", "SCCM", "WIM", "Windows Server"]
description: "May 10, 2026 Back in 2018, I wrote a blog called Optimizing Win10 OS Upgrade WIM Sizes. The goal was to keep OS upgrade times as low as possible by using a patched WIM that contained the latest updates. Back then,..."
comments: true
---

<p class="wp-block-paragraph">May 10, 2026</p>



<p class="wp-block-paragraph">Back in 2018, I wrote a blog called <a href="/2018/06/23/optimizing-win10-os-upgrade-wim-sizes/">Optimizing Win10 OS Upgrade WIM Sizes</a>. The goal was to keep OS upgrade times as low as possible by using a patched WIM that contained the latest updates. Back then, admins had to do this themselves. Fast forward, and Microsoft now provides updated media monthly via Visual Studio downloads (aka MSDN) and the Microsoft 365 Admin Center (aka VLSC). These usually come out the week following patch Tuesday. </p>



<p class="wp-block-paragraph">As I am doing a lot of OSD testing with various operating systems using <a href="https://2pintsoftware.com">2Pint Software</a> DeployR, it is beneficial to make the deployments as efficient as possible. Currently testing Windows Server 2025, I downloaded the April 2026 ISO from Visual Studio. The ISO size is <strong>7.82 GB</strong> in size:</p>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2026/05/image.png"><img data-attachment-id="1713" data-orig-size="405,509" loading="lazy" width="405" height="509" src="/wp-content/uploads/2026/05/image.png" alt="" class="wp-image-1713" sizes="auto, (max-width: 405px) 100vw, 405px" /></a></figure>



<p class="wp-block-paragraph">The install.wim accounts for <strong>6.98 GB</strong> of that ISO size:</p>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2026/05/image-1.png"><img data-attachment-id="1715" data-orig-size="405,509" loading="lazy" width="405" height="509" src="/wp-content/uploads/2026/05/image-1.png" alt="" class="wp-image-1715" sizes="auto, (max-width: 405px) 100vw, 405px" /></a></figure>



<p class="wp-block-paragraph">This makes those Windows 10 1703 WIM sizes look rather small at 3-4 GB in size.</p>



<p class="wp-block-paragraph">If we look at the contents of the install.wim, we can see that it contains multiple indexes for the other versions of the OS:</p>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2026/05/image-2.png"><img data-attachment-id="1717" data-orig-size="1077,486" loading="lazy" width="1024" height="462" src="/wp-content/uploads/2026/05/image-2.png" alt="" class="wp-image-1717" sizes="auto, (max-width: 1024px) 100vw, 1024px" /></a></figure>



<p class="wp-block-paragraph">Since I am only interested in testing and deploying Windows Server 2025 Standard (Desktop Experience), I am going to export this index out to see if we can get the WIM size any smaller.<br><code>Export-WindowsImage -SourceImagePath "F:\sources\install.wim" -SourceIndex 2 -DestinationImagePath "C:\Temp\install.wim"</code><br>This managed to reduce the WIM size by <strong>0.25 GB</strong>, which might not sound like a lot but it all adds up:</p>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2026/05/image-3.png"><img data-attachment-id="1719" data-orig-size="405,509" loading="lazy" width="405" height="509" src="/wp-content/uploads/2026/05/image-3.png" alt="" class="wp-image-1719" sizes="auto, (max-width: 405px) 100vw, 405px" /></a></figure>



<p class="wp-block-paragraph">If this is the first time exporting out to a single index WIM, be sure to update the step that applies the OS to use index 1. Remember, WIM files dedupe very well and when using them with BranchCache you will see really good peering efficiencies. Hopefully this helps speed up your deployments. Now back to more testing&#8230;</p>



<p class="wp-block-paragraph">Originally posted on <a href="/">https://miketerrill.net/</a></p>
