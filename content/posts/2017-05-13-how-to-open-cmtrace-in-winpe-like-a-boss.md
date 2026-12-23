---
title: "How to open CMTrace in WinPE like a boss"
date: "2017-05-13T08:29:15-07:00"
lastmod: "2017-05-13T08:30:57-07:00"
url: "/2017/05/13/how-to-open-cmtrace-in-winpe-like-a-boss/"
slug: "how-to-open-cmtrace-in-winpe-like-a-boss"
wp_id: 567
categories: ["ConfigMgr", "OSD", "Windows 10"]
tags: ["CMTrace", "ConfigMgr", "OSD", "WinPE"]
description: "If you have ever done OSD, then chances are you have had to open up CMTrace a time or two to look at the smsts.log file. CMTrace displays one of the most annoying pop up boxes of all times and it is usually hiding..."
comments: true
---

<p>If you have ever done OSD, then chances are you have had to open up CMTrace a time or two to look at the smsts.log file. CMTrace displays one of the most annoying pop up boxes of all times and it is usually hiding behind the running task sequence dialog window: <em>&#8220;Do you want to make this program the default viewer for log files?&#8221;</em></p>
<p><a href="/wp-content/uploads/2016/05/01-do-you-want-to.jpg"><img loading="lazy" data-attachment-id="568" data-orig-size="1024,768" class="alignnone size-medium wp-image-568" src="/wp-content/uploads/2016/05/01-do-you-want-to.jpg" alt="01 Do you want to" width="300" height="225" sizes="auto, (max-width: 300px) 100vw, 300px" /></a></p>
<p>The answer is yes for the millionth time! Wouldn&#8217;t it be nice if it just did this automatically and never asked you again? If I had to guess, I bet you are shaking your head yes. For this post, I am going to show you how to modify your boot images so that it never asks you this annoying question again while running in WinPE.</p>
<p>Several years ago (back in 2009) I developed a solution on how to automatically open CMTrace (called Trace32 back in those days) for a debug task sequence. I finally got around to blogging the solution a few years ago and it is called <a href="/2014/09/26/configmgr-2012-osd-automatically-open-smsts-log/">ConfigMgr 2012 OSD: Automatically Open SMSTS log</a>. This contains the important registry keys that we need to set in order to bake this into our boot images (and thus eliminating these three steps for the WinPE phases).</p>
<ol>
<li>The first thing we need to do is create a directory that we can use to mount our boot images (for example, MD d:\mount).</li>
<li>Next we need to mount the boot image. This can be done using dism (be sure to run it from an elevated command prompt that has dism in the path &#8211; like the Deployment and Imaging Tools Environment short cut under Windows Kits). Select the boot image you would like to modify, I am using the default x86 boot image (in this example Configuration Manager is installed in D:\Program Files\):<br />
Dism /mount-wim /wimfile:&#8221;D:\Program Files\Microsoft Configuration Manager\OSD\boot\i386\boot.wim&#8221; /index:1 /mountdir:D:\mount</li>
<li>Now we need to load the DEFAULT registry hive from the WinPE image. In my other blog post, we are creating the key in the HKEY Current User, however, since this is an offline registry, we are going to set it in the HKEY User hive which is what HKCU loads defaults from:<br />
Reg load HKU\winpe d:\mount\Windows\System32\config\default</li>
<li>Now that we have the offline registry loaded, we can create the entries that we need. We will create the following registry keys that causes CMTrace to launch that annoying pop up box if they don&#8217;t already exist:<br />
Reg add HKU\winpe\Software\Classes\.lo_ /ve /d Log.File /f<br />
Reg add HKU\winpe\Software\Classes\.log /ve /d Log.File /f<br />
Reg add HKU\winpe\Software\Classes\Log.File\shell\open\command /ve /d &#8220;\&#8221;x:\sms\bin\x64\CMTrace.exe\&#8221; \&#8221;%1\&#8221;&#8221; /f<br />
NOTE: I used to put CMTrace in the Windows\System32 directory, but this is no longer needed since x:\sms\bin\i386 (use this path above for 32-bit boot images) and x:\sms\bin\x64 are now in the path now and ConfigMgr places the proper architecture of CMTrace in these locations by default. Also, be careful of smart quotes if copying and pasting.</li>
<li>Next, unload the WinPE registry:<br />
Reg unload HKU\winpe</li>
<li>Now we need to unmount the WIM file and commit the changes:<br />
Dism /unmount-wim /mountdir:d:\mount /commit</li>
<li>In the Configuration Manager Console, select the boot image and update the distribution points. Generate new boot media based on the modified boot image, boot up a system (or PXE boot) and test by opening up a command prompt and typing CMTrace.</li>
</ol>
<p>If everything worked right, CMTrace will open up without asking you &#8220;Do you want to make this program the default viewer for log files?&#8221;, as it already knows the answer. Repeat for other boot images you would like to modify. Here is a <a href="https://1drv.ms/t/s!ApeSspcdSGMlhZ4OnWL7qrrSvqnZdQ" target="_blank" rel="noopener noreferrer">link</a> to a text file that can be downloaded and renamed to .bat.</p>
<p>If you think this should automatically be in Configuration Manager, head on over to User Voice and vote for <a href="https://configurationmanager.uservoice.com/forums/300492-ideas/suggestions/19269823-stop-cmtrace-from-asking-us-if-we-want-to-use-it-a" target="_blank" rel="noopener noreferrer">Stop CMTrace from asking us if we want to use it as the default viewer for log files in WinPE</a>.</p>
<p>Originally posted on <a href="/">https://miketerrill.net/</a></p>
