---
title: "Inventory Secure Boot State and UEFI with ConfigMgr"
date: "2015-10-11T19:13:54-07:00"
lastmod: "2017-07-30T18:18:49-07:00"
url: "/2015/10/11/inventory-secure-boot-state-and-uefi-with-configmgr/"
slug: "inventory-secure-boot-state-and-uefi-with-configmgr"
wp_id: 332
categories: ["ConfigMgr", "OSD", "Windows 10"]
tags: ["1E", "ConfigMgr", "MDT", "Microsoft Deployment Toolkit", "OSD", "SCCM", "SecureBoot", "UEFI", "Win10", "Windows 10", "WinPE"]
description: "UPDATE 7/28/2017: Microsoft released Configuration Manager CB 1706 which now collects both UEFI and Secure Boot inventory by default when clients are running CB 1706 or later. UEFI only inventory was first included..."
comments: true
---

<p><a href="/wp-content/uploads/2015/10/img-secure.png"><img loading="lazy" data-attachment-id="376" data-orig-size="280,280" class="wp-image-376 alignleft" src="/wp-content/uploads/2015/10/img-secure.png" alt="img-secure" width="124" height="124" sizes="auto, (max-width: 124px) 100vw, 124px" /></a></p>
<p><strong>UPDATE 7/28/2017: Microsoft released Configuration Manager CB 1706 which now collects both UEFI and Secure Boot inventory by default when clients are running CB 1706 or later. UEFI only inventory was first included in CB 1702.</strong></p>
<p>Now that Windows 10 has been released, you are probably starting to take a closer look at the new OS and the related security benefits that it has to offer.  Secure Boot is a supported security feature in Windows 10 that secures the boot process by only allowing the loading of drivers and boot loaders that are signed with a trusted signature.  The first versions of Windows to support Secure Boot were Windows 8 and Windows Server 2012.  Secure Boot requires computer systems to be running UEFI 2.3.1 (or later).  Legacy ROMs or compatibility support modules (CSM) must be disabled in order to enable Secure Boot.</p>
<p>In this blog, I will show you how to extend the Configuration Manager hardware inventory so that you can report on the state of Secure Boot in your environment.  This will not only tell you which systems have Secure Boot enabled or disabled, but it will also help you detect systems that are not currently running UEFI (the ones running in BIOS mode).  Identifying these systems will be helpful when determining the deployment method that you will select when moving to Windows 10.  If it is a requirement of your security team that all systems running Windows 10 must also be running Secure Boot, it will give you an idea on how much effort will be involved during the deployment process.</p>
<p>Now, for the systems that are running in BIOS mode, it will not show which ones are UEFI capable.  However, most enterprise class systems purchased in the last three years are UEFI capable.  In a later post, I will show how you can use OEM specific tools that will help you determine which systems are UEFI capable.  If the desire is to &#8216;take the hit&#8217; and change all of the BIOS systems to UEFI as part of the Windows 10 deployment, then this will require the disks to be completely re-partitioned so that it can boot UEFI.  This is a destructive process, meaning that anything on the disk will be lost and any data that needs to be retained needs to be backed up to another location (like a network share, State Migration Point, external storage, or even a peer system &#8211; like Nomad Peer Backup Assistance).  Note that it is not necessary to convert to UEFI in order to upgrade to Windows 10.  Windows 10 supports systems that are currently running in BIOS mode, but you cannot take advantage of the security features in Windows 10 &#8211; like Secure Boot, Device Guard and Credential Guard.</p>
<p>The inventory extension is actually pretty simple and it will not add that much additional data to the hardware inventory scan.  Since I am keying off of a registry key, this extension uses the registry property provider and requires an addition to the configuration.mof file.  This file can be found in the .\inboxes\clifiles.src\hinv directory where Configuration Manager is installed on the Primary Site Server.  Add in the following section (also provided below in a file called UEFI_SECUREBOOT_CONFIGURATION.mof) at the end of file in between the // Added extensions start and // Added extensions end lines:</p>
<pre class="brush: powershell; notranslate">
// ==================================================================
// START SECTION
// Custom UEFI Secure Boot Settings
// ==================================================================

#pragma namespace (&quot;\\\\.\\root\\cimv2&quot;)
#pragma deleteclass(&quot;SecureBootState&quot;, NOFAIL)
&#x5B;DYNPROPS]
Class SecureBootState
{
	&#x5B;key] string KeyName;
	Uint32 UEFISecureBootEnabled;
};

&#x5B;DYNPROPS]
Instance of SecureBootState
{
	KeyName=&quot;Secure Boot Settings&quot;;
	&#x5B;PropertyContext(&quot;Local|HKEY_LOCAL_MACHINE\\SYSTEM\\CurrentControlSet\\Control\\SecureBoot\\State|UEFISecureBootEnabled&quot;),Dynamic,Provider(&quot;RegPropProv&quot;)] UEFISecureBootEnabled;
};

// ==================================================================
// Custom UEFI Secure Boot Settings
// END SECTION
// ==================================================================
</pre>
<p>Next, save the following text to a file called UEFI_SECUREBOOT_SMS_DEF.mof (or download the file below):</p>
<pre class="brush: powershell; notranslate">

// ==================================================================
// START SECTION
// Custom UEFI Secure Boot Settings
// ==================================================================

#pragma namespace (&quot;\\\\.\\root\\cimv2\\SMS&quot;)
#pragma deleteclass(&quot;SecureBootState&quot;, NOFAIL)
&#x5B;SMS_Report(TRUE),
SMS_Group_Name(&quot;Secure Boot State&quot;),
SMS_Class_ID(&quot;UEFI|SecureBootState|1.0&quot;)]
Class SecureBootState: SMS_Class_Template
{
&#x5B;SMS_Report(TRUE),key] string KeyName;
&#x5B;SMS_Report(TRUE)] Uint32 UEFISecureBootEnabled;
};

// ==================================================================
// Custom UEFI Secure Boot Settings
// END SECTION
// ==================================================================

</pre>
<p>I typically make a backup of each file on the Primary Site Server in a folder called Custom MOF Extensions so that they can be backed up as part of a DR plan and so other team members know what custom inventory extensions were done.</p>
<p>Following this, navigate to the Default Client Settings in the Configuration Manager Console and select the Hardware Inventory section.  Once open, click on the Set Classes &#8230; button:</p>
<p><a href="/wp-content/uploads/2015/10/001-inventory.jpg"><img loading="lazy" data-attachment-id="371" data-orig-size="792,610" class="alignnone size-medium wp-image-371" src="/wp-content/uploads/2015/10/001-inventory.jpg" alt="001 Inventory" width="300" height="231" sizes="auto, (max-width: 300px) 100vw, 300px" /></a></p>
<p>On the Hardware Inventory Classes screen, click the Import button and browse to the location where the UEFI_SECUREBOOT_SMS_DEF.mof file was saved earlier and leave the default selected (Import both hardware inventory classes and hardware inventory class settings) when prompted:</p>
<p><a href="/wp-content/uploads/2015/10/002-inventory.jpg"><img loading="lazy" data-attachment-id="372" data-orig-size="700,600" class="alignnone size-medium wp-image-372" src="/wp-content/uploads/2015/10/002-inventory.jpg" alt="002 Inventory" width="300" height="257" sizes="auto, (max-width: 300px) 100vw, 300px" /></a></p>
<p>You should now see the new class listed and it will be enabled.  If you would rather inventory this class on a specific collection of systems (like workstations), then un-select it from in the following screen.</p>
<p><a href="/wp-content/uploads/2015/10/003-inventory.jpg"><img loading="lazy" data-attachment-id="373" data-orig-size="700,600" class="alignnone size-medium wp-image-373" src="/wp-content/uploads/2015/10/003-inventory.jpg" alt="003 Inventory" width="300" height="257" sizes="auto, (max-width: 300px) 100vw, 300px" /></a></p>
<p>Once systems start processing the new inventory extension, you will see a new Hardware Inventory category in Resource Explorer called Secure Boot State.  If a system is running in UEFI mode, it will have a 1 in the column UEFI Secure Boot enabled for systems that have Secure Boot enabled:</p>
<p><a href="/wp-content/uploads/2015/10/004-inventory.jpg"><img loading="lazy" data-attachment-id="374" data-orig-size="718,400" class="alignnone size-medium wp-image-374" src="/wp-content/uploads/2015/10/004-inventory.jpg" alt="004 Inventory" width="300" height="167" sizes="auto, (max-width: 300px) 100vw, 300px" /></a></p>
<p>For systems that do not have Secure Boot enabled but are running in UEFI mode, the value will be 0, and for those systems not running in UEFI (i.e. ones running in BIOS mode), the value will be null.</p>
<p>Files:</p>
<p><a href="https://1drv.ms/u/s!ApeSspcdSGMlhK9RNak-5242QW_EVg" target="_blank" rel="noopener">UEFI_SECUREBOOT_CONFIGURATION.mof</a></p>
<p><a href="https://1drv.ms/u/s!ApeSspcdSGMlhK9QFLuYy62mshMO8Q" target="_blank" rel="noopener">UEFI_SECUREBOOT_SMS_DEF.mof</a></p>
<p>Originally posted on <a href="/">http://miketerrill.net</a></p>
