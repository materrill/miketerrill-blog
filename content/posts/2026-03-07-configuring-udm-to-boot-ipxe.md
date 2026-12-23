---
title: "Configuring UDM to boot iPXE"
date: "2026-03-07T13:48:57-07:00"
lastmod: "2026-04-27T09:01:11-07:00"
url: "/2026/03/07/configuring-udm-to-boot-ipxe/"
slug: "configuring-udm-to-boot-ipxe"
wp_id: 1688
categories: ["OSD"]
tags: ["2PintSoftware", "iPXE", "PXE", "UniFi"]
description: "March 7, 2026 If you are using UniFi networking equipment at home and want to configure the DHCP scope options so that you can PXE boot using 2Pint Software iPXE Anywhere, then follow along to see how easy it is to..."
comments: true
---

<p class="wp-block-paragraph">March 7, 2026</p>



<p class="wp-block-paragraph">If you are using <a href="https://ui.com/">UniFi</a> networking equipment at home and want to configure the DHCP scope options so that you can PXE boot using <a href="https://2pintsoftware.com/">2Pint Software</a> <a href="https://2pintsoftware.com/products/ipxe-anywhere">iPXE Anywhere</a>, then follow along to see how easy it is to set up.</p>



<p class="wp-block-paragraph">NOTE: UniFi does change the UI from time to time so your UI might look a little different.</p>



<p class="wp-block-paragraph">Under <strong>Networks</strong>, click on existing network. Make sure the <strong>Auto-Scale Network</strong> is unchecked, as this will allow the additional configuration options.</p>



<p class="wp-block-paragraph">Enable <strong>Network Boot</strong>. For the <strong>Server IP</strong>, enter the IP address of your iPXE server. For the <strong>Filename</strong>, enter: <strong>boot\x64\snponly_x64.efi</strong></p>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2026/03/image.png"><img loading="lazy" width="375" height="218" data-attachment-id="1692" data-orig-size="375,218" src="/wp-content/uploads/2026/03/image.png" alt="" class="wp-image-1692" sizes="auto, (max-width: 375px) 100vw, 375px" /></a></figure>



<p class="wp-block-paragraph">If you are also using the iPXE Anywhere WebService (which you should), then you will need to add a custom DHCP option for <strong>Option 175</strong> as type <strong>Text</strong> and give it a meaningful name (I called mine option_175). For the value, enter the following, replacing the FQDN for your own server and be sure to include the trailing forward slash: <strong><a href="https://ipxe.2pintdemo.net:8050/" rel="nofollow">https://ipxe.2pintdemo.net:8050/</a></strong></p>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2026/03/image-1.png"><img loading="lazy" width="353" height="282" data-attachment-id="1694" data-orig-size="353,282" src="/wp-content/uploads/2026/03/image-1.png" alt="" class="wp-image-1694" sizes="auto, (max-width: 353px) 100vw, 353px" /></a></figure>



<p class="wp-block-paragraph">Create another custom DHCP option for <strong>Option 60</strong> as type <strong>Text</strong> and give it a meaningful name (I called mine PXEClient). For the value, enter <strong>PXEClient</strong>.</p>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2026/03/image-2.png"><img loading="lazy" width="354" height="289" data-attachment-id="1696" data-orig-size="354,289" src="/wp-content/uploads/2026/03/image-2.png" alt="" class="wp-image-1696" sizes="auto, (max-width: 354px) 100vw, 354px" /></a></figure>



<p class="wp-block-paragraph">Repeat this for other subnets that you want to PXE boot from. For more information on configuring DHCP scope options for iPXE Anywhere, please see the 2Pint Software documentation: <a href="https://documentation.2pintsoftware.com/2pxe-server/configuration/dhcp-configuration/using-dhcp-scope-options/overview-dhcp-scope-options">Overview &#8211; DHCP Scope Options | 2PXE Server | Product Documentation</a></p>



<p class="wp-block-paragraph">Originally posted on <a href="/">https://miketerrill.net</a></p>
