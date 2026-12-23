---
title: "The Power of Power BI"
date: "2016-01-24T21:18:44-07:00"
lastmod: "2016-01-24T21:18:44-07:00"
url: "/2016/01/24/the-power-of-power-bi/"
slug: "the-power-of-power-bi"
wp_id: 395
categories: ["ConfigMgr", "OSD", "Windows 10"]
tags: ["ConfigMgr", "Coretech", "Dell", "LTSB", "OSD", "SCCM", "SecureBoot", "UEFI", "Win10", "Windows 10"]
description: "I wanted a great way to present some Operating System data combined with Secure Boot States and BIOS break downs but was drawing a blank with Report Builder. Then I discovered a really powerful tool called Power BI...."
comments: true
---

<p>I wanted a great way to present some Operating System data combined with Secure Boot States and BIOS break downs but was drawing a blank with Report Builder. Then I discovered a really powerful tool called Power BI. It not only lets you create great looking reports, but it also allows them to be interactive.</p>
<p>I started off by creating a nice looking donut with the different operating system versions using Power BI Desktop:</p>
<p><a href="/wp-content/uploads/2016/01/01-operating-systems-donut.jpg" rel="attachment wp-att-396"><img loading="lazy" data-attachment-id="396" data-orig-size="753,289" class="alignnone  wp-image-396" src="/wp-content/uploads/2016/01/01-operating-systems-donut.jpg" alt="01 Operating Systems donut" width="613" height="235" sizes="auto, (max-width: 613px) 100vw, 613px" /></a></p>
<p>Next, I added a pie chart for the Secure Boot State (see my previous post on <a href="/2015/10/11/inventory-secure-boot-state-and-uefi-with-configmgr/" target="_blank">Inventory Secure Boot State and UEFI with ConfigMgr</a> on how to inventory this data with ConfigMgr):</p>
<p><a href="/wp-content/uploads/2016/01/02-secure-boot-state.jpg" rel="attachment wp-att-398"><img loading="lazy" data-attachment-id="398" data-orig-size="748,306" class="alignnone  wp-image-398" src="/wp-content/uploads/2016/01/02-secure-boot-state.jpg" alt="02 Secure Boot State" width="610" height="250" sizes="auto, (max-width: 610px) 100vw, 610px" /></a></p>
<p>Now for the interactive part &#8211; when I click on Microsoft Windows 7 Enterprise, the Secure Boot State shows that all of them are running BIOS (notice the dual color portion of the BIOS part of the chart):</p>
<p><a href="/wp-content/uploads/2016/01/03-windows-7-bios.jpg" rel="attachment wp-att-399"><img loading="lazy" data-attachment-id="399" data-orig-size="726,618" class="alignnone  wp-image-399" src="/wp-content/uploads/2016/01/03-windows-7-bios.jpg" alt="03 Windows 7 - BIOS" width="605" height="514" sizes="auto, (max-width: 605px) 100vw, 605px" /></a></p>
<p>Clicking on Microsoft Windows 10 Enterprise shows that all of those systems currently have Secure Boot State enabled:</p>
<p><a href="/wp-content/uploads/2016/01/04-windows-10-secure-boot-on.jpg" rel="attachment wp-att-401"><img loading="lazy" data-attachment-id="401" data-orig-size="732,575" class="alignnone  wp-image-401" src="/wp-content/uploads/2016/01/04-windows-10-secure-boot-on.jpg" alt="04 Windows 10 Secure Boot On" width="606" height="477" sizes="auto, (max-width: 606px) 100vw, 606px" /></a></p>
<p>Whereas on my Microsoft Windows 10 Enterprise 2015 LTSB system I have it turned off (since I only have one system and it is the only one reporting that Secure Boot is disabled the entire pie area darkened vs. only part of it when you have more than one system meeting that criteria):</p>
<p><a href="/wp-content/uploads/2016/01/05-windows-10-ltsb-secure-boot-off.jpg" rel="attachment wp-att-402"><img loading="lazy" data-attachment-id="402" data-orig-size="727,586" class="alignnone  wp-image-402" src="/wp-content/uploads/2016/01/05-windows-10-ltsb-secure-boot-off.jpg" alt="05 Windows 10 LTSB Secure Boot Off" width="607" height="490" sizes="auto, (max-width: 607px) 100vw, 607px" /></a></p>
<p>And with my two Microsoft Windows 8.1 Enterprise systems, one has Secure Boot enabled and the other running is still running BIOS:</p>
<p><a href="/wp-content/uploads/2016/01/06-windows-8-1-secure-on-and-bios.jpg" rel="attachment wp-att-403"><img loading="lazy" data-attachment-id="403" data-orig-size="732,574" class="alignnone  wp-image-403" src="/wp-content/uploads/2016/01/06-windows-8-1-secure-on-and-bios.jpg" alt="06 Windows 8.1 Secure On and BIOS" width="611" height="479" sizes="auto, (max-width: 611px) 100vw, 611px" /></a></p>
<p>As you can see, this is a powerful new way to look at data. Get started today by heading over to <a href="https://powerbi.microsoft.com" target="_blank">powerbi.microsoft.com</a> and be sure to check out Ronnie Jakobsen&#8217;s post, of Coretech, on <a href="http://blog.coretech.dk/rja/hardware-overview-with-power-bi/" target="_blank">Hardware overview with Power BI</a>.</p>
<p>Originally posted on <a href="/">http://miketerrill.net</a></p>
