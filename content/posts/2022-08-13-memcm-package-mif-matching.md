---
title: "MEMCM Package MIF Matching"
date: "2022-08-13T15:25:23-07:00"
lastmod: "2022-08-13T15:25:23-07:00"
url: "/2022/08/13/memcm-package-mif-matching/"
slug: "memcm-package-mif-matching"
wp_id: 1554
categories: ["ConfigMgr", "MEMCM", "PowerShell", "Windows 10"]
tags: ["BIOS", "ConfigMgr", "OSD", "PowerShell", "SCCM", "Win10", "Windows 10"]
description: "If you are familiar with the work that Gary Blok and I have done on BIOS and Drivers, you will already know that we like to use extra fields on the Package properties to store meta date that we use for reporting and..."
comments: true
---

<p class="wp-block-paragraph">If you are familiar with the work that <a href="https://twitter.com/gwblok" target="_blank" rel="noreferrer noopener">Gary Blok</a> and I have done on BIOS and Drivers, you will already know that we like to use extra fields on the Package properties to store meta date that we use for reporting and automation. Four of the fields that we like to use are on the Reporting tab of the Package Properties:<br></p>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2022/08/image.png"><img loading="lazy" width="594" height="609" data-attachment-id="1558" data-orig-size="594,609" src="/wp-content/uploads/2022/08/image.png" alt="" class="wp-image-1558" sizes="auto, (max-width: 594px) 100vw, 594px" /></a></figure>



<p class="wp-block-paragraph">These fields have been around forever in the product and are used to provide enhanced status information about the success of the deployment (meaning that they really need to match if this option is enabled). Since we are just &#8216;borrowing&#8217; these fields, we want this option to remain set on &#8220;Use package properties for status MIF matching&#8221;. I was recently working on a script that did package promotion and syncing of these properties and was curious about being able to programmatically configure this setting to ensure it stayed set to the desired state. Looking at both the <a rel="noreferrer noopener" href="https://docs.microsoft.com/en-us/powershell/module/configurationmanager/new-cmpackage?view=sccm-ps" target="_blank">New-CMPackage</a> cmdlet and the <a rel="noreferrer noopener" href="https://docs.microsoft.com/en-us/powershell/module/configurationmanager/set-cmpackage?view=sccm-ps" target="_blank">Set-CMPackage</a> cmdlet, I found no such parameter that allows for this configuration (at least directly).</p>



<p class="wp-block-paragraph">I decided to ping Gary and asked him if he had discovered a way to configure this setting, but his response was &#8220;Not that I know of, I would just make sure it was set properly on the package&#8221;. This meant that it was time to fire up WMIExplorer and see if I could find a hidden setting that controlled this property. With the property set to &#8220;Use package properties for status MIF matching&#8221;, I noticed that the PkgFlags were set to 16777216:<br></p>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2022/08/image-1.png"><img loading="lazy" width="547" height="115" data-attachment-id="1561" data-orig-size="547,115" src="/wp-content/uploads/2022/08/image-1.png" alt="" class="wp-image-1561" sizes="auto, (max-width: 547px) 100vw, 547px" /></a></figure>



<p class="wp-block-paragraph">Changing the setting in the UI to &#8220;Use these fields for status MIF matching&#8221;, the PkgFlags value changed to 553648128:<br></p>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2022/08/image-2.png"><img loading="lazy" width="543" height="81" data-attachment-id="1563" data-orig-size="543,81" src="/wp-content/uploads/2022/08/image-2.png" alt="" class="wp-image-1563" sizes="auto, (max-width: 543px) 100vw, 543px" /></a></figure>



<p class="wp-block-paragraph">Ok, this meant it was time to fire up the handy documentation and figure out what these values actually mean. This is in the SMS_PackageBaseclass Class and there is a nice definition of the properties that are controlled by <a rel="noreferrer noopener" href="https://docs.microsoft.com/en-us/mem/configmgr/develop/reference/core/servers/configure/sms_packagebaseclass-server-wmi-class#pkgflags" target="_blank">PkgFlags</a>. 0x20000000 looks like the one that we want to check for:<br></p>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2022/08/image-3.png"><img loading="lazy" width="870" height="92" data-attachment-id="1565" data-orig-size="870,92" src="/wp-content/uploads/2022/08/image-3.png" alt="" class="wp-image-1565" sizes="auto, (max-width: 870px) 100vw, 870px" /></a></figure>



<p class="wp-block-paragraph">Using a little bit of PowerShell, we can get the PkgFlags value, check to see if it is enabled, and then correct it:</p>



<pre class="wp-block-code"><code>$x = Get-CMPackage -Id PS1000C8 -Fast
 if ($x.pkgflags -eq ($x.pkgflags -bor 0x20000000)) {
    Write-Output "MIF field matching enabled"
    Write-Output "Setting it back to use package properties"
    $x.PkgFlags = $x.pkgflags - 0x20000000
    $x.Put()
    }
 else {
    Write-Output "Use package properties for status MIF matching already set"
    }
</code></pre>



<p class="wp-block-paragraph">Originally posted on <a href="/">https://miketerrill.net/</a></p>



<p class="wp-block-paragraph"></p>
