---
title: "How to create a Power BI New Measure"
date: "2016-07-04T19:58:25-07:00"
lastmod: "2016-07-04T19:58:25-07:00"
url: "/2016/07/04/how-to-create-a-power-bi-new-measure/"
slug: "how-to-create-a-power-bi-new-measure"
wp_id: 569
categories: ["ConfigMgr", "OSD", "Windows 10"]
tags: ["BIOS", "ConfigMgr", "OSD", "PowerBI", "SCCM", "SecureBoot", "UEFI", "Win10", "Windows 10"]
description: "I was recently working on a new Secure Boot State Power BI report and I wanted to use the native view from the ConfigMgr database that was created for the Secure Boot State hardware inventory extension (see Inventory..."
comments: true
---

<p>I was recently working on a new Secure Boot State Power BI report and I wanted to use the native view from the ConfigMgr database that was created for the Secure Boot State hardware inventory extension (see Inventory Secure Boot State and UEFI with ConfigMgr). The value that gets returned is 0, 1 or null depending on how the hardware is configured. 0 means that Secure Boot is Off, 1 means it is On and null means that it is not reported and the system is probably running BIOS.</p>
<p>Those labels look much better than 0, 1 or nothing, so I wanted an easy way to modify the Power BI report without creating a custom query (which is also possible). Fortunately, Power BI has the ability to add a New Measure. For my New Measure, I selected New Column (New Measure is the other option). I gave my New Column the name &#8220;Secure Boot State&#8221;. The next thing was to translate the UEFISecureBootEnabled0 field into &#8220;On&#8221;, &#8220;Off&#8221;, or &#8220;BIOS&#8221;. Using the IF function, this was possible:</p>
<p>Secure Boot State = IF (ISBLANK(v_GS_UEFI_SecureBootState0[UEFISecureBootEnabled0]),&#8221;BIOS&#8221;, (IF (v_GS_UEFI_SecureBootState0[UEFISecureBootEnabled0]=1,&#8221;On&#8221;, (IF (v_GS_UEFI_SecureBootState0[UEFISecureBootEnabled0]=0,&#8221;Off&#8221;)))))</p>
<p>Now you can see that I have a new column and my source data set remains un-touched:</p>
<p><a href="/wp-content/uploads/2016/07/01-power-bi-new-measure.jpg"><img loading="lazy" data-attachment-id="570" data-orig-size="1333,505" class="alignnone size-medium wp-image-570" src="/wp-content/uploads/2016/07/01-power-bi-new-measure.jpg" alt="01 Power BI New Measure" width="300" height="114" sizes="auto, (max-width: 300px) 100vw, 300px" /></a></p>
<p>This will be useful in creating my Power BI report for Secure Boot State.</p>
<p>Originally posted on <a href="/">http://miketerrill.net</a></p>
