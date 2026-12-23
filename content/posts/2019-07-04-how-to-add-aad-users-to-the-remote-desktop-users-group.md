---
title: "How to add AAD users to the Remote Desktop Users Group"
date: "2019-07-04T13:27:14-07:00"
lastmod: "2019-07-04T13:27:14-07:00"
url: "/2019/07/04/how-to-add-aad-users-to-the-remote-desktop-users-group/"
slug: "how-to-add-aad-users-to-the-remote-desktop-users-group"
wp_id: 1190
categories: ["Windows 10"]
tags: ["AAD", "AzureAD", "M365", "PowerShell", "Win10", "Windows 10", "Windows PowerShell"]
description: "July 4, 2019 In my last post, How to create a network share in an AAD only environment, I mentioned how I have been doing some side projects for a friend’s small business and using Microsoft 365 Business to manage..."
comments: true
---

<p>July 4, 2019</p>
<p>In my last post, <a href="/2019/07/04/how-to-create-a-network-share-in-an-aad-only-environment/" target="_blank" rel="noopener">How to create a network share in an AAD only environment</a>, I mentioned how I have been doing some side projects for a friend&#8217;s small business and using Microsoft 365 Business to manage the Windows 10 environment. There was a need for some of the (non admin) remote users to be able to remote into a Windows 10 system at the main office so they could run a client-server application that does not run well across the WAN. In a domain environment, this is simple &#8211; open up Computer Management, find the Remote Desktop Users Group and add the necessary domain users to the group. Not so fast in an AAD only environment as we run into the same issue we did in the previous post.</p>
<p>Well, lucky for you, PowerShell is your friend (BTW &#8211; PowerShell is always your friend). Open up an elevated PowerShell and run the following command:<br />
<strong>Add-LocalGroupMember -Group &#8220;Remote Desktop Users&#8221; -Member &#8220;AzureAD\mike.terrill@domain.com&#8221;</strong></p>
<p><a href="/wp-content/uploads/2019/07/01-rdp-user.jpg"><img loading="lazy" data-attachment-id="1191" data-orig-size="844,68" class="alignnone size-full wp-image-1191" src="/wp-content/uploads/2019/07/01-rdp-user.jpg" alt="" width="700" height="56" sizes="auto, (max-width: 700px) 100vw, 700px" /></a></p>
<p>Now using the following PowerShell command, check the group membership:<br />
<strong>Get-LocalGroupMember -Group &#8220;Remote Desktop Users&#8221;</strong></p>
<p><a href="/wp-content/uploads/2019/07/02-rdp-user.jpg"><img loading="lazy" data-attachment-id="1192" data-orig-size="545,116" class="alignnone size-full wp-image-1192" src="/wp-content/uploads/2019/07/02-rdp-user.jpg" alt="" width="545" height="116" sizes="auto, (max-width: 545px) 100vw, 545px" /></a></p>
<p>Here we see that my AAD account was added successfully. Going into Computer Management, we see that it shows up in the UI as well:</p>
<p><a href="/wp-content/uploads/2019/07/03-rdp-user.jpg"><img loading="lazy" data-attachment-id="1193" data-orig-size="400,455" class="alignnone size-full wp-image-1193" src="/wp-content/uploads/2019/07/03-rdp-user.jpg" alt="" width="400" height="455" sizes="auto, (max-width: 400px) 100vw, 400px" /></a></p>
<p>Note that the same can be done by running the follow command from an elevated Command Prompt:<br />
<strong>Net localgroup &#8220;Remote Desktop Users&#8221; /add &#8220;AzureAD\mike.terrill@domain.com&#8221;</strong></p>
<p>Now (non admin) AAD users will be able to connect to other systems using RDP.</p>
<p>Originally posted on <a href="/">https://miketerrill.net/</a></p>
