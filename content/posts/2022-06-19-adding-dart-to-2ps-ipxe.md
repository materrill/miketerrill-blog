---
title: "Adding DaRT to 2PS iPXE"
date: "2022-06-19T20:58:20-07:00"
lastmod: "2022-06-19T20:59:16-07:00"
url: "/2022/06/19/adding-dart-to-2ps-ipxe/"
slug: "adding-dart-to-2ps-ipxe"
wp_id: 1472
categories: ["ConfigMgr", "MEMCM", "OSD"]
tags: ["2PS", "ConfigMgr", "DaRT", "iPXE", "OSD", "PXE", "SCCM", "Win10", "Windows 10", "WinPE"]
description: "The Microsoft Diagnostics and Recovery Toolset (aka DaRT) is a powerful toolset that is available to Software Assurance customers. Johan Arwidmark recently wrote a post called Back to Basics – Reset the Windows 10..."
comments: true
---

<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2022/06/image-12.png"><img loading="lazy" width="1024" height="177" data-attachment-id="1497" data-orig-size="1173,203" src="/wp-content/uploads/2022/06/image-12.png" alt="" class="wp-image-1497" sizes="auto, (max-width: 1024px) 100vw, 1024px" /></a></figure>



<p class="wp-block-paragraph">The <a rel="noreferrer noopener" href="https://docs.microsoft.com/en-us/microsoft-desktop-optimization-pack/dart-v10/" target="_blank">Microsoft Diagnostics and Recovery Toolset</a> (aka DaRT) is a powerful toolset that is available to Software Assurance customers. <a rel="noreferrer noopener" href="https://twitter.com/jarwidmark" target="_blank">Johan Arwidmark</a> recently wrote a post called <a rel="noreferrer noopener" href="https://www.deploymentresearch.com/back-to-basics-reset-the-windows-10-admin-password-using-dart/" target="_blank">Back to Basics &#8211; Reset the Windows 10 Admin Password using DaRT</a> that covers the steps for creating the recovery media. The DaRT Recovery Image Wizard will generate a WIM file and ISO file and it will even create a CD, DVD (if you have one of those attached to your system) or a USB key. For my test below, I was curious and generated my DaRT boot image using Windows 11 21H2 and the corresponding ADK and it worked just fine.</p>



<p class="wp-block-paragraph">If you work in a lab where you do a lot of diagnostics and testing, it can be really handy to add it to a PXE server so that you do not have to keep track of USB keys. I have started using <a rel="noreferrer noopener" href="https://2pintsoftware.com/products/ipxeanywhere/" target="_blank">2Pint Software&#8217;s iPXE Anywhere</a> solution a lot lately and it is mind blowing. Let&#8217;s jump right in and see how we can add our newly generated DaRT boot.wim that we generated.</p>



<ul class="wp-block-list"><li>Create a directory on your IIS server and copy the <strong>boot.wim</strong> to this location (Note: I am just using the default IIS location, C:\inetpub\wwwroot, as this is just a lab): </li></ul>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2022/06/image-7.png"><img loading="lazy" width="762" height="184" data-attachment-id="1486" data-orig-size="762,184" src="/wp-content/uploads/2022/06/image-7.png" alt="" class="wp-image-1486" sizes="auto, (max-width: 762px) 100vw, 762px" /></a></figure>



<ul class="wp-block-list"><li>Copy <strong>Boot.sdi</strong> and <strong>wimboot.x86_64.efi</strong> (assuming this is for 64-bit) from <strong>C:\ProgramData\2Pint Software\2PXE\Remoteinstall\Boot</strong> to the directory that was previously created: </li></ul>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2022/06/image-6.png"><img loading="lazy" width="1024" height="547" data-attachment-id="1485" data-orig-size="1070,572" src="/wp-content/uploads/2022/06/image-6.png" alt="" class="wp-image-1485" sizes="auto, (max-width: 1024px) 100vw, 1024px" /></a></figure>



<ul class="wp-block-list"><li>If you have already staged a CM Boot Image, then you can simply copy one of the bcd files from <strong>C:\ProgramData\2Pint Software\2PXE\Remoteinstall\Tmp</strong> to the directory that was previously created. It should just be called <strong>bcd</strong> with no file extension. Creating the BCD from scratch can be done but is beyond the scope of this blog. The final directory contents should look like the following: </li></ul>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2022/06/image-5.png"><img loading="lazy" width="611" height="149" data-attachment-id="1483" data-orig-size="611,149" src="/wp-content/uploads/2022/06/image-5.png" alt="" class="wp-image-1483" sizes="auto, (max-width: 611px) 100vw, 611px" /></a></figure>



<ul class="wp-block-list"><li>Edit the 2Pint.2PXE.Service.exe.config as admin (the default location is <strong>C:\Program Files\2Pint Software\2PXE</strong>).</li><li>Find the section <strong>&lt;CustomMenuItems&gt;</strong> and add a new entry <strong>&lt;add key=&#8221;CustomWinPEDaRT&#8221; value=&#8221;DaRT&#8221;/&gt;</strong>:</li></ul>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2022/06/image-3.png"><img loading="lazy" width="655" height="261" data-attachment-id="1479" data-orig-size="655,261" src="/wp-content/uploads/2022/06/image-3.png" alt="" class="wp-image-1479" sizes="auto, (max-width: 655px) 100vw, 655px" /></a></figure>



<ul class="wp-block-list"><li>Look for and copy a section called <strong>&lt;add key=&#8221;CustomWimWithFilesFrom2PXE&#8221;</strong>&#8230; (I already modified this one to point to OSDCloud):</li></ul>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2022/06/image-2.png"><img loading="lazy" width="992" height="133" data-attachment-id="1477" data-orig-size="992,133" src="/wp-content/uploads/2022/06/image-2.png" alt="" class="wp-image-1477" sizes="auto, (max-width: 992px) 100vw, 992px" /></a></figure>



<ul class="wp-block-list"><li>Insert it before the closing custom items tag (<strong>&lt;/CustomItems&gt;</strong>) and update the key name and value:</li></ul>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2022/06/image-1.png"><img loading="lazy" width="849" height="154" data-attachment-id="1476" data-orig-size="849,154" src="/wp-content/uploads/2022/06/image-1.png" alt="" class="wp-image-1476" sizes="auto, (max-width: 849px) 100vw, 849px" /></a></figure>



<ul class="wp-block-list"><li>Save the config file and then cycle the 2Pint 2PXE Server service.</li><li>Create a new Virtual directory that points to <strong>C:\inetpub\wwwroot\DaRT</strong>: </li></ul>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2022/06/image-8.png"><img loading="lazy" width="860" height="687" data-attachment-id="1488" data-orig-size="860,687" src="/wp-content/uploads/2022/06/image-8.png" alt="" class="wp-image-1488" sizes="auto, (max-width: 860px) 100vw, 860px" /></a></figure>



<ul class="wp-block-list"><li>Boot a client and notice the new DaRT entry under Other Actions: </li></ul>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2022/06/image-9.png"><img loading="lazy" width="1024" height="768" data-attachment-id="1490" data-orig-size="1024,768" src="/wp-content/uploads/2022/06/image-9.png" alt="" class="wp-image-1490" sizes="auto, (max-width: 1024px) 100vw, 1024px" /></a></figure>



<ul class="wp-block-list"><li>If all works correctly, you will see the files being downloaded via http and you might even see some BranchCache action: </li></ul>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2022/06/image-10.png"><img loading="lazy" width="1024" height="768" data-attachment-id="1492" data-orig-size="1024,768" src="/wp-content/uploads/2022/06/image-10.png" alt="" class="wp-image-1492" sizes="auto, (max-width: 1024px) 100vw, 1024px" /></a></figure>



<ul class="wp-block-list"><li>And then we get the start of the DaRT boot process: </li></ul>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2022/06/image-11.png"><img loading="lazy" width="1024" height="768" data-attachment-id="1494" data-orig-size="1024,768" src="/wp-content/uploads/2022/06/image-11.png" alt="" class="wp-image-1494" sizes="auto, (max-width: 1024px) 100vw, 1024px" /></a></figure>



<p class="wp-block-paragraph">Originally posted on <a href="/">https://miketerrill.net/</a></p>
