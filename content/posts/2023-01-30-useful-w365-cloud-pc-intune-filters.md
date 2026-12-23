---
title: "Useful W365 Cloud PC Intune Filters"
date: "2023-01-30T20:41:15-07:00"
lastmod: "2023-01-30T20:42:35-07:00"
url: "/2023/01/30/useful-w365-cloud-pc-intune-filters/"
slug: "useful-w365-cloud-pc-intune-filters"
wp_id: 1640
categories: ["ConfigMgr", "MEMCM", "OSD", "W365"]
tags: ["Cloud PC", "ConfigMgr", "Intune", "W365", "Windows 11"]
description: "The Microsoft Intune Team has been busy at work releasing new features. One of those features that was released in the Service release 2301 was the ability to create filters based on the device’s Azure AD Join Type..."
comments: true
---

<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2023/01/image.png"><img loading="lazy" width="727" height="616" data-attachment-id="1646" data-orig-size="727,616" src="/wp-content/uploads/2023/01/image.png" alt="" class="wp-image-1646" sizes="auto, (max-width: 727px) 100vw, 727px" /></a></figure>



<p class="wp-block-paragraph">The Microsoft Intune Team has been busy at work releasing new features. One of those features that was released in the <a href="https://learn.microsoft.com/en-us/mem/intune/fundamentals/whats-new#week-of-january-23-2023-service-release-2301" target="_blank" rel="noreferrer noopener">Service release 2301</a> was the ability to create filters based on the device&#8217;s Azure AD Join Type (aka deviceTrustType). This is really handy when there is the need to target devices based on this property.</p>



<p class="wp-block-paragraph">In addition, I have started experimenting more with Windows 365 Cloud PC. Yes &#8211; I did manage to pull it up on my Tesla. But now is the time to take a closer look. There is also a nice filtering option for these devices as well. Here are a few that I have found useful so far:</p>



<p class="wp-block-paragraph">All Cloud PCs<br>(device.model -contains &#8220;Cloud PC&#8221;)</p>



<p class="wp-block-paragraph">All AADJ Cloud PCs<br>(device.model -contains &#8220;Cloud PC&#8221;) and (device.deviceTrustType -eq &#8220;Azure AD joined&#8221;)</p>



<p class="wp-block-paragraph">All HAADJ Cloud PCs<br>(device.model -contains &#8220;Cloud PC&#8221;) and (device.deviceTrustType -eq &#8220;Hybrid Azure AD joined&#8221;)</p>



<p class="wp-block-paragraph">If there are any W365 Cloud PC filters that you find useful, drop them in the comments below.</p>



<p class="wp-block-paragraph">Originally posted on <a href="/">https://miketerrill.net/</a></p>
