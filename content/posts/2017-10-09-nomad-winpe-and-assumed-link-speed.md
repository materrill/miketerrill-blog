---
title: "Nomad, WinPE and Assumed Link Speed"
date: "2017-10-09T20:31:35-07:00"
lastmod: "2017-10-09T20:31:35-07:00"
url: "/2017/10/09/nomad-winpe-and-assumed-link-speed/"
slug: "nomad-winpe-and-assumed-link-speed"
wp_id: 968
categories: ["1E", "ConfigMgr", "OSD", "Windows 10"]
tags: ["1E", "ConfigMgr", "Nomad", "OSD", "Win10", "Windows 10", "WinPE"]
description: "Lately, we have been ramping up our OSD in one of our test environments. One of the servers that hosts some of our test VMs sits behind a pretty solid firewall with only the required ports open for Configuration..."
comments: true
---

<p>Lately, we have been ramping up our OSD in one of our test environments. One of the servers that hosts some of our test VMs sits behind a pretty solid firewall with only the required ports open for Configuration Manager traffic. OSD was rocking and rolling along and then we started to &#8216;Nomadize&#8217; the Task Sequence. First test and the TS fell over on the first step that attempted to get content (which previously worked).</p>
<p>This one had me scratching my head as I pretty much know Nomad inside and out. It uses the same ports as Configuration Manager when getting content from a Distribution Point. I have seen where proxies have been configured (even for system), but this usually doesn&#8217;t break. It just makes it slower than it needs to be since the proxy slows things down. After combing the log, one line in particular caught my eye:</p>
<p>LinkSpeed {url} cannot be calculated (try using AssumedLinkSpeed setting)</p>
<p><a href="/wp-content/uploads/2017/10/nomad-linkspeed.png"><img loading="lazy" data-attachment-id="969" data-orig-size="899,195" class="alignnone size-full wp-image-969" src="/wp-content/uploads/2017/10/nomad-linkspeed.png" alt="" width="899" height="195" sizes="auto, (max-width: 899px) 100vw, 899px" /></a></p>
<p>I turns out Ping (ICMP) was blocked on the firewall and Nomad was not able to calculate an initial link speed value. On the full client, there is a setting in the registry called AssumedLinkSpeed (referenced in the log). It will use this value instead when it cannot initially reach the DP via ICMP. For this task sequence, we were in WinPE since it was a bare metal build. There is a step in the task sequence actions called Install and Configure Nomad in Windows PE. This step enables Nomad to work in WinPE. As I opened the registry in WinPE, I noticed that AssumedLinkSpeed was missing (and hence the reason for the failure). To correct this, I created a Run Command Line step with the following command directly after each of the Install and Configure Nomad in Windows PE steps:</p>
<p>Step Name: Set Nomad Assumed Link Speed FIX<br />
Command: reg add HKLM\Software\1E\NomadBranch /v AssumedLinkSpeed /t REG_DWORD /d 100 /f</p>
<p>After adding this and rerunning the task sequence is was off and running downloading content. I have submitted a case with the vendor and hopefully it will get fixed in an upcoming hotfix.</p>
<p>Originally posted on <a href="/">https://miketerrill.net/</a></p>
