---
title: "Better together-BranchCache and Nomad…wait, not so fast…"
date: "2017-10-22T18:44:28-07:00"
lastmod: "2017-10-22T18:44:28-07:00"
url: "/2017/10/22/better-together-branchcache-and-nomad-wait-not-so-fast/"
slug: "better-together-branchcache-and-nomad-wait-not-so-fast"
wp_id: 971
categories: ["1E", "ConfigMgr", "OSD", "Windows 10"]
tags: ["1E", "ConfigMgr", "Nomad", "OSD", "P2P", "SCCM", "Win10", "Windows 10"]
description: "A few months ago, I noticed that Nomad had become really slow almost to the point that I thought I had a serious problem with my home lab. It did not matter if it was a virtual machine or a physical machine...."
comments: true
---

<p>A few months ago, I noticed that Nomad had become really slow almost to the point that I thought I had a serious problem with my home lab. It did not matter if it was a virtual machine or a physical machine. Downloading content from a distribution point using Nomad had become painfully slow (averaging 1 blk/s). However, downloading without using Nomad was completely normal. I could also copy files using SMB from the distribution point at normal speeds and also download using HTTP using the browser. By the way, this is a good troubleshooting step. Look in the CAS.log for the DP location for the package, it will look something like this:</p>
<p><a href="/wp-content/uploads/2017/10/001-cas-log.jpg"><img loading="lazy" data-attachment-id="973" data-orig-size="1270,274" class="alignnone size-full wp-image-973" src="/wp-content/uploads/2017/10/001-cas-log.jpg" alt="" width="1176" height="254" sizes="auto, (max-width: 1176px) 100vw, 1176px" /></a></p>
<p>Then copy and paste that URL in IE or Edge</p>
<p><a href="/wp-content/uploads/2017/10/002-ie.jpg"><img loading="lazy" data-attachment-id="975" data-orig-size="1058,268" class="alignnone size-full wp-image-975" src="/wp-content/uploads/2017/10/002-ie.jpg" alt="" width="1058" height="268" sizes="auto, (max-width: 1058px) 100vw, 1058px" /></a></p>
<p>Then try downloading a big file and see what kind of transfer speeds you are getting with what you expect:</p>
<p><a href="/wp-content/uploads/2017/10/003-download.jpg"><img loading="lazy" data-attachment-id="976" data-orig-size="626,199" class="alignnone size-full wp-image-976" src="/wp-content/uploads/2017/10/003-download.jpg" alt="" width="626" height="199" sizes="auto, (max-width: 626px) 100vw, 626px" /></a></p>
<p>Downloading a similar package using Nomad yielded the following painful 1 blk/s (typically it would be about 100x this value):</p>
<p><a href="/wp-content/uploads/2017/10/04-nomad-http.jpg"><img loading="lazy" data-attachment-id="977" data-orig-size="1216,687" class="alignnone size-full wp-image-977" src="/wp-content/uploads/2017/10/04-nomad-http.jpg" alt="" width="1176" height="664" sizes="auto, (max-width: 1176px) 100vw, 1176px" /></a></p>
<p>This system is on a gig network with a gig interface card but only using 584 Kbps?:</p>
<p><a href="/wp-content/uploads/2017/10/05-584-kbps.jpg"><img loading="lazy" data-attachment-id="978" data-orig-size="666,594" class="alignnone size-full wp-image-978" src="/wp-content/uploads/2017/10/05-584-kbps.jpg" alt="" width="666" height="594" sizes="auto, (max-width: 666px) 100vw, 666px" /></a></p>
<p>Looking a little closer at the Network Activity in the Resource Monitor I saw PeerDist running and remembered that I had enabled BranchCache in my lab to do some testing:</p>
<p><a href="/wp-content/uploads/2017/10/05-resource-monitor.jpg"><img loading="lazy" data-attachment-id="979" data-orig-size="1229,534" class="alignnone size-full wp-image-979" src="/wp-content/uploads/2017/10/05-resource-monitor.jpg" alt="" width="1176" height="511" sizes="auto, (max-width: 1176px) 100vw, 1176px" /></a></p>
<p>Sure enough, the BranchCache service was running:</p>
<p><a href="/wp-content/uploads/2017/10/06-services.jpg"><img loading="lazy" data-attachment-id="980" data-orig-size="1006,593" class="alignnone size-full wp-image-980" src="/wp-content/uploads/2017/10/06-services.jpg" alt="" width="1006" height="593" sizes="auto, (max-width: 1006px) 100vw, 1006px" /></a></p>
<p>After stopping (and disabling) the BranchCache service, there was a little hiccup in the Nomad log:</p>
<p><a href="/wp-content/uploads/2017/10/07-file-incomplete.jpg"><img loading="lazy" data-attachment-id="981" data-orig-size="1216,687" class="alignnone size-full wp-image-981" src="/wp-content/uploads/2017/10/07-file-incomplete.jpg" alt="" width="1176" height="664" sizes="auto, (max-width: 1176px) 100vw, 1176px" /></a></p>
<p>But shortly afterward, things were back to normal (getting about ~30 Mbps):</p>
<p><a href="/wp-content/uploads/2017/10/08-26-6-mbps.jpg"><img loading="lazy" data-attachment-id="982" data-orig-size="666,593" class="alignnone size-full wp-image-982" src="/wp-content/uploads/2017/10/08-26-6-mbps.jpg" alt="" width="666" height="593" sizes="auto, (max-width: 666px) 100vw, 666px" /></a></p>
<p>Still a bit conservative on the network but at least it was moving along again:</p>
<p><a href="/wp-content/uploads/2017/10/09-resource-monitor.jpg"><img loading="lazy" data-attachment-id="983" data-orig-size="1229,534" class="alignnone size-full wp-image-983" src="/wp-content/uploads/2017/10/09-resource-monitor.jpg" alt="" width="1176" height="511" sizes="auto, (max-width: 1176px) 100vw, 1176px" /></a></p>
<p>Nomad log back to normal getting around 100 blk/s:</p>
<p><a href="/wp-content/uploads/2017/10/10-nomad-log.jpg"><img loading="lazy" data-attachment-id="984" data-orig-size="1216,687" class="alignnone size-full wp-image-984" src="/wp-content/uploads/2017/10/10-nomad-log.jpg" alt="" width="1176" height="664" sizes="auto, (max-width: 1176px) 100vw, 1176px" /></a></p>
<p>In summary, I will definitely be letting 1E know about this issue. BranchCache is used for things other than ConfigMgr traffic in the Enterprise (i.e. SharePoint and other web applications). Also, BranchCache could even be used for ConfigMgr traffic that Nomad does not handle (like WSUS, Automatic Client Deployment, etc.), even for Nomad customers!</p>
<p><span style="font:300 16px/26px 'Open Sans', sans-serif;text-align:left;color:rgba(50,50,50,1);text-transform:none;text-indent:0;letter-spacing:normal;text-decoration:none;word-spacing:0;float:none;display:inline !important;white-space:normal;orphans:2;font-size-adjust:none;font-stretch:normal;background-color:transparent;">Originally posted on </span><a href="/">https://miketerrill.net/</a></p>
