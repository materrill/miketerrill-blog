---
title: "Server 2022/2025, BITS, BranchCache, and large files 80072efe"
date: "2025-10-31T16:44:28-07:00"
lastmod: "2025-10-31T16:44:28-07:00"
url: "/2025/10/31/server-2022-2025-bits-branchcache-and-large-files-80072efe/"
slug: "server-2022-2025-bits-branchcache-and-large-files-80072efe"
wp_id: 1669
categories: ["ConfigMgr", "MEMCM", "OSD", "PowerShell", "Uncategorized"]
tags: ["ai", "BranchCache", "ConfigMgr", "mcp", "microsoft", "OSD", "PowerShell", "SCCM", "Security", "technology"]
description: "October 31, 2025 If you are doing operating system deployments or upgrades using Configuration Manager along with BranchCache, with your Distribution Points running on Windows Server 2022 or Windows Server 2025, then..."
comments: true
---

<p class="wp-block-paragraph">October 31, 2025</p>



<p class="wp-block-paragraph">If you are doing operating system deployments or upgrades using Configuration Manager along with BranchCache, with your Distribution Points running on Windows Server 2022 or Windows Server 2025, then you might be experiencing download issues. First off, this is not a ConfigMgr issue, but a Server 2022/2025, BITS/BranchCache issue that happens when downloading large files. In other words, if you have other tools and processes that invoke BITS while BranchCache is enabled, the same thing will happen when attempting to download large files. The good thing is that Microsoft is now aware of this issue. The other good news is there is a work around until the root of the issue can be fixed in monthly cumulative update.</p>



<p class="wp-block-paragraph">In order to test this issue and try to reproduce it in order to determine the cause, I build two new Distribution Points &#8211; one running Server 2022 (called S22) and the other running Server 2025 (called S25). My lab already had a Distribution Point running on Server 2019.<br></p>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2025/08/image.png"><img loading="lazy" width="629" height="155" data-attachment-id="1674" data-orig-size="629,155" src="/wp-content/uploads/2025/08/image.png" alt="" class="wp-image-1674" sizes="auto, (max-width: 629px) 100vw, 629px" /></a></figure>



<p class="wp-block-paragraph">The easiest way to control which DP is being used is by leveraging the <a href="https://learn.microsoft.com/en-us/intune/configmgr/core/servers/deploy/configure/install-and-configure-distribution-points#bkmk_maint" target="_blank" rel="noreferrer noopener">Distribution Point Maintenance Mode</a>. In the above screen shot, both S22 and S25 are in maintenance mode. By only having one active at a time, it is easy to control which one will be used for downloading content.</p>



<p class="wp-block-paragraph">To reproduce the issue, create a pre-cache distribution using the install.wim as the content. In kicking off the pre-cache job, the following error will be logged:<br>WinHttpReceiveResponse failed.<br>SendWinHttpRequest failed. 80072efe.</p>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2025/08/image-1.png"><img loading="lazy" width="1024" height="414" data-attachment-id="1676" data-orig-size="1075,435" src="/wp-content/uploads/2025/08/image-1.png" alt="" class="wp-image-1676" sizes="auto, (max-width: 1024px) 100vw, 1024px" /></a></figure>



<p class="wp-block-paragraph">We can also reproduce this outside of ConfigMgr by simply copying the install.wim file to wwwroot and then running Start-BitsTransfer. Whereas downloading a smaller boot.wim file (668 MB), works without any issues.</p>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2025/08/image-2.png"><img loading="lazy" width="1024" height="98" data-attachment-id="1678" data-orig-size="1283,123" src="/wp-content/uploads/2025/08/image-2.png" alt="" class="wp-image-1678" sizes="auto, (max-width: 1024px) 100vw, 1024px" /></a></figure>



<p class="wp-block-paragraph">This error message seems to indicate that the server hosting the files does not support the HTTP range header. However, running curl -i, we can see that it does support byte range requests:</p>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2025/08/image-3.png"><img loading="lazy" width="594" height="152" data-attachment-id="1680" data-orig-size="594,152" src="/wp-content/uploads/2025/08/image-3.png" alt="" class="wp-image-1680" sizes="auto, (max-width: 594px) 100vw, 594px" /></a></figure>



<p class="wp-block-paragraph">Until Microsoft creates a fix for this issue, there are two work arounds for the time being &#8211; both involve disabling HTTP/2. The first one is on the client side and can be done by setting the following registry key followed by a reboot:<br>[HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Internet Settings\WinHttp]<br>&#8220;EnableDefaultHTTP2&#8243;=dword:00000000</p>



<p class="wp-block-paragraph">The other option is to disable HTTP/2 on only the impacted servers (like any BranchCache enabled Distribution Points or any web server that is serving up large files). This can be done by enabling the &#8220;Disable HTTP/2&#8221; on the site bindings in IIS:</p>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2025/08/image-4.png"><img loading="lazy" width="527" height="419" data-attachment-id="1682" data-orig-size="527,419" src="/wp-content/uploads/2025/08/image-4.png" alt="" class="wp-image-1682" sizes="auto, (max-width: 527px) 100vw, 527px" /></a></figure>



<p class="wp-block-paragraph">It can also be set using PowerShell by running the following script that can be downloaded from my GitHub: <a href="https://github.com/materrill/miketerrill.net/blob/master/BranchCache/IIS-DisableHTTP2">https://github.com/materrill/miketerrill.net/blob/master/BranchCache/IIS-DisableHTTP2</a></p>



<p class="wp-block-paragraph">Originally posted on <a href="/">https://miketerrill.net</a> </p>
