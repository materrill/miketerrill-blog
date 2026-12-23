---
title: "USB Flash Drives, UEFI and large WIMs"
date: "2016-10-16T19:50:26-07:00"
lastmod: "2017-07-16T10:27:42-07:00"
url: "/2016/10/16/usb-flash-drives-uefi-and-large-wims/"
slug: "usb-flash-drives-uefi-and-large-wims"
wp_id: 592
categories: ["ConfigMgr", "OSD", "Windows 10"]
tags: ["ConfigMgr", "OSD", "SCCM", "SecureBoot", "UEFI", "UFD", "USB", "Win10", "Windows 10", "Windows Server 2016", "WinPE"]
description: "If you have already started working with UEFI devices, then you have probably figured out a few of the gotchas when it comes to booting these devices. First, you need to boot the device using the native architecture...."
comments: true
---

<p>If you have already started working with UEFI devices, then you have probably figured out a few of the gotchas when it comes to booting these devices. First, you need to boot the device using the native architecture. So, if the device you are attempting to boot is a 64-bit device, then it needs to boot with a 64-bit boot image. Second, if you are using a USB Flash Drive, then you probably have realized that UEFI devices will not boot from a NTFS formatted flash drive. The flash drive needs to be formatted using FAT32 in order to boot UEFI. That is all fine and dandy, but what happens if you have a large WIM file (one that is greater than 4GB, like the Windows Server 2016 install.wim that is 4.38GB) that you need to copy onto the flash drive? The short answer is that you can&#8217;t, at least on the FAT32 partition. You can always split the WIM, but what fun is that? Plus, it sounds like extra work to me. Lucky for you, with the right USB flash drive and the information in this blog post, I will show you have you can fit that 4+GB WIM on your flash drive and still boot UEFI (because if you are still using BIOS, stop reading now and switch your system to UEFI).</p>
<p>The trick is to create multiple partitions on your flash drive, just like you do (or like Windows setup does for you) when you install Windows in UEFI mode. The problem is a limitation for creating multiple partitions on removable media. By flipping the &#8216;removable bit&#8217; on the flash drive, you can then use diskpart to create a bootable FAT32 partition (large enough to fit all of the boot files) and then a second NTFS partition that contains the large WIM file (along with the other setup files that are needed. There are a few utilities out there on the Internet, like BootIT from Lexar (although I could not get it to work on some new Lexar USB flash drives that I just bought), that may or may not do the trick for you (NOTE: this does not work on all USB flash drives and you might toast your flash drive so use at your own risk). There are also some other tools that you might come across if you search long enough (and on some sketchy sites), but once again &#8211; use at your own risk. Hopefully one day soon, Windows will allow us to partition removable media since eventually most devices will be class 3 UEFI and WIM files are getting larger, not smaller.</p>
<p>Lucky for me, the SanDisk Ultra 16GB (Model SDCZ45-016G), which I bought at Costco several years ago, already shows up as a basic disk type (in other words, not removable), and allows me to create multiple partitions so that I can make it bootable in a UEFI configured system and still have the ability to copy large WIM files onto it.</p>
<p><a href="/wp-content/uploads/2016/10/sandisk-ultra-16gb.jpg"><img loading="lazy" data-attachment-id="607" data-orig-size="3264,2448" class="alignnone size-medium wp-image-607" src="/wp-content/uploads/2016/10/sandisk-ultra-16gb.jpg" alt="sandisk-ultra-16gb" width="300" height="225" sizes="auto, (max-width: 300px) 100vw, 300px" /></a><a href="/wp-content/uploads/2016/10/002-disk-management-disk-type.jpg"><img loading="lazy" data-attachment-id="608" data-orig-size="400,250" class="alignnone size-medium wp-image-608" src="/wp-content/uploads/2016/10/002-disk-management-disk-type.jpg" alt="002-disk-management-disk-type" width="300" height="188" sizes="auto, (max-width: 300px) 100vw, 300px" /></a></p>
<p>It also looks like these are still available on Amazon (although I cannot guarantee that they are like the Costco model apart from the matching characters on the model number).</p>
<p>The process:</p>
<ol>
<li>Plug in the flash drive and open up an elevated command prompt. Run the following commands:<br />
diskpart<br />
list disk<br />
select disk x (where x is the disk # of your flash drive)<br />
clean (this is a destructive process, so be sure you have the correct drive and have backed up anything you want to keep)<br />
create partition primary size=500<br />
format fs=fat32 quick<br />
active<br />
assign<br />
create partition primary (this creates the second partition)<br />
format fs=ntfs quick<br />
assign<br />
exit<br />
<a href="/wp-content/uploads/2016/10/001-diskpart.jpg"><img loading="lazy" data-attachment-id="609" data-orig-size="979,1040" class="alignnone size-medium wp-image-609" src="/wp-content/uploads/2016/10/001-diskpart.jpg" alt="001-diskpart" width="282" height="300" sizes="auto, (max-width: 282px) 100vw, 282px" /></a><a href="/wp-content/uploads/2016/10/002-disk-management.jpg"><img loading="lazy" data-attachment-id="610" data-orig-size="754,597" class="alignnone size-medium wp-image-610" src="/wp-content/uploads/2016/10/002-disk-management.jpg" alt="002-disk-management" width="300" height="238" sizes="auto, (max-width: 300px) 100vw, 300px" /></a></li>
<li>For this example, we will use the Windows Server 2016 ISO (you could also do the same with Configuration Manager OSD Media). Mount the ISO (in this example, it is on drive E:) and copy the subfolders boot and efi and files bootmgr and bootmgr.efi to the fat32 drive that was created above (in this example, it is on drive F:).<br />
<a href="/wp-content/uploads/2016/10/003-copy-files.jpg"><img loading="lazy" data-attachment-id="611" data-orig-size="1745,530" class="alignnone size-medium wp-image-611" src="/wp-content/uploads/2016/10/003-copy-files.jpg" alt="003-copy-files" width="300" height="91" sizes="auto, (max-width: 300px) 100vw, 300px" /></a></li>
<li>On the fat32 drive create a subfolder called sources.<br />
<a href="/wp-content/uploads/2016/10/004-copy-files.jpg"><img loading="lazy" data-attachment-id="612" data-orig-size="855,831" class="alignnone size-medium wp-image-612" src="/wp-content/uploads/2016/10/004-copy-files.jpg" alt="004-copy-files" width="300" height="292" sizes="auto, (max-width: 300px) 100vw, 300px" /></a></li>
<li>On the Windows Server 2016 ISO drive, navigate to the sources directory. Locate the boot.wim and copy it to the fat32 drive in the sources subfolder.<br />
<a href="/wp-content/uploads/2016/10/005-copy-files.jpg"><img loading="lazy" data-attachment-id="613" data-orig-size="1745,543" class="alignnone size-medium wp-image-613" src="/wp-content/uploads/2016/10/005-copy-files.jpg" alt="005-copy-files" width="300" height="93" sizes="auto, (max-width: 300px) 100vw, 300px" /></a></li>
<li>Copy the entire contents of the Windows Server 2016 ISO drive to the ntfs drive (in this example, it is on drive G:).<br />
<a href="/wp-content/uploads/2016/10/006-copy-files.jpg"><img loading="lazy" data-attachment-id="614" data-orig-size="1746,521" class="alignnone size-medium wp-image-614" src="/wp-content/uploads/2016/10/006-copy-files.jpg" alt="006-copy-files" width="300" height="90" sizes="auto, (max-width: 300px) 100vw, 300px" /></a></li>
<li>Optionally name the partitions on the USB flash drive for easy identification.<br />
<a href="/wp-content/uploads/2016/10/007-disk-management.jpg"><img loading="lazy" data-attachment-id="615" data-orig-size="754,597" class="alignnone size-medium wp-image-615" src="/wp-content/uploads/2016/10/007-disk-management.jpg" alt="007-disk-management" width="300" height="238" sizes="auto, (max-width: 300px) 100vw, 300px" /></a></li>
</ol>
<p>Now you should be able to boot right up using the USB flash drive in UEFI mode and in this case proceed to install Windows Server 2016.</p>
<p>Originally posted on <a href="/">https://miketerrill.net/</a></p>
