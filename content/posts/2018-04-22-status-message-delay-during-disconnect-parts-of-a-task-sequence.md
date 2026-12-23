---
title: "Status Message delay during disconnect parts of a Task Sequence"
date: "2018-04-22T17:21:37-07:00"
lastmod: "2018-04-22T17:21:37-07:00"
url: "/2018/04/22/status-message-delay-during-disconnect-parts-of-a-task-sequence/"
slug: "status-message-delay-during-disconnect-parts-of-a-task-sequence"
wp_id: 1014
categories: ["ConfigMgr", "OSD", "Windows 10"]
tags: ["1802", "ConfigMgr", "OSD", "Win10", "Windows 10", "WinPE"]
description: "Back in my MMSMOA session Hacking the Task Sequence 2014, I presented on what at the time was a unique situation – speeding up Task Sequences that were running in disconnected states. Earlier that year, I was..."
comments: true
---

<p>Back in my <a href="https://mmsmoa.com/" target="_blank" rel="noopener">MMSMOA</a> session Hacking the Task Sequence 2014, I presented on what at the time was a unique situation &#8211; speeding up Task Sequences that were running in disconnected states. Earlier that year, I was creating a demo on how to OSD (Wipe-and-load) over Wi-Fi, only I ran into a problem in the fact it was taking way too long. This was a simple Task Sequence for a Surface Pro 2 and my goal was to get it down to sub 15 minutes. However, even the simple Task Sequence was taking 35+ minutes. No one is going to sit around watching this demo for that long so I need to figure out why it was taking so long.</p>
<p>As for the goals, the looked like this:</p>
<ul>
<li>Goal – to rebuild (refresh) a Surface Pro 2 over Wi-Fi in sub 15 mins</li>
<li>Did not want to make wireless work in WinPE – we already have what we need prior to WinPE</li>
<li>Want to control what was downloaded and therefore ‘download all contents’ before starting the TS was not a viable option</li>
<li>Even with a simple TS, build time was taking 35+ mins</li>
</ul>
<p><a href="/wp-content/uploads/2018/04/001-hts.jpg"><img loading="lazy" data-attachment-id="1015" data-orig-size="1207,661" class="alignnone size-medium wp-image-1015" src="/wp-content/uploads/2018/04/001-hts.jpg" alt="" width="300" height="164" sizes="auto, (max-width: 300px) 100vw, 300px" /></a>When checking out the smsts.log, I noticed that when in WinPE, each step had a ~10 second, then ~25 second, the ~45 second retry delay for each step. This was approximately an additional 80 seconds that were being lost because the task sequence was trying to send a status message back to the management point. And since the device was in WinPE with no Wi-Fi support, it was unable to send these messages. I figured there has to be a way to turn this off and after check with some of my Microsoft contacts, the answer was &#8216;nope &#8211; no way to turn them off&#8217;.</p>
<p>Well, usually where there is a will, there is a way. I started thinking what types of scenarios do not send status message??? Then the light bulb turned on &#8211; Full Media. In a Full Media build, ConfigMgr assumes that the device is not network connected and therefore does not even attempt to send status messages. I just needed to figure out how I could trick the currently running task sequence into thinking it was now running as a Full Media build. Dumping the task sequence variables of each type, I found a variable called _SMSTSMediaType. When it was running my deployed task sequence it was set to BootMedia. When it was running from a Full Media build, it was set to FullMedia.</p>
<p>The solution was then simple &#8211; before restarting into WinPE, change the read-only TS variable _SMSTSMediaType to FullMedia using TSEnv2 (a handy utility from 1E):</p>
<ul>
<li>TSEnv2.exe set _SMSTSMediaType=FullMedia</li>
</ul>
<p>Once back in the new OS, re-enable status messages by changing it back to bootable media (BootMedia):</p>
<ul>
<li>TSEnv2.exe set _SMSTSMediaType=BootMedia</li>
</ul>
<p><a href="/wp-content/uploads/2018/04/002-hts.jpg"><img loading="lazy" data-attachment-id="1016" data-orig-size="1205,662" class="alignnone size-medium wp-image-1016" src="/wp-content/uploads/2018/04/002-hts.jpg" alt="" width="300" height="165" sizes="auto, (max-width: 300px) 100vw, 300px" /></a></p>
<p>Now for the disclaimer &#8211; changing read-only variables is not supported (but it does work).</p>
<p>Now for the good news &#8211; in Configuration Manager Current Branch 1802 there is a new task sequence variable called <a href="https://docs.microsoft.com/en-us/sccm/osd/understand/task-sequence-built-in-variables" target="_blank" rel="noopener">SMSTSDisableStatusRetry</a>. Set this variable to TRUE when you want to turn off the retry functionality and then set it to FALSE when you want to turn it back on. You will have to set it to TRUE if you have multiple reboots during the disconnected state, as it only stays off until the next reboot.</p>
<p>Originally posted on <a href="/">https://miketerrill.net/</a></p>
