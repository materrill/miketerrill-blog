---
title: "Disable Bluetooth File Transfer with Intune"
date: "2024-03-27T18:57:44-07:00"
lastmod: "2024-03-27T18:57:44-07:00"
url: "/2024/03/27/disable-bluetooth-file-transfer-with-intune/"
slug: "disable-bluetooth-file-transfer-with-intune"
wp_id: 1649
categories: ["ConfigMgr", "Intune", "Windows 10"]
tags: ["ConfigMgr", "Intune", "microsoft", "microsoft-intune", "PowerShell", "SCCM", "Security", "windows", "Windows 10"]
description: "March 27, 2024 Update: Add {0000111F-0000-1000-8000-00805F9B34FB} for certain Polycom Bluetooth devices. After figuring out how to Disable Bluetooth File Transfer with ConfigMgr, I figured it would be worth while to..."
comments: true
---

<p class="wp-block-paragraph">March 27, 2024</p>



<figure class="wp-block-image size-large is-resized"><a href="/wp-content/uploads/2024/03/image-1.png"><img loading="lazy" width="648" height="577" data-attachment-id="1663" data-orig-size="648,577" src="/wp-content/uploads/2024/03/image-1.png" alt="" class="wp-image-1663" style="width:322px;height:auto" sizes="auto, (max-width: 648px) 100vw, 648px" /></a></figure>



<p class="wp-block-paragraph">Update: Add {0000111F-0000-1000-8000-00805F9B34FB} for certain Polycom Bluetooth devices.</p>



<p class="wp-block-paragraph">After figuring out how to Disable Bluetooth File Transfer with ConfigMgr, I figured it would be worth while to do this for all of the Intune admins out there. This is easy since all the hard work was already done (figuring out what services to allow).</p>



<p class="wp-block-paragraph">Sign on to the Intune portal and head over to Devices &gt; Configuration profiles and select + Create profile.</p>



<p class="wp-block-paragraph">Under <strong>Platform</strong>, select <strong>Windows 10 and later</strong> and for <strong>Profile type</strong>, select <strong>Settings catalog</strong>, then click <strong>Create</strong>.</p>



<ol class="wp-block-list">
<li>Give it a <strong>Name</strong>, like <strong>Disable Bluetooth File Transfer</strong>, click <strong>Next</strong>.</li>



<li>On the <strong>Configuration settings</strong> step, click <strong>+ Add settings</strong>.</li>



<li>In the <strong>Settings picker</strong>, select <strong>Bluetooth</strong>.</li>



<li>Under the <strong>7 settings in &#8220;Bluetooth&#8221; category</strong>, select <strong>Services Allowed List</strong>, then close the <strong>Settings picker</strong>.</li>



<li>Back on the Configuration settings step, copy and paste the following into the field and then click <strong>Next</strong>:<br>{0000111E-0000-1000-8000-00805F9B34FB};{00001203-0000-1000-8000-00805F9B34FB};{00001108-0000-1000-8000-00805F9B34FB};{00001200-0000-1000-8000-00805F9B34FB};{0000110B-0000-1000-8000-00805F9B34FB};{0000110C-0000-1000-8000-00805F9B34FB};{0000110E-0000-1000-8000-00805F9B34FB};{0000110F-0000-1000-8000-00805F9B34FB};{00001124-0000-1000-8000-00805F9B34FB};{00001801-0000-1000-8000-00805F9B34FB};{00001812-0000-1000-8000-00805F9B34FB};{00001800-0000-1000-8000-00805F9B34FB};{0000180A-0000-1000-8000-00805F9B34FB};{00001813-0000-1000-8000-00805F9B34FB}<br>This will automatically expand and look like the following:<br><img data-attachment-id="1655" data-orig-size="781,886" class="wp-image-1655" style="width: 1000px" src="/wp-content/uploads/2023/02/image.png" alt=""></li>



<li>On the <strong>Scope tags</strong> step, add any necessary <strong>Scope tags</strong>, then click <strong>Next</strong>.<br></li>



<li>On the <strong>Assignments</strong> step, select a group that contains a test machine, then click <strong>Next</strong>.<br></li>



<li>On the <strong>Review + create</strong> step, review all the settings and then click <strong>Create</strong>.</li>
</ol>



<p class="wp-block-paragraph">An easy way to test this is to pair two Windows systems. On Windows, open up the <strong>Bluetooth &amp; other devices</strong> menu in <strong>Settings</strong> and click on <strong>Add Bluetooth or other device</strong>.</p>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2022/10/image-7.png"><img loading="lazy" width="934" height="749" data-attachment-id="1615" data-orig-size="934,749" src="/wp-content/uploads/2022/10/image-7.png" alt="" class="wp-image-1615" sizes="auto, (max-width: 934px) 100vw, 934px" /></a></figure>



<p class="wp-block-paragraph">On the <strong>Add a device</strong> window, select <strong>Bluetooth &#8211; Mice, keyboards, pens, or audio and other kinds of Bluetooth devices</strong>.</p>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2022/10/image-8.png"><img loading="lazy" width="550" height="633" data-attachment-id="1617" data-orig-size="550,633" src="/wp-content/uploads/2022/10/image-8.png" alt="" class="wp-image-1617" sizes="auto, (max-width: 550px) 100vw, 550px" /></a></figure>



<p class="wp-block-paragraph">Find the device you want to pair. In my case, I am using my Surface Book.</p>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2022/10/image-9.png"><img loading="lazy" width="550" height="633" data-attachment-id="1619" data-orig-size="550,633" src="/wp-content/uploads/2022/10/image-9.png" alt="" class="wp-image-1619" sizes="auto, (max-width: 550px) 100vw, 550px" /></a></figure>



<p class="wp-block-paragraph">Once the connection is successful, back in the <strong>Bluetooth &amp; other devices</strong> menu, click on the <strong>Send or receive files via Bluetooth link</strong>.</p>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2022/10/image-10.png"><img loading="lazy" width="934" height="749" data-attachment-id="1621" data-orig-size="934,749" src="/wp-content/uploads/2022/10/image-10.png" alt="" class="wp-image-1621" sizes="auto, (max-width: 934px) 100vw, 934px" /></a></figure>



<p class="wp-block-paragraph">Test a file transfer to see if it is working correctly by clicking <strong>Send files</strong>.</p>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2022/10/image-11.png"><img loading="lazy" width="672" height="550" data-attachment-id="1623" data-orig-size="672,550" src="/wp-content/uploads/2022/10/image-11.png" alt="" class="wp-image-1623" sizes="auto, (max-width: 672px) 100vw, 672px" /></a></figure>



<p class="wp-block-paragraph">Select the device you would like to send the file to.</p>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2022/10/image-13.png"><img loading="lazy" width="672" height="550" data-attachment-id="1627" data-orig-size="672,550" src="/wp-content/uploads/2022/10/image-13.png" alt="" class="wp-image-1627" sizes="auto, (max-width: 672px) 100vw, 672px" /></a></figure>



<p class="wp-block-paragraph">Choose a file.</p>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2022/10/image-14.png"><img loading="lazy" width="672" height="550" data-attachment-id="1628" data-orig-size="672,550" src="/wp-content/uploads/2022/10/image-14.png" alt="" class="wp-image-1628" sizes="auto, (max-width: 672px) 100vw, 672px" /></a></figure>



<p class="wp-block-paragraph">And the result should be a successful file transfer.</p>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2022/10/image-15.png"><img loading="lazy" width="672" height="550" data-attachment-id="1630" data-orig-size="672,550" src="/wp-content/uploads/2022/10/image-15.png" alt="" class="wp-image-1630" sizes="auto, (max-width: 672px) 100vw, 672px" /></a></figure>



<p class="wp-block-paragraph">Add the device to the targeted group and sync the policy. Repeat the test above and this time it should say that the transfer was not completed and that the file transfer is disabled by policy.</p>



<p class="wp-block-paragraph">Be sure to test this in your environment with the various Bluetooth devices that are used to ensure there are no issues. In the testing that I have done, everything has continued to work, and I am able to pair/use Bluetooth devices. If you do run into any issues, please leave a comment below. Also, open up a support case with the vendor as they might have their own GUID that can be added.</p>



<p class="wp-block-paragraph">Originally posted on&nbsp;<a href="/">https://miketerrill.net/</a></p>
