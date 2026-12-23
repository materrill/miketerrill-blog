---
title: "PXE Booting in the Real World"
date: "2016-05-17T09:11:06-07:00"
lastmod: "2016-05-17T09:11:06-07:00"
url: "/2016/05/17/pxe-booting-in-the-real-world/"
slug: "pxe-booting-in-the-real-world"
wp_id: 562
categories: ["1E", "ConfigMgr", "OSD"]
tags: ["1E", "ConfigMgr", "MDT", "Microsoft Deployment Toolkit", "Nomad", "PXE", "PXE Everywhere", "PXE Lite", "SCCM", "WinPE"]
description: "At the Midwest Management Summit today in the 7 AM OSD Birds of a Feather session, there was a lot of discussion around troubleshooting PXE booting issues. A reference was made to a session that Troy Martin and I..."
comments: true
---

<p>At the <a href="http://www.mmsmoa.com/">Midwest Management Summit </a>today in the 7 AM OSD Birds of a Feather session, there was a lot of discussion around troubleshooting PXE booting issues. A reference was made to a session that <a href="https://twitter.com/1E_TroyMartin">Troy Martin </a>and I gave at the 2014 Midwest Management Summit called PXE Booting in the Real World. Troy put together some nice SQL queries that help with the troubleshooting process:</p>
<p>&nbsp;</p>
<pre class="brush: powershell; notranslate">
/* Get list of devices and their Last PXE boot for (a) required deployments */
SELECT * FROM &#x5B;CM_PS1].&#x5B;dbo].&#x5B;LastPXEAdvertisement] order by MAC_Addresses
 
/* Get item key for unknown records */
select * &#x5B;CM_PS1].&#x5B;dbo].&#x5B;UnknownSystem_DISC]
 
/* Is device known and a valid client on the site */
Use CM_PS1
exec NBS_LookupPXEDevice N'45A74041-2F02-4A5E-B413-CD35DDE47123',N'1E:1E:1E:1E:1E:B1'
exec NBS_LookupPXEDevice N'2DCFD0F8-9134-44A3-84BB-0BFC114ADD87',N'1E:1E:1E:1E:1E:B2'
 
/* Get list of deployments for device */
Use CM_PS1
exec NBS_GetPXEBootAction N'16777278',N'2046820352',N'45A74041-2F02-4A5E-B413-CD35DDE47123',N'1E:1E:1E:1E:1E:B1',N'CM12PS1.contoso.com'
exec NBS_GetPXEBootAction N'16777279',N'2046820353',N'2DCFD0F8-9134-44A3-84BB-0BFC114ADD87',N'1E:1E:1E:1E:1E:B2',N'CM12PS1.contoso.com'

</pre>
<p>Here is a <a href="https://onedrive.live.com/redir?resid=2563481D97B29297!85583&amp;authkey=!AJM_d7Xo5mokoPM&amp;ithint=file%2cpptx">link</a> to the slide deck that contains more information and a bunch of useful references.</p>
<p>Originally posted on <a href="/">https://miketerrill.net/</a></p>
