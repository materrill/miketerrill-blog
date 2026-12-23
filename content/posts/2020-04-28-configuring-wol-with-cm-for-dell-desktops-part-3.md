---
title: "Configuring WoL with CM for Dell Desktops – Part 3"
date: "2020-04-28T18:58:40-07:00"
lastmod: "2020-04-28T18:58:40-07:00"
url: "/2020/04/28/configuring-wol-with-cm-for-dell-desktops-part-3/"
slug: "configuring-wol-with-cm-for-dell-desktops-part-3"
wp_id: 1322
categories: ["ConfigMgr", "PowerShell", "Windows 10"]
tags: ["BIOS", "CB", "CCTK", "ConfigMgr", "Dell", "Hewlett-Packard", "HP", "PowerShell", "SCCM", "UEFI", "Wake-On-LAN", "Win10", "Windows 10", "Windows PowerShell", "WoL"]
description: "4/26/2020 [Download exported Configuration Baseline and Configuration Items here. This includes the CIs from Part 2 and Part 3.] In Configuring WoL with Configuration Manager – Part 1, I covered the settings that are..."
comments: true
---

<p>4/26/2020</p>
<p>[Download exported Configuration Baseline and Configuration Items <a href="https://1drv.ms/u/s!ApeSspcdSGMlh7c0MqYBKiLte8Ow8g?e=XlzcwG" target="_blank" rel="noopener">here</a>. This includes the CIs from Part 2 and Part 3.]</p>
<p>In <a href="/2020/04/21/configuring-wol-with-configuration-manager-part-1/" target="_blank" rel="noopener">Configuring WoL with Configuration Manager – Part 1</a>, I covered the settings that are required to enable Wake-On-LAN that are not hardware manufacturer specific. In <a href="/2020/04/21/configuring-wol-with-cm-for-hp-desktops-part-2/" target="_blank" rel="noopener">Part 2</a> I cover the BIOS (UEFI) specific settings for current HP desktops and in Part 3, I am going to go over the BIOS (UEFI) specific settings for current model Dell desktops. There are multiple ways to configure BIOS settings on Dell desktops and laptops. Dell provides <a href="https://www.dell.com/support/article/en-us/sln311302/dell-command-configure?lang=en" target="_blank" rel="noopener">Dell Command | Configure</a>, which is a command line utility that can be used to get and set BIOS settings and can even be used to set multiple settings using an answer file. Dell also provides the <a href="https://www.dell.com/support/article/en-us/sln311262/dell-command-powershell-provider?lang=en" target="_blank" rel="noopener">Dell Command | PowerShell Provider</a>, which is a module that makes BIOS configuration manageable through PowerShell. Another method for managing Dell systems is by using the <a href="https://www.dell.com/support/article/en-us/sln311125/dell-command-integration-suite-for-system-center?lang=en" target="_blank" rel="noopener">Dell Command | Integration Suite for System Center</a>. The Dell Command | Integration Suite for System Center is a console extension for Microsoft Endpoint Manager Configuration Manager (MEMCM – previously called System Center Configuration Manager) that integrates the other Dell Command Suite components. Dell is also starting to provide direct WMI access (without any required dependencies), but it is only supported on Gen 10 systems and Gen 9 systems running a current BIOS (any generation below is out of luck). Lastly, Dell also provides <a href="https://www.dell.com/support/article/en-us/sln311855/dell-command-monitor?lang=en" target="_blank" rel="noopener">Dell Command | Monitor</a>. Dell Command | Monitor not only enables administrators to inventory and monitor Dell systems (see my blogs How to Inventory Dell BIOS and UEFI Settings with ConfigMgr <a href="/2016/05/08/how-to-inventory-dell-bios-and-uefi-settings-with-configmgr-part-1/" target="_blank" rel="noopener">Part 1</a> and <a href="/2016/05/09/how-to-inventory-dell-bios-and-uefi-settings-with-configmgr-part-2/" target="_blank" rel="noopener">Part 2</a>), it enables BIOS settings to be modified using WMI. The downside is that it needs to be running in the full OS and cannot be used in WinPE. However, since I like collecting Dell specific inventory with MEMCM and I will be enforcing/monitoring WoL BIOS settings in the full OS, I will be using the WMI methods that Dell Command | Monitor enables in this blog.</p>
<p>For configuring the Dell desktop WoL settings, I will be using Configuration Manager Configuration Items (CIs) that are deployed via a Configuration Baseline. CIs can not only be used to report on settings, they can also be used to enforce settings and manage drift. Unlike GPOs, reporting is natively built in to Configuration Manager, which makes compliance reporting really easy.</p>
<p>The current Dell desktop models have two BIOS settings that need to be configured in order to perform successful WoL – &#8220;<strong>Wake-On-LAN</strong>&#8221; and &#8220;<strong>Deep Sleep Control</strong>&#8220;. If power utilization is not a concern and you want to add a little more redundancy to systems that should always stay up, there are a few other settings that are of interest. The first one is what the system should do in the event of a power loss and is called &#8220;<strong>AC Power Recovery Mode</strong>&#8220;. The other settings have to do with the capability of enabling a power on event and can power on a system at a pre-determined hour, minute and day. These settings are: &#8220;<strong>Auto On</strong>&#8220;, &#8220;<strong>Auto On Hour</strong>&#8220;, and &#8220;<strong>Auto On Minute</strong>&#8220;.</p>
<p>The following chart summarizes the settings, the values that I am going configure, and the possible values. These settings will enable WoL, disable Deep Sleep Control (which if enabled will prevent WoL from being successful), always turn the system back on after a power loss, and enable the system to power up every day at 4:44 AM:</p>
<table>
<tbody>
<tr>
<td><strong>Setting</strong></td>
<td><strong>Value</strong></td>
<td><strong>Possible Values</strong></td>
</tr>
<tr>
<td>Wake-On-LAN</td>
<td>4</td>
<td>1-Disable, 4-LAN, 5-LAN or WLAN, 6-WLAN only</td>
</tr>
<tr>
<td>Deep Sleep Control</td>
<td>2</td>
<td>1-S4andS5, 2-Disable, 3-S5Only</td>
</tr>
<tr>
<td>AC Power Recovery Mode</td>
<td>3</td>
<td>1-Off, 2-Last, 3-On</td>
</tr>
<tr>
<td>Auto On</td>
<td>2</td>
<td>1-Disable, 2-Everyday, 3-Weekdays, 4-Select days</td>
</tr>
<tr>
<td>Auto On Hour</td>
<td>4</td>
<td>0-23</td>
</tr>
<tr>
<td>Auto On Minute</td>
<td>44</td>
<td>0-59</td>
</tr>
</tbody>
</table>
<p>As mentioned above, I like configuring BIOS settings using CIs. When creating a CI that may or may not be applicable to other systems, it is a good idea to create an Application type CI (instead of an Operating System type CI). This way detection logic can be applied to see if the CI should or should not be evaluated on a system. For BIOS settings, I like to limit my CIs to the hardware models that I have certified and tested that it actually works. For Dell models, I use the Win32_ComputerSystem Model identifier. The custom script for the Dell desktop detection logic is the following:</p>
<pre class="brush: powershell; notranslate">
$ErrorActionPreference = 'SilentlyContinue'
$SupportedModels = @(&quot;OptiPlex 5050&quot;,&quot;OptiPlex 5060&quot;,&quot;OptiPlex 5070&quot;,&quot;OptiPlex 7040&quot;,&quot;OptiPlex 7050&quot;)
#-------------------------------------
$CS = gwmi -Class Win32_ComputerSystem
If ($SupportedModels -Contains $CS.Model) {
    Write-Output $CS.Model
    }
</pre>
<p>This corresponds to the following Dell desktop models: Dell OptiPlex 5050, 5060, 5070, 7040, 7050. <strong>NOTE:</strong> Add your own models here in each of the CI Detection Methods.</p>
<p><a href="/wp-content/uploads/2020/04/01-ci-detection-methods.jpg"><img loading="lazy" data-attachment-id="1335" data-orig-size="614,609" class="alignnone size-full wp-image-1335" src="/wp-content/uploads/2020/04/01-ci-detection-methods.jpg" alt="" width="614" height="609" sizes="auto, (max-width: 614px) 100vw, 614px" /></a></p>
<p>For the CI Name and CI Setting Name, I like to use the following naming structure for easy identification and purpose:</p>
<p>{Manufacturer} BIOS – {Laptop/Desktop/All} – {BIOS Setting Name}</p>
<p>So for the Dell Desktop WoL setting would look like the following:</p>
<p>Dell BIOS – Desktop – Wake On LAN</p>
<p>For the CI Description, I like to include the desired setting value and the models that are supported. For the Dell Desktop WoL setting I have the following:</p>
<p>4(LAN):Dell OptiPlex 5050, 5060, 5070, 7040, 7050</p>
<p>I also like to use categories for easy searching/filtering and use “BIOS Settings” and “WoL” for this CI. The CI General tab looks like the following:</p>
<p><a href="/wp-content/uploads/2020/04/02-ci-general-tab.jpg"><img loading="lazy" data-attachment-id="1336" data-orig-size="614,609" class="alignnone size-full wp-image-1336" src="/wp-content/uploads/2020/04/02-ci-general-tab.jpg" alt="" width="614" height="609" sizes="auto, (max-width: 614px) 100vw, 614px" /></a></p>
<p>CI Setting Name is the same:</p>
<p><a href="/wp-content/uploads/2020/04/03-ci-settings-tab-1.jpg"><img loading="lazy" data-attachment-id="1337" data-orig-size="614,609" class="alignnone size-full wp-image-1337" src="/wp-content/uploads/2020/04/03-ci-settings-tab-1.jpg" alt="" width="614" height="609" sizes="auto, (max-width: 614px) 100vw, 614px" /></a></p>
<p><a href="/wp-content/uploads/2020/04/04-ci-setting-general-tab.jpg"><img loading="lazy" data-attachment-id="1339" data-orig-size="654,621" class="alignnone size-full wp-image-1339" src="/wp-content/uploads/2020/04/04-ci-setting-general-tab.jpg" alt="" width="654" height="621" sizes="auto, (max-width: 654px) 100vw, 654px" /></a></p>
<p>I also like to keep the Discovery Script modular so that it is easy to re-use for multiple BIOS settings. By keeping the Setting name at the top of the script, that is the only thing that needs to be changed for creating Discovery Scripts for other BIOS settings. For the Dell Desktop WoL the discovery script would be the following:</p>
<pre class="brush: powershell; notranslate">
#Discovery Script:
$SettingName = 'Wake-On-LAN'
#-------------------------------------
$BIOSSetting = Get-CimInstance -Namespace root\dcim\sysman -ClassName DCIM_BIOSEnumeration | Where-Object { $_.AttributeName -eq $SettingName}
Write-Output $BIOSSetting.CurrentValue
</pre>
<p><a href="/wp-content/uploads/2020/04/05-ci-discovery-script-1.jpg"><img loading="lazy" data-attachment-id="1341" data-orig-size="596,607" class="alignnone size-full wp-image-1341" src="/wp-content/uploads/2020/04/05-ci-discovery-script-1.jpg" alt="" width="596" height="607" sizes="auto, (max-width: 596px) 100vw, 596px" /></a></p>
<p>The Compliance Rule will be a string value that should be compared to the desired setting. In this case, I want this setting to be equal to “4” and I want to run the remediation script when the setting is non-compliant. <strong>NOTE:</strong> In order for the “Run the specified remediation script when this setting is noncompliant” to be visible, there needs to be a remediation script defined which is below.</p>
<p><a href="/wp-content/uploads/2020/04/06-ci-compliance-rule-1.jpg"><img loading="lazy" data-attachment-id="1344" data-orig-size="606,632" class="alignnone size-full wp-image-1344" src="/wp-content/uploads/2020/04/06-ci-compliance-rule-1.jpg" alt="" width="606" height="632" sizes="auto, (max-width: 606px) 100vw, 606px" /></a></p>
<p>Like the modular Discovery Script, I also like to keep the Remediation Script modular so that it is easy to re-use for multiple BIOS settings. By keeping the Setting name, setting value and BIOS password at the top of the script, that is the only thing that needs to be changed for creating Remediation Scripts for other BIOS settings. For the Dell Desktop WoL, the remediation script would be the following:</p>
<pre class="brush: powershell; notranslate">
#Remediation Script:
$SettingName = 'Wake-On-LAN'
$Value = '4' #1-Disable,4-LAN,5-LAN or WLAN,6-WLAN only
$BIOSPW = 'Password1'
#-------------------------------------
$BIOS = Get-CimInstance -Namespace root\dcim\sysman -ClassName DCIM_BIOSService
$BIOSPWSetting = Get-CimInstance -Namespace root\dcim\sysman -classname dcim_biospassword
If (($BIOSPWSetting | ?{$_.AttributeName -eq 'AdminPwd' }).IsSet -eq $false)
{
    $Result = Invoke-CimMethod -InputObject $BIOS -MethodName SetBIOSAttributes -Arguments @{AttributeName=@($SettingName);AttributeValue=@($Value)}
}
elseif (($BIOSPWSetting | ?{$_.AttributeName -eq 'AdminPwd' }).IsSet -eq $true)
{
    $Result = Invoke-CimMethod -InputObject $BIOS -MethodName SetBIOSAttributes -Arguments @{AttributeName=@($SettingName);AttributeValue=@($Value);AuthorizationToken=$BIOSPW}
}
 
Exit $Result.ReturnValue
</pre>
<p><a href="/wp-content/uploads/2020/04/07-ci-remediation-script-1.jpg"><img loading="lazy" data-attachment-id="1346" data-orig-size="596,607" class="alignnone size-full wp-image-1346" src="/wp-content/uploads/2020/04/07-ci-remediation-script-1.jpg" alt="" width="596" height="607" sizes="auto, (max-width: 596px) 100vw, 596px" /></a></p>
<p>In order to change a BIOS setting, a BIOS password is required if one is set. Above is one method for a single static BIOS password. If you have multiple static BIOS passwords or dynamic BIOS Passwords, then more would need to be done in order to determine the correct BIOS password to use. This approach is more secure than using the Dell Command | Configure Utility and passing the password on a command line. If CM is secured properly (which it should be, otherwise you have more important things to worry about), then only the CM admin (or admins) that are scoped to manage CIs will be able to read these directly in the console. Getting the password from the Management Point is probably not impossible, but it would require a bit of work and some luck. As for the client, I have yet been able to find it. However, if there is a way to easily grab this information, please reach out to me and let me know via the comments below or a DM on Twitter.</p>
<p>The other settings, Deep Sleep Control and AC Power Recovery Mode, follow the same approach. For the daily Power-On, I combine each setting in the same CI and it will look like the following:</p>
<p><a href="/wp-content/uploads/2020/04/08-ci-settings-scheduled-power-on.jpg"><img loading="lazy" data-attachment-id="1352" data-orig-size="614,609" class="alignnone size-full wp-image-1352" src="/wp-content/uploads/2020/04/08-ci-settings-scheduled-power-on.jpg" alt="" width="614" height="609" sizes="auto, (max-width: 614px) 100vw, 614px" /></a></p>
<p>Lastly, we need to create a Configuration Baseline. I like to use a similar naming structure for easy identification and purpose:</p>
<p>BIOS Settings – {Purpose} – {Intended Platform} {Prod/Pre-Prod}</p>
<p>So for these WoL settings I use the following:</p>
<p><strong>BIOS Settings – WoL – Desktop Pre-Prod</strong></p>
<p>I like to duplicate Baselines (and even some CIs) into a production and pre-production. That way it is easy to test and make changes once it is already rolled out to production.</p>
<p>For the Baseline Description, I like to include a brief description for the Baseline. For this Baseline, I use the following:</p>
<p><strong>Enabled WoL Settings and daily Power On settings on select desktops</strong></p>
<p>Just like the CI, I also like to use categories for easy searching/filtering and use “BIOS Settings” and “WoL” for this Baseline. The Baseline General tab looks like the following:</p>
<p><a href="/wp-content/uploads/2020/04/09-cb-general-tab-1.jpg"><img loading="lazy" data-attachment-id="1353" data-orig-size="616,538" class="alignnone size-full wp-image-1353" src="/wp-content/uploads/2020/04/09-cb-general-tab-1.jpg" alt="" width="616" height="538" sizes="auto, (max-width: 616px) 100vw, 616px" /></a></p>
<p>Since all Settings might not apply to all targeted systems, it is very important to change the “Purpose” from “Required” (default) to “Optional”. Otherwise, systems that are not applicable will show up as non-compliant. Here I have combined the Dell CIs to same Baseline that contains the HP CIs.</p>
<p><a href="/wp-content/uploads/2020/04/10-cb-evaluation-conditions.jpg"><img loading="lazy" data-attachment-id="1355" data-orig-size="616,538" class="alignnone size-full wp-image-1355" src="/wp-content/uploads/2020/04/10-cb-evaluation-conditions.jpg" alt="" width="616" height="538" sizes="auto, (max-width: 616px) 100vw, 616px" /></a></p>
<p>This Configuration Baseline can now be deployed to a target collection like All Desktops and only the settings will only be applied to the applicable systems based on the detection methods.. Be sure to enable “Remediate noncompliant rules when supported” (and “Allow remediation outside of maintenance window” if desired).</p>
<p><a href="/wp-content/uploads/2020/04/11-cb-baseline-deployment-1.jpg"><img loading="lazy" data-attachment-id="1358" data-orig-size="644,655" class="alignnone size-full wp-image-1358" src="/wp-content/uploads/2020/04/11-cb-baseline-deployment-1.jpg" alt="" width="644" height="655" sizes="auto, (max-width: 644px) 100vw, 644px" /></a></p>
<p>Once again, if you have made it all the way to the bottom of this post, thanks for reading and congratulations! Hopefully this helps you to configure your systems for Wake-On-LAN so that they can be woken up and/or kept powered on during this time when there is a push to get more people to work from home. It will also help with other deployments, upgrades and patching as well. Now scroll back up to the top and download the provided Configuration Baseline and Configuration Items, modify them for your Dell models and test it out in your environment.</p>
<p>Originally posted on <a href="/">https://miketerrill.net/</a></p>
