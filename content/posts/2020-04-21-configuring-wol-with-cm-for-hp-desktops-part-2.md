---
title: "Configuring WoL with CM for HP Desktops – Part 2"
date: "2020-04-21T18:54:18-07:00"
lastmod: "2020-04-28T19:01:49-07:00"
url: "/2020/04/21/configuring-wol-with-cm-for-hp-desktops-part-2/"
slug: "configuring-wol-with-cm-for-hp-desktops-part-2"
wp_id: 1277
categories: ["ConfigMgr", "PowerShell", "Windows 10"]
tags: ["BIOS", "CB", "ConfigMgr", "Dell", "Hewlett-Packard", "HP", "MEMCM", "PowerShell", "ProDesk", "SCCM", "UEFI", "Wake-On-LAN", "Win10", "Windows 10", "WoL"]
description: "4/12/2020 [Download exported Configuration Baseline and Configuration Items here. This includes the CIs from Part 2 and Part 3.] In Configuring WoL with Configuration Manager – Part 1, I covered the settings that are..."
comments: true
---

<p>4/12/2020</p>
<p>[Download exported Configuration Baseline and Configuration Items <a href="https://1drv.ms/u/s!ApeSspcdSGMlh7c0MqYBKiLte8Ow8g?e=XlzcwG" target="_blank" rel="noopener">here</a>. This includes the CIs from Part 2 and Part 3.]</p>
<p>In <a href="/2020/04/21/configuring-wol-with-configuration-manager-part-1/" target="_blank" rel="noopener">Configuring WoL with Configuration Manager &#8211; Part 1</a>, I covered the settings that are required to enable Wake-On-LAN that are not hardware manufacturer specific. In Part 2, I am going to go over the BIOS (UEFI) specific settings for current model HP desktops. There are multiple ways to configure BIOS settings on HP desktops and laptops. HP provides the <a href="http://ftp.hp.com/pub/caps-softpaq/cmit/HP_BCU.html" target="_blank" rel="noopener">BIOS Configuration Utility</a>, which is a command line utility that can be used to get and set BIOS settings and can even be used to set multiple settings using an answer file. HP also provides the <a href="https://ftp.hp.com/pub/caps-softpaq/cmit/hp-cmsl.html" target="_blank" rel="noopener">HP Client Management Script Library (CMSL)</a>, which is a collection of PowerShell functions that not only allow managing BIOS settings, but can also be used to download driver and firmware updates. Another method for managing HP systems is by using the <a href="http://ftp.hp.com/pub/caps-softpaq/cmit/HPMIK.html" target="_blank" rel="noopener">HP Manageability Integration Kit (HP MIK)</a>. The HP MIK is a client management console extension for Microsoft Endpoint Manager Configuration Manager (MEMCM &#8211; previously called System Center Configuration Manager). However, my favorite way to get and set BIOS settings is just doing it directly with WMI (via PowerShell), as this does not require any additional dependencies and can be done in Windows 10 or WinPE.</p>
<p>For configuring the HP desktop WoL settings, I will be using Configuration Manager Configuration Items (CIs) that are deployed via a Configuration Baseline. CIs can not only be used to report on settings, they can also be used to enforce settings and manage drift. Unlike GPOs, reporting is natively built in to Configuration Manager, which makes compliance reporting really easy.</p>
<p>The current HP desktop models have two BIOS settings that need to be configured in order to perform successful WoL &#8211; &#8220;<strong>Wake On LAN</strong>&#8221; and &#8220;<strong>S5 Maximum Power Savings</strong>&#8220;. If power utilization is not a concern and you want to add a little more redundancy to systems that should always stay up, there are a few other settings that are of interest. The first one is what the system should do in the event of a power loss and is called &#8220;<strong>After Power Loss</strong>&#8220;. The other settings have to do with the capability of enabling a power on event and can power on a system at a pre-determined hour, minute and day. These settings are: &#8220;<strong>BIOS Power-On Hour</strong>&#8220;, &#8220;<strong>BIOS Power-On Minute</strong>&#8220;, &#8220;<strong>Sunday</strong>&#8220;, &#8220;<strong>Monday</strong>&#8220;, &#8220;<strong>Tuesday</strong>&#8220;, &#8220;<strong>Wednesday</strong>&#8220;, &#8220;<strong>Thursday</strong>&#8220;, &#8220;<strong>Friday</strong>&#8220;, and &#8220;<strong>Saturday</strong>&#8220;.</p>
<p>The following chart summarizes the settings, the values that I am going configure, and the possible values. These settings will enable WoL (to boot to the hard drive), disable S5 Maximum Power Savings (which if enabled will prevent WoL from being successful), always turn the system back on after a power loss, and enable the system to power up every day at 4:44 AM:</p>
<table>
<tbody>
<tr>
<td><strong>Setting</strong></td>
<td><strong>Value</strong></td>
<td><strong>Possible Values</strong></td>
</tr>
<tr>
<td>Wake On LAN</td>
<td>Boot to Hard Drive</td>
<td>Disabled, Boot to Network, Boot to Hard Drive, Boot to Normal Boot Order</td>
</tr>
<tr>
<td>S5 Maximum Power Savings</td>
<td>Disable</td>
<td>Disable, Enable</td>
</tr>
<tr>
<td>After Power Loss</td>
<td>Power On</td>
<td>Power Off, Power On, Previous State</td>
</tr>
<tr>
<td>BIOS Power-On Hour</td>
<td>4</td>
<td>0-23</td>
</tr>
<tr>
<td>BIOS Power-On Minute</td>
<td>44</td>
<td>0-59</td>
</tr>
<tr>
<td>Sunday</td>
<td>Enable</td>
<td>Disable, Enable</td>
</tr>
<tr>
<td>Monday</td>
<td>Enable</td>
<td>Disable, Enable</td>
</tr>
<tr>
<td>Tuesday</td>
<td>Enable</td>
<td>Disable, Enable</td>
</tr>
<tr>
<td>Wednesday</td>
<td>Enable</td>
<td>Disable, Enable</td>
</tr>
<tr>
<td>Thursday</td>
<td>Enable</td>
<td>Disable, Enable</td>
</tr>
<tr>
<td>Friday</td>
<td>Enable</td>
<td>Disable, Enable</td>
</tr>
<tr>
<td>Saturday</td>
<td>Enable</td>
<td>Disable, Enable</td>
</tr>
</tbody>
</table>
<p>As mentioned above, I like configuring BIOS settings using CIs. When creating a CI that may or may not be applicable to other systems, it is a good idea to create an Application type CI (instead of an Operating System type CI). This way detection logic can be applied to see if the CI should or should not be evaluated on a system. For BIOS settings, I like to limit my CIs to the hardware models that I have certified and tested that it actually works. For HP models, I use the Win32_Baseboard Product identifier. The custom script for the HP desktop detection logic is the following:</p>
<pre class="brush: powershell; notranslate">
&lt;# .SYNOPSIS Detects supported HP Models .DESCRIPTION For Detection Logic for a Configuration Item .NOTES 2019-01-26 Mike Terrill #&gt;
$ErrorActionPreference = 'SilentlyContinue'
$SupportedModels = @(&quot;8062&quot;,&quot;82A2&quot;,&quot;83F2&quot;,&quot;805D&quot;,&quot;8053&quot;,&quot;829E&quot;,&quot;83EF&quot;)
#-------------------------------------
$Baseboard = gwmi -Class Win32_Baseboard
If ($SupportedModels -Contains $Baseboard.Product) {
    Write-Output $Baseboard.Product
    }
</pre>
<p>This corresponds to the following HP desktop models: HP ProDesk 400 G3(8062)/G4(82A2)/G5(83F2),600 G2(805D/8053), 600 G3(829E), 600 G4(83EF). <strong>NOTE:</strong> Add your own models here in each of the CI Detection Methods.</p>
<p><a href="/wp-content/uploads/2020/04/02-ci-detection-method.jpg"><img loading="lazy" data-attachment-id="1294" data-orig-size="614,609" class="alignnone size-full wp-image-1294" src="/wp-content/uploads/2020/04/02-ci-detection-method.jpg" alt="" width="614" height="609" sizes="auto, (max-width: 614px) 100vw, 614px" /></a></p>
<p>For the CI Name and CI Setting Name, I like to use the following naming structure for easy identification and purpose:</p>
<p>{Manufacturer} BIOS &#8211; {Laptop/Desktop/All} &#8211; {BIOS Setting Name}</p>
<p>So for the HP Desktop WoL setting would look like the following:</p>
<p><strong>HP BIOS &#8211; Desktop &#8211; Wake On LAN</strong></p>
<p>For the CI Description, I like to include the desired setting value and the models that are supported. For the HP Desktop WoL setting I have the following:</p>
<p>Boot to Hard Drive:HP ProDesk 400 G3(8062)/G4(82A2)/G5(83F2),600 G2(805D/8053), 600 G3(829E), 600 G4(83EF)</p>
<p>I also like to use categories for easy searching/filtering and use &#8220;BIOS Settings&#8221; and &#8220;WoL&#8221; for this CI. The CI General tab looks like the following:</p>
<p><a href="/wp-content/uploads/2020/04/01-ci-general-tab.jpg"><img loading="lazy" data-attachment-id="1293" data-orig-size="614,609" class="alignnone size-full wp-image-1293" src="/wp-content/uploads/2020/04/01-ci-general-tab.jpg" alt="" width="614" height="609" sizes="auto, (max-width: 614px) 100vw, 614px" /></a></p>
<p>CI Setting Name is the same:</p>
<p><a href="/wp-content/uploads/2020/04/03-ci-settings-tab.jpg"><img loading="lazy" data-attachment-id="1296" data-orig-size="614,609" class="alignnone size-full wp-image-1296" src="/wp-content/uploads/2020/04/03-ci-settings-tab.jpg" alt="" width="614" height="609" sizes="auto, (max-width: 614px) 100vw, 614px" /></a></p>
<p><a href="/wp-content/uploads/2020/04/04-ci-setting.jpg"><img loading="lazy" data-attachment-id="1298" data-orig-size="654,621" class="alignnone size-full wp-image-1298" src="/wp-content/uploads/2020/04/04-ci-setting.jpg" alt="" width="654" height="621" sizes="auto, (max-width: 654px) 100vw, 654px" /></a></p>
<p>I also like to keep the Discovery Script modular so that it is easy to re-use for multiple BIOS settings. By keeping the Setting name at the top of the script, that is the only thing that needs to be changed for creating Discovery Scripts for other BIOS settings. For HP Desktop WoL the discovery script would be the following:</p>
<pre class="brush: powershell; notranslate">
#Discovery Script:
$SettingName = 'Wake On LAN'
#-------------------------------------
$BIOSSetting = gwmi -class hp_biossetting -Namespace &quot;root\hp\instrumentedbios&quot; -Filter &quot;Name='$SettingName'&quot;
Write-Output $BIOSSetting.CurrentValue
</pre>
<p><a href="/wp-content/uploads/2020/04/05-ci-discovery-script.jpg"><img loading="lazy" data-attachment-id="1299" data-orig-size="596,607" class="alignnone size-full wp-image-1299" src="/wp-content/uploads/2020/04/05-ci-discovery-script.jpg" alt="" width="596" height="607" sizes="auto, (max-width: 596px) 100vw, 596px" /></a></p>
<p>The Compliance Rule will be a string value that should be compared to the desired setting. In this case, I want this setting to be equal to &#8220;Boot to Hard Drive&#8221; and I want to run the remediation script when the setting is non-compliant. <strong>NOTE:</strong> In order for the &#8220;Run the specified remediation script when this setting is noncompliant&#8221; to be visible, there needs to be a remediation script defined which is below.</p>
<p><a href="/wp-content/uploads/2020/04/06-ci-compliance-rule.jpg"><img loading="lazy" data-attachment-id="1301" data-orig-size="606,632" class="alignnone size-full wp-image-1301" src="/wp-content/uploads/2020/04/06-ci-compliance-rule.jpg" alt="" width="606" height="632" sizes="auto, (max-width: 606px) 100vw, 606px" /></a></p>
<p>Like the modular Discovery Script, I also like to keep the Remediation Script modular so that it is easy to re-use for multiple BIOS settings. By keeping the Setting name, setting value and BIOS password at the top of the script, that is the only thing that needs to be changed for creating Remediation Scripts for other BIOS settings. For HP Desktop WoL the remediation script would be the following:</p>
<pre class="brush: powershell; notranslate">
#Remediation Script:
$SettingName = 'Wake On LAN'
$Value = 'Boot to Hard Drive' #Disabled,Boot to Network,Boot to Hard Drive,Boot to Normal Boot Order
$BIOSPW = 'Password1'
#-------------------------------------
$BIOS= gwmi -class hp_biossettinginterface -Namespace &quot;root\hp\instrumentedbios&quot;
$BIOSSetting = gwmi -class hp_biossetting -Namespace &quot;root\hp\instrumentedbios&quot;
If (($BIOSSetting | ?{ $_.Name -eq 'Setup Password' }).IsSet -eq 0)
{
    $Result = $BIOS.SetBIOSSetting($SettingName,$Value)
}
elseif (($BIOSSetting | ?{ $_.Name -eq 'Setup Password' }).IsSet -eq 1)
{
    $PW = &quot;&lt;utf-16/&gt;$BIOSPW&quot;
    $Result = $BIOS.SetBIOSSetting($SettingName,$Value,$PW)
}
 
Exit $Result.Return
</pre>
<p><a href="/wp-content/uploads/2020/04/07-ci-remediation-script.jpg"><img loading="lazy" data-attachment-id="1306" data-orig-size="596,607" class="alignnone size-full wp-image-1306" src="/wp-content/uploads/2020/04/07-ci-remediation-script.jpg" alt="" width="596" height="607" sizes="auto, (max-width: 596px) 100vw, 596px" /></a></p>
<p>In order to change a BIOS setting, a BIOS password is required if one is set. Above is one method for a single static BIOS password. If you have multiple static BIOS passwords or dynamic BIOS Passwords, then more would need to be done in order to determine the correct BIOS password to use. This approach is more secure than using the BIOS Configuration Utility and the password bin file (because getting the password bin file is like having the password. Plus the password bin file is easy to crack if you really did need to get the password). If CM is secured properly (which it should be, otherwise you have more important things to worry about), then only the CM admin (or admins) that are scoped to manage CIs will be able to read these directly in the console. Getting the password from the Management Point is probably not impossible, but it would require a bit of work and some luck. As for the client, I have yet been able to find it. However, if there is a way to easily grab this information, please reach out to me and let me know via the comments below or a DM on Twitter.</p>
<p>The other settings, S5 Maximum Power Savings and After Power Loss, follow the same approach. For the daily Power-On, I combine each setting in the same CI and it will look like the following:</p>
<p><a href="/wp-content/uploads/2020/04/08-ci-scheduled-power-on.jpg"><img loading="lazy" data-attachment-id="1307" data-orig-size="614,609" class="alignnone size-full wp-image-1307" src="/wp-content/uploads/2020/04/08-ci-scheduled-power-on.jpg" alt="" width="614" height="609" sizes="auto, (max-width: 614px) 100vw, 614px" /></a></p>
<p>Lastly, we need to create a Configuration Baseline. I like to use a similar naming structure for easy identification and purpose:</p>
<p>BIOS Settings &#8211; {Purpose} &#8211; {Intended Platform} {Prod/Pre-Prod}</p>
<p>So for these WoL settings I use the following:</p>
<p><strong>BIOS Settings &#8211; WoL &#8211; Desktop Pre-Prod</strong></p>
<p>I like to duplicate Baselines (and even some CIs) into a production and pre-production. That way it is easy to test and make changes once it is already rolled out to production.</p>
<p>For the Baseline Description, I like to include a brief description for the Baseline. For this Baseline, I use the following:</p>
<p><strong>Enabled WoL Settings and daily Power On settings on select desktops</strong></p>
<p>Just like the CI, I also like to use categories for easy searching/filtering and use &#8220;BIOS Settings&#8221; and &#8220;WoL&#8221; for this Baseline. The Baseline General tab looks like the following:</p>
<p>&nbsp;</p>
<p><a href="/wp-content/uploads/2020/04/09-cb-general-tab-2.jpg"><img loading="lazy" data-attachment-id="1362" data-orig-size="616,538" class="alignnone size-full wp-image-1362" src="/wp-content/uploads/2020/04/09-cb-general-tab-2.jpg" alt="" width="616" height="538" sizes="auto, (max-width: 616px) 100vw, 616px" /></a></p>
<p>Since all Settings might not apply to all targeted systems, it is very important to change the &#8220;Purpose&#8221; from &#8220;Required&#8221; (default) to &#8220;Optional&#8221;. Otherwise, systems that are not applicable will show up as non-compliant.</p>
<p>&nbsp;</p>
<p><a href="/wp-content/uploads/2020/04/10-cb-evaluation-conditions-tab-1.jpg"><img loading="lazy" data-attachment-id="1363" data-orig-size="616,538" class="alignnone size-full wp-image-1363" src="/wp-content/uploads/2020/04/10-cb-evaluation-conditions-tab-1.jpg" alt="" width="616" height="538" sizes="auto, (max-width: 616px) 100vw, 616px" /></a></p>
<p>This Configuration Baseline can now be deployed to a target collection. Be sure to enable &#8220;Remediate noncompliant rules when supported&#8221; (and &#8220;Allow remediation outside of maintenance window&#8221; if desired).</p>
<p><a href="/wp-content/uploads/2020/04/11-cb-baseline-deployment.jpg"><img loading="lazy" data-attachment-id="1313" data-orig-size="644,655" class="alignnone size-full wp-image-1313" src="/wp-content/uploads/2020/04/11-cb-baseline-deployment.jpg" alt="" width="644" height="655" sizes="auto, (max-width: 644px) 100vw, 644px" /></a></p>
<p>If you have made it all the way to the bottom of this post, thanks for reading and congratulations! Hopefully this helps you to configure your systems for Wake-On-LAN so that they can be woken up and/or kept powered on during this time when there is a push to get more people to work from home. It will also help with other deployments, upgrades and patching as well. Now scroll back up to the top and download the provided Configuration Baseline and Configuration Items, modify them for your HP models and test it out in your environment. In <a href="/2020/04/28/configuring-wol-with-cm-for-dell-desktops-part-3/" target="_blank" rel="noopener">Part 3</a>, I cover the BIOS/UEFI specific settings for current model Dell desktops.</p>
<p>Originally posted on <a href="/">https://miketerrill.net/</a></p>
