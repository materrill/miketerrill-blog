---
title: "Import Task Sequence Failure – CM 1606"
date: "2016-07-31T21:30:21-07:00"
lastmod: "2016-09-17T09:06:55-07:00"
url: "/2016/07/31/import-task-sequence-failure-cm-1606/"
slug: "import-task-sequence-failure-cm-1606"
wp_id: 572
categories: ["ConfigMgr", "OSD", "Windows 10"]
tags: ["1511", "1602", "1606", "CB", "ConfigMgr", "OSD", "SCCM", "Win10", "Windows 10"]
description: "UPDATE 9/17/2016: This issue is resolved in Update Rollup 1 for System Center Configuration Manager current branch, version 1606, so be sure to apply this when upgrading to 1606. As soon as I saw the word on Twitter..."
comments: true
---

<p>UPDATE 9/17/2016: This issue is resolved in <a href="https://support.microsoft.com/en-us/kb/3186654">Update Rollup 1 for System Center Configuration Manager current branch, version 1606</a>, so be sure to apply this when upgrading to 1606.</p>
<p>As soon as I saw the word on Twitter that Configuration Manager (CM) 1606 was released to the fast ring, I upgraded my primary CM lab that I use for just about everything (and yes, I was on vacation at the time but that didn&#8217;t stop me).  CM is a very stable platform and the upgrade process is getting easier and easier, but software is software and every now and then you will run into an issue. That is exactly what happened to me when I was trying to import an OSD Task Sequence that had been exported from another lab that was running CM 1602. I was greeted by the dreadful error messages: &#8220;One or more errors occurred result may be incomplete&#8221; and &#8220;Object reference not set to an instance of an object&#8221;<br />
<a href="/wp-content/uploads/2016/07/01-import-ts-wizard.jpg"><img loading="lazy" data-attachment-id="575" data-orig-size="713,604" class="alignnone size-medium wp-image-575" src="/wp-content/uploads/2016/07/01-import-ts-wizard.jpg" alt="01 Import TS Wizard" width="300" height="254" sizes="auto, (max-width: 300px) 100vw, 300px" /></a><br />
<a href="/wp-content/uploads/2016/07/02-import-ts-wizard.jpg"><img loading="lazy" data-attachment-id="576" data-orig-size="395,440" class="size-medium wp-image-576 alignnone" src="/wp-content/uploads/2016/07/02-import-ts-wizard.jpg" alt="02 Import TS Wizard" width="269" height="300" sizes="auto, (max-width: 269px) 100vw, 269px" /></a></p>
<p>Luckily, the fix turned out to be pretty easy once I knew the possible culprit. It turns out that there was some changed made to the Install Software Update step and it causes the Import Wizard to fail. All you have to do is remove the Install Software Update step before exporting your Task Sequence from a down level CM site. If you do not have access to the site but only to the exported Task Sequence, you can still fix it and here is how:</p>
<ol>
<li>The exported Task Sequence is contained in a zip file. Using Windows Explorer, extract the zip file into a working directory. For my example, I have unzipped my TS export called W10 BIOS to UEFI.<br />
<a href="/wp-content/uploads/2016/07/03-exported-ts.jpg"><img loading="lazy" data-attachment-id="577" data-orig-size="389,201" class="alignnone size-medium wp-image-577" src="/wp-content/uploads/2016/07/03-exported-ts.jpg" alt="03 Exported TS" width="300" height="155" sizes="auto, (max-width: 300px) 100vw, 300px" /></a></li>
<li>Navigate into the SMS_TaskSequencePackage directory and then the ID of the TS. Mine happens to be PS10003C.<br />
<a href="/wp-content/uploads/2016/07/04-exported-ts.jpg"><img loading="lazy" data-attachment-id="579" data-orig-size="501,135" class="alignnone size-medium wp-image-579" src="/wp-content/uploads/2016/07/04-exported-ts.jpg" alt="04 Exported TS" width="300" height="81" sizes="auto, (max-width: 300px) 100vw, 300px" /></a></li>
<li>Edit the object.xml file using Notepad (or your favorite editor). Look for the step that contains &#8220;SMS_TaskSequence_InstallUpdateAction&#8221; and delete everything between the opening &lt;step&gt; and closing &lt;/step&gt; like highlighted in the screen shot below and then save the file. NOTE: You might need to run it as administrator depending on the location of your extracted files.<br />
<a href="/wp-content/uploads/2016/07/04-object-xml.jpg"><img loading="lazy" data-attachment-id="578" data-orig-size="1228,777" class="alignnone size-medium wp-image-578" src="/wp-content/uploads/2016/07/04-object-xml.jpg" alt="04 object.xml" width="300" height="190" sizes="auto, (max-width: 300px) 100vw, 300px" /></a></li>
<li>Re-zip up the directory structure and then you should be able to import the Task Sequence without any issues.</li>
</ol>
<p>Microsoft is aware of the issue, but hopefully this process helps out until it gets fixed.</p>
<p>Originally posted on <a href="/">https://miketerrill.net/</a></p>
