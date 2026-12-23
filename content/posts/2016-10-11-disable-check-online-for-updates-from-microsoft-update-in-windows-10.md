---
title: "Disable “Check online for updates from Microsoft Update” in Windows 10"
date: "2016-10-11T19:33:57-07:00"
lastmod: "2016-10-11T19:33:57-07:00"
url: "/2016/10/11/disable-check-online-for-updates-from-microsoft-update-in-windows-10/"
slug: "disable-check-online-for-updates-from-microsoft-update-in-windows-10"
wp_id: 594
categories: ["ConfigMgr", "Windows 10"]
tags: ["1511", "1602", "1606", "CB", "CBB", "ConfigMgr", "SCCM", "Software Updates", "Win10", "Windows 10"]
description: "If you are already managing your Windows 10 systems (currently 1607 and below) with System Center Configuration Manager, then chances are you might want to prevent certain users from also being able to “Check online..."
comments: true
---

<p><a href="/wp-content/uploads/2016/10/windows10banner.png"><img loading="lazy" data-attachment-id="595" data-orig-size="490,240" class=" wp-image-595 alignleft" src="/wp-content/uploads/2016/10/windows10banner.png" alt="windows10banner" width="210" height="103" sizes="auto, (max-width: 210px) 100vw, 210px" /></a>If you are already managing your Windows 10 systems (currently 1607 and below) with System Center Configuration Manager, then chances are you might want to prevent certain users from also being able to &#8220;<strong>Check online for updates from Microsoft Update.</strong>&#8221; before you have had a chance to fully test the latest cumulative update or feature update. Unfortunately, when users go into <strong>Settings &gt; Update &amp; security</strong> they will see a <strong>Check for updates</strong> button and below that, a <strong>Check online for updates from Microsoft Update</strong> link.</p>
<p><a href="/wp-content/uploads/2016/10/001-check-online-for-updates-from-microsoft-update.jpg"><img loading="lazy" data-attachment-id="596" data-orig-size="862,616" class="alignnone size-medium wp-image-596" src="/wp-content/uploads/2016/10/001-check-online-for-updates-from-microsoft-update.jpg" alt="001-check-online-for-updates-from-microsoft-update" width="300" height="214" sizes="auto, (max-width: 300px) 100vw, 300px" /></a></p>
<p>By clicking that link, it will bypass System Center Configuration Manager and go directly to Microsoft Update to see what the latest updates are available and start installing them once they download. One way that you can prevent this from happing is to enable the Group Policy setting: Do not connect to any Windows Update Internet locations:</p>
<p><a href="/wp-content/uploads/2016/10/002-do-not-connect-to-any-windows-update-internet-locations.jpg"><img loading="lazy" data-attachment-id="597" data-orig-size="1139,607" class="alignnone size-medium wp-image-597" src="/wp-content/uploads/2016/10/002-do-not-connect-to-any-windows-update-internet-locations.jpg" alt="002-do-not-connect-to-any-windows-update-internet-locations" width="300" height="160" sizes="auto, (max-width: 300px) 100vw, 300px" /></a></p>
<p>If you enable this setting, you will not only disable the ability to check online for updates from Microsoft Update, but <strong>you will also disable the ability to install software from the Windows Store</strong>. Now if you have not started using the Windows Store yet, then this might not be a problem. Also, this policy is only effective if the <strong>Specify intranet Microsoft update service location</strong> policy is set (which it should be if you are using System Center Configuration Manager for Software Updates):</p>
<p><a href="/wp-content/uploads/2016/10/003-do-not-connect-to-any-windows-update-internet-locations.jpg"><img loading="lazy" data-attachment-id="598" data-orig-size="686,636" class="alignnone size-medium wp-image-598" src="/wp-content/uploads/2016/10/003-do-not-connect-to-any-windows-update-internet-locations.jpg" alt="003-do-not-connect-to-any-windows-update-internet-locations" width="300" height="278" sizes="auto, (max-width: 300px) 100vw, 300px" /></a></p>
<p>&nbsp;</p>
<p>Once enabled, the <strong>Check online for updates from Microsoft Update</strong> link will disappear:</p>
<p><a href="/wp-content/uploads/2016/10/004-check-online-for-updates-from-microsoft-update.jpg"><img loading="lazy" data-attachment-id="599" data-orig-size="862,695" class="alignnone size-medium wp-image-599" src="/wp-content/uploads/2016/10/004-check-online-for-updates-from-microsoft-update.jpg" alt="004-check-online-for-updates-from-microsoft-update" width="300" height="242" sizes="auto, (max-width: 300px) 100vw, 300px" /></a></p>
<p>Hopefully we will see an option in the future that will allow for the ability to disable this link without disabling the ability to install apps from the Windows Store.</p>
<p>Originally posted on <a href="/">https://miketerrill.net/</a></p>
