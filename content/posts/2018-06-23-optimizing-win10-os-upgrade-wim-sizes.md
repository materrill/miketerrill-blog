---
title: "Optimizing Win10 OS Upgrade WIM Sizes"
date: "2018-06-23T09:16:49-07:00"
lastmod: "2018-06-23T09:16:49-07:00"
url: "/2018/06/23/optimizing-win10-os-upgrade-wim-sizes/"
slug: "optimizing-win10-os-upgrade-wim-sizes"
wp_id: 1044
categories: ["ConfigMgr", "OSD", "Windows 10"]
tags: ["1703", "1709", "ConfigMgr", "DISM", "ISO", "OSD", "SCCM", "WIM", "Win10", "Windows 10"]
description: "If you are using the full Win10 media to perform OS upgrades (like using a Configuration Manager Task Sequence), then you are going to want to put the install.wim on a diet. In addition, if you are servicing your WIM..."
comments: true
---

<p>If you are using the full Win10 media to perform OS upgrades (like using a Configuration Manager Task Sequence), then you are going to want to put the install.wim on a diet. In addition, if you are servicing your WIM with the latest patches, you want to make sure that you are doing it in a way that does not bloat the WIM. My colleagues and I have played with various ways to optimize the WIM size so that we could keep it current and also keep upgrade times to a minimum. In the past at <a href="https://mmsmoa.com/" target="_blank" rel="noopener">MMSMOA</a> and on Twitter, I have presented the follow graphic on what happens to the WIM size if you &#8216;stack&#8217; CUs:</p>
<p><a href="/wp-content/uploads/2018/06/wim-sizes.jpg"><img loading="lazy" data-attachment-id="1045" data-orig-size="474,283" class="alignnone size-full wp-image-1045" src="/wp-content/uploads/2018/06/wim-sizes.jpg" alt="" width="474" height="283" sizes="auto, (max-width: 474px) 100vw, 474px" /></a></p>
<p>The first blue bar represents the original Windows 10 1703 x64 install.wim. The subsequent blue bars represent applying the latest CU to the original install.wim. The orange bars represent stacking the CUs, so it would be install.wim + CU1 + CU2 + CU3 + CU4 + CU5 + CU6. As you can see, the WIM size grows an extra 1.12 GB larger when it is done this way. The lesson learned here is do not stack CUs and always apply the latest CU to the latest available install.wim. By the way, unless you are replacing the install.wim in the source directory of your OS Upgrade package each month, the Servicing option in Configuration Manager will end up stacking CUs since it will start from the previously serviced WIM (oh &#8211; and it will want to patch multiple indexes if those exist making the process take forever).</p>
<p>That analysis was done on Windows 10 1703, however, things changed a bit with the 1709 release. Someone at Microsoft got lazy and thought it would be a great idea to put not 2, not 3, but 6 indexes in the 1709 WIM.</p>
<p><a href="/wp-content/uploads/2018/06/01-1709-indexes.jpg"><img loading="lazy" data-attachment-id="1046" data-orig-size="596,616" class="alignnone size-medium wp-image-1046" src="/wp-content/uploads/2018/06/01-1709-indexes.jpg" alt="" width="290" height="300" sizes="auto, (max-width: 290px) 100vw, 290px" /></a></p>
<p>You are probably think &#8211; &#8216;yeah, but WIMs are single instance so it shouldn&#8217;t make that much of a difference&#8217;. WRONG! What you want to do (unless of course you are deploying all of those other releases) is export the index you need (in our case Enterprise).</p>
<p>Starting with the install.wim from the ISO en_windows_10_multi-edition_vl_version_1709_updated_dec_2017_x64_dvd_100406172.iso (remember &#8211; you want to start with the latest available media from Microsoft), we see that the size is 4.05 GB</p>
<p><a href="/wp-content/uploads/2018/06/02-1709-1712-org.jpg"><img loading="lazy" data-attachment-id="1047" data-orig-size="363,509" class="alignnone size-full wp-image-1047" src="/wp-content/uploads/2018/06/02-1709-1712-org.jpg" alt="" width="363" height="509" sizes="auto, (max-width: 363px) 100vw, 363px" /></a></p>
<p>Now, export index 3 to a new WIM in folder 1709.1712.ORG.1</p>
<p>dism /export-image /sourceimagefile:e:\win10\1709\1709.1712.ORG\install.wim /sourceindex:3 /destinationimagefile:e:\win10\1709\1709.1712.ORG.1\install.wim</p>
<p>And notice the size of the WIM is now 3.63 GB (a 0.42 GB savings).</p>
<p><a href="/wp-content/uploads/2018/06/03-1709-1712-org-1.jpg"><img loading="lazy" data-attachment-id="1049" data-orig-size="363,509" class="alignnone size-full wp-image-1049" src="/wp-content/uploads/2018/06/03-1709-1712-org-1.jpg" alt="" width="363" height="509" sizes="auto, (max-width: 363px) 100vw, 363px" /></a></p>
<p>Now I have read some other blogs recently that follow a very similar procedure as below, but they all are missing one critical step &#8211; adding in .NET. Now you are wondering &#8216;why add .NET?&#8217;. The ultimate goal is to NOT have to apply the CU after the OS Upgrade. If you upgrade a system running 1607 that has .NET installed with a 1709 WIM with the latest CU but without .NET, guess what happens? On the first scan the system will want to download the latest CU and apply it turning our 60 &#8211; 120 minute upgrade into a 120 &#8211; 240 minute upgrade. Props to my colleague <a href="https://twitter.com/jeffctangsoo10" target="_blank" rel="noopener">Jeff Carreon</a> for discovering this last summer (2017). So we have been adding .NET as a base standard to all of our WIMs since then to prevent this from happening.</p>
<p>Adding .NET is simple. I like to copy the install.wim out to a Temp directory and then re-export the WIM each time (Sorry &#8211; I don&#8217;t have this scripted yet but the first part is a one time process to get to the WIM that we will use each month).</p>
<p>Copy install.wim from 1709.1712.ORG.1 to Temp</p>
<p>Add .NET</p>
<p>dism /mount-image /imagefile:e:\win10\1709\Temp\install.wim /index:1 /mountdir:e:\win10\1709\mount<br />
dism /image:e:\win10\1709\mount /enable-feature /featurename:NetFx3 /All /LimitAccess /Source:g:\sources\sxs<br />
dism /commit-image /mountdir:e:\win10\1709\mount<br />
dism /image:e:\win10\1709\mount /get-features /format:table<br />
dism /unmount-image /mountdir:e:\win10\1709\mount /commit</p>
<p>Notice the size of the WIM is now 3.79 GB.</p>
<p>Export index 1 to a new WIM in folder 1709.1712.ORG.1.NET</p>
<p>dism /export-image /sourceimagefile:e:\win10\1709\Temp\install.wim /sourceindex:1 /destinationimagefile:e:\win10\1709\1709.1712.ORG.1.NET\install.wim</p>
<p>Now the size of the WIM is 3.70 GB (0.09 GB less).</p>
<p><a href="/wp-content/uploads/2018/06/03-1709-1712-org-net.jpg"><img loading="lazy" data-attachment-id="1048" data-orig-size="363,509" class="alignnone size-full wp-image-1048" src="/wp-content/uploads/2018/06/03-1709-1712-org-net.jpg" alt="" width="363" height="509" sizes="auto, (max-width: 363px) 100vw, 363px" /></a>This is your new install.wim starting point until Microsoft releases an updated media ISO.</p>
<p>We service our WIM on the third Tuesday of the month. This gives one week to discover any issues with the released patches (not like that has ever happened) before making a change to our production WIM.</p>
<p><strong>May 2018 Servicing:</strong></p>
<p>The first patch that we apply to the WIM is the latest <a href="https://docs.microsoft.com/en-us/windows/deployment/update/servicing-stack-updates" target="_blank" rel="noopener">Servicing Stack Update</a>. It is not only important to do this, it is critical that you do it if you want your WIM to work correctly. Also, pay attention to the fine print on the KB articles for the CUs and you will likely see something like this at the bottom:</p>
<p><a href="/wp-content/uploads/2018/06/04-ssu-notice.jpg"><img loading="lazy" data-attachment-id="1050" data-orig-size="1068,207" class="alignnone size-full wp-image-1050" src="/wp-content/uploads/2018/06/04-ssu-notice.jpg" alt="" width="700" height="136" sizes="auto, (max-width: 700px) 100vw, 700px" /></a></p>
<p>Again, copy the install.wim from 1709.1712.ORG.1.NET to Temp and mount the WIM:</p>
<p>dism /mount-image /imagefile:e:\win10\1709\Temp\install.wim /index:1 /mountdir:e:\win10\1709\mount</p>
<p>Add in May Servicing Stack <a href="https://support.microsoft.com/en-us/help/4132650/servicing-stack-update-for-windows-10-version-1709-may-21-2018" target="_blank" rel="noopener">KB4132650</a>.</p>
<p>dism /image:e:\win10\1709\mount /add-package /packagepath:e:\win10\1709\temp\windows10.0-kb4132650-x64_80c6e23ef266c2848e69946133cc800a5ab9d6b3.msu</p>
<p>The next patch that we apply is the one for Adobe Flash Player. The latest available in May was <a href="https://support.microsoft.com/en-us/help/4093110/security-update-for-adobe-flash-player" target="_blank" rel="noopener">KB4093110</a> (however, check for a new one each time).</p>
<p>dism /image:e:\win10\1709\mount /add-package /packagepath:e:\win10\1709\temp\windows10.0-kb4093110-x64_2422543693a0939d7f7113ac13d97a272a3770bb.msu</p>
<p>Add in May quality CU <a href="https://support.microsoft.com/en-us/help/4103714/windows-10-update-kb4103714" target="_blank" rel="noopener">KB4103714</a>.</p>
<p>dism /image:e:\win10\1709\mount /add-package /packagepath:e:\win10\1709\temp\windows10.0-kb4103714-x64_97bad62ead2010977fa1e9b5226e77dd9e5a5cb7.msu</p>
<p>Commit the image</p>
<p>dism /commit-image /mountdir:e:\win10\1709\mount</p>
<p>Unmount the image:</p>
<p>dism /unmount-image /mountdir:e:\win10\1709\mount /commit</p>
<p>Notice the size of the patched install.wim is 4.60 GB.</p>
<p>Export index 1 to a new WIM in folder 1709.1712.ORG.1.NET.461</p>
<p>dism /export-image /sourceimagefile:e:\win10\1709\Temp\install.wim /sourceindex:1 /destinationimagefile:e:\win10\1709\1709.1712.ORG.1.NET.461\install.wim</p>
<p>Now notice the size of the install.wim is 4.45 GB (saving an additional 0.15 GB). Not bad for a fully patched WIM with .NET and it is only 0.40 GB larger than the original multi-index WIM.</p>
<p><a href="/wp-content/uploads/2018/06/05-1709-1712-org-1-net-461.jpg"><img loading="lazy" data-attachment-id="1051" data-orig-size="363,509" class="alignnone size-full wp-image-1051" src="/wp-content/uploads/2018/06/05-1709-1712-org-1-net-461.jpg" alt="" width="363" height="509" sizes="auto, (max-width: 363px) 100vw, 363px" /></a></p>
<p>NOTE: I have also experimented with using clean up image, component cleanup and reset base (dism /image:e:\win10\1709\mount /cleanup-image /startcomponentcleanup /resetbase) and it did manage to produce a slightly smaller WIM (4.42 GB), dism reports an error (Error: 0x800f0806 The operation could not be completed due to pending operations) and my guess is that there are online operations that need to be done for .NET. So for now I am leaving this step out.</p>
<p>Take this new patched install.wim with .NET and replace the one in your OS Upgrade Package each month.</p>
<p>The first time you do this, be sure to go into the OS Upgrade package and &#8216;reload&#8217; the image properties:</p>
<p><a href="/wp-content/uploads/2018/06/06-reload.jpg"><img loading="lazy" data-attachment-id="1052" data-orig-size="596,616" class="alignnone size-full wp-image-1052" src="/wp-content/uploads/2018/06/06-reload.jpg" alt="" width="596" height="616" sizes="auto, (max-width: 596px) 100vw, 596px" /></a></p>
<p>Then you will notice that it only lists one index:</p>
<p><a href="/wp-content/uploads/2018/06/06-reload-1.jpg"><img loading="lazy" data-attachment-id="1053" data-orig-size="596,616" class="alignnone size-full wp-image-1053" src="/wp-content/uploads/2018/06/06-reload-1.jpg" alt="" width="596" height="616" sizes="auto, (max-width: 596px) 100vw, 596px" /></a></p>
<p>Go into any Task Sequences that use this OS Upgrade package and make sure that all of the Upgrade Operating System steps reflect image index 1 for the edition:</p>
<p><a href="/wp-content/uploads/2018/06/07-pre-cache-ts.jpg"><img loading="lazy" data-attachment-id="1054" data-orig-size="761,640" class="alignnone size-full wp-image-1054" src="/wp-content/uploads/2018/06/07-pre-cache-ts.jpg" alt="" width="700" height="589" sizes="auto, (max-width: 700px) 100vw, 700px" /></a></p>
<p><a href="/wp-content/uploads/2018/06/08-upgrade-ts.jpg"><img loading="lazy" data-attachment-id="1055" data-orig-size="761,640" class="alignnone size-full wp-image-1055" src="/wp-content/uploads/2018/06/08-upgrade-ts.jpg" alt="" width="700" height="589" sizes="auto, (max-width: 700px) 100vw, 700px" /></a></p>
<p>Originally posted on <a href="/">https://miketerrill.net/</a></p>
