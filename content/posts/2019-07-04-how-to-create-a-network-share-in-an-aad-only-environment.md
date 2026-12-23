---
title: "How to create a network share in an AAD only environment"
date: "2019-07-04T12:47:12-07:00"
lastmod: "2019-07-04T12:47:12-07:00"
url: "/2019/07/04/how-to-create-a-network-share-in-an-aad-only-environment/"
slug: "how-to-create-a-network-share-in-an-aad-only-environment"
wp_id: 1179
categories: ["Windows 10"]
tags: ["AAD", "AzureAD", "M365", "PowerShell", "Win10", "Windows 10", "Windows PowerShell"]
description: "July 4, 2019 Lately, I have been doing some side projects for a friend’s small business (about 40 PCs across 3 locations). The goal was to get them switched over from an old Windows 2008 R2 domain to a domain-less..."
comments: true
---

<p>July 4, 2019</p>
<p>Lately, I have been doing some side projects for a friend&#8217;s small business (about 40 PCs across 3 locations). The goal was to get them switched over from an old Windows 2008 R2 domain to a domain-less Azure AD environment running on Windows 10 and utilizing Microsoft 365 Business. Every now and then I am faced with a challenge on how to do something that is so easy to do in a domain environment, like create a network share and grant users access. My Internet searches came up empty, so I put on my thinking cap and started testing different options.</p>
<p>Now before someone starts leaving angry comments below saying just use OneDrive for Business, yes &#8211; I am all in favor of this approach. However, there still is the need to have certain file shares, even if to pull files off from a network location so they can be then stored in a user&#8217;s OneDrive. The issue I was dealing with was recovering a large amount of data and it made sense to put it on a network share for end users to pull.</p>
<p>Most of you are probably familiar with the method of creating a share in Explorer. So let&#8217;s give this a shot &#8211; in this example I am trying to create a share called MyShare and configure it so that my AAD credentials have access to it. Under Advanced Sharing, I am going to create a share just using the same name of the folder &#8211; MyShare:</p>
<p><a href="/wp-content/uploads/2019/07/01-share.jpg"><img loading="lazy" data-attachment-id="1181" data-orig-size="363,481" class="alignnone size-full wp-image-1181" src="/wp-content/uploads/2019/07/01-share.jpg" alt="" width="363" height="481" sizes="auto, (max-width: 363px) 100vw, 363px" /></a></p>
<p>Clicking on Permissions, I am then going to try and my AAD credentials and this is where the problems begin. Attempting to add a new user (the default is Everyone), I can see that the object type is already configured for User, Groups, or Built-in security principals &#8211; Great!</p>
<p><a href="/wp-content/uploads/2019/07/02-share.jpg"><img loading="lazy" data-attachment-id="1182" data-orig-size="530,541" class="alignnone size-full wp-image-1182" src="/wp-content/uploads/2019/07/02-share.jpg" alt="" width="530" height="541" sizes="auto, (max-width: 530px) 100vw, 530px" /></a></p>
<p>Clicking on Locations is where we start to see an issue &#8211; the only choice is the local machine:</p>
<p><a href="/wp-content/uploads/2019/07/03-share.jpg"><img loading="lazy" data-attachment-id="1183" data-orig-size="637,577" class="alignnone size-full wp-image-1183" src="/wp-content/uploads/2019/07/03-share.jpg" alt="" width="637" height="577" sizes="auto, (max-width: 637px) 100vw, 637px" /></a></p>
<p>Alright, well maybe the system is smart enough to know that it is AAD joined and we can just enter the AAD credentials. Let&#8217;s start with the email, after all, this is what we use to sign on to the system. Nope, it has no idea about my AAD credentials:</p>
<p><a href="/wp-content/uploads/2019/07/04-share.jpg"><img loading="lazy" data-attachment-id="1184" data-orig-size="473,333" class="alignnone size-full wp-image-1184" src="/wp-content/uploads/2019/07/04-share.jpg" alt="" width="473" height="333" sizes="auto, (max-width: 473px) 100vw, 473px" /></a></p>
<p>Maybe if we put AzureAD in front of the email account. Nope, it does not understand that either:</p>
<p><a href="/wp-content/uploads/2019/07/05-share.jpg"><img loading="lazy" data-attachment-id="1185" data-orig-size="473,333" class="alignnone size-full wp-image-1185" src="/wp-content/uploads/2019/07/05-share.jpg" alt="" width="473" height="333" sizes="auto, (max-width: 473px) 100vw, 473px" /></a></p>
<p>Let&#8217;s see if we can do this with PowerShell instead. Go ahead and create the share with the default permissions (we will adjust those later) and open an elevated PowerShell. Start off by running the following command to verify that the share you just created exists:</p>
<p><a href="/wp-content/uploads/2019/07/06-share.jpg"><img loading="lazy" data-attachment-id="1186" data-orig-size="486,159" class="alignnone size-full wp-image-1186" src="/wp-content/uploads/2019/07/06-share.jpg" alt="" width="486" height="159" sizes="auto, (max-width: 486px) 100vw, 486px" /></a></p>
<p>Now, let&#8217;s try adding my account with the AzureAD prefix first using the following command:<br />
<strong>Grant-SmbShareAccess -Name MyShare -AccountName &#8220;AzureAD\mike.terrill@domain.com&#8221; -AccessRight Full</strong></p>
<p><a href="/wp-content/uploads/2019/07/07-share.jpg"><img loading="lazy" data-attachment-id="1187" data-orig-size="906,199" class="alignnone size-full wp-image-1187" src="/wp-content/uploads/2019/07/07-share.jpg" alt="" width="700" height="154" sizes="auto, (max-width: 700px) 100vw, 700px" /></a></p>
<p>&nbsp;</p>
<p>We see that it was able to add it successfully. Now let&#8217;s look at the share permissions back in Explorer:</p>
<p><a href="/wp-content/uploads/2019/07/08-share.jpg"><img loading="lazy" data-attachment-id="1188" data-orig-size="363,450" class="alignnone size-full wp-image-1188" src="/wp-content/uploads/2019/07/08-share.jpg" alt="" width="363" height="450" sizes="auto, (max-width: 363px) 100vw, 363px" /></a></p>
<p>And just like the PowerShell command result showed, it added my Azure AD account to the share permissions with full control (feel free to remove Everyone from either PowerShell or the UI).</p>
<p>Now I can access the share from another AAD joined machine that I am signed on to with my AAD credentials.</p>
<p>Originally posted on <a href="/">https://miketerrill.net/</a></p>
