---
title: "How to Remove “Windows 10 Creators Update is on its way” link using ConfigMgr"
date: "2017-03-28T20:02:36-07:00"
lastmod: "2017-03-28T20:02:36-07:00"
url: "/2017/03/28/how-to-remove-windows-10-creators-update-is-on-its-way-link-using-configmgr/"
slug: "how-to-remove-windows-10-creators-update-is-on-its-way-link-using-configmgr"
wp_id: 740
categories: ["ConfigMgr", "Windows 10"]
tags: ["1703", "ConfigMgr", "Creators Update", "SCCM", "Win10", "Windows 10"]
description: "You may have noticed a message under Update status in Settings after installing the March 2017 cumulative update that says “Good news! The Windows 10 Creators Update is on its way. Want to be one of the first to get..."
comments: true
---

<p>You may have noticed a message under <strong>Update status </strong>in <strong>Settings</strong> after installing the March 2017 cumulative update that says &#8220;<strong>Good news! The Windows 10 Creators Update is on its way. Want to be one of the first to get it?</strong>&#8221; and a link below that says &#8220;<a href="https://support.microsoft.com/en-us/help/4014001/windows-10-creators-update-coming-soon" target="_blank">Yes, show me how</a>&#8220;.</p>
<p><a href="/wp-content/uploads/2017/03/001-settings-update-status.jpg"><img loading="lazy" data-attachment-id="741" data-orig-size="862,616" class="alignnone size-medium wp-image-741" src="/wp-content/uploads/2017/03/001-settings-update-status.jpg" alt="" width="300" height="214" sizes="auto, (max-width: 300px) 100vw, 300px" /></a></p>
<p>This is great for consumer devices and non-enterprise managed, domain joined systems, but for systems that are enterprise managed (and domain joined), do you really want your end users upgrading to Windows 10 Creators Update via Windows Update? The answer is probably no. Why this message is displayed on those systems does not make much sense along with not providing a setting to turn off checking for updates from Microsoft Update on managed systems (see my other blog on how to <a href="/2016/10/11/disable-check-online-for-updates-from-microsoft-update-in-windows-10/" target="_blank">Disable &#8220;Check online for updates from Microsoft Update&#8221; in Windows 10 </a>on how to get rid of that link on enterprise managed systems).</p>
<p>Fortunately, for those of you that are running System Center Configuration Manager, you can create a Compliance Settings Configuration Item, put it in a Baseline and deploy it out to your systems to prevent that message and link from showing up.</p>
<p>Create a new Configuration Item and give it a name (like Remove Windows 10 Creators Update Link)</p>
<p><a href="/wp-content/uploads/2017/03/002-ci.jpg"><img loading="lazy" data-attachment-id="742" data-orig-size="784,739" class="alignnone size-medium wp-image-742" src="/wp-content/uploads/2017/03/002-ci.jpg" alt="" width="300" height="283" sizes="auto, (max-width: 300px) 100vw, 300px" /></a></p>
<p>Select Windows 10 for the version of Windows (I am not sure if this link show up on the other operating systems &#8211; I heard that it may have been displayed on Server 2016 briefly but I think it has been fixed since then)</p>
<p>Create a New Setting<br />
General tab<br />
Name: HideMCTLink<br />
Setting type: Registry value<br />
Data type: Integer<br />
Hive Name: HKEY_LOCAL_MACHINE<br />
Key Name: SOFTWARE\Microsoft\WindowsUpdate\UX\Settings<br />
Value Name: HideMCTLink<br />
Enable: Create the registry value as a REG_DWORD data type if remediated for noncompliant rules</p>
<p><a href="/wp-content/uploads/2017/03/003-ci.jpg"><img loading="lazy" data-attachment-id="743" data-orig-size="668,628" class="alignnone size-medium wp-image-743" src="/wp-content/uploads/2017/03/003-ci.jpg" alt="" width="300" height="282" sizes="auto, (max-width: 300px) 100vw, 300px" /></a></p>
<p>Compliance Rules<br />
Name: HideMCTLink<br />
Rule type: Value<br />
the following values: 1<br />
Enable: Remediate noncompliant<br />
Enable: Report noncompliance<br />
Noncompliance severity: Warning</p>
<p><a href="/wp-content/uploads/2017/03/004-ci.jpg"><img loading="lazy" data-attachment-id="744" data-orig-size="620,639" class="alignnone size-medium wp-image-744" src="/wp-content/uploads/2017/03/004-ci.jpg" alt="" width="291" height="300" sizes="auto, (max-width: 291px) 100vw, 291px" /></a></p>
<p>Create a Configuration Baseline and deploy it to your test Windows 10 systems. Once you are happy and it works, deploy it to production and see those annoying links disappear.</p>
<p>Originally posted on <a href="/"><u><span style="color:#0066cc;">https://miketerrill.net/</span></u></a></p>
