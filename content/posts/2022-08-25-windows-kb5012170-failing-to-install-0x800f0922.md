---
title: "Windows KB5012170 failing to install (0x800F0922)"
date: "2022-08-25T20:29:40-07:00"
lastmod: "2022-08-25T20:29:40-07:00"
url: "/2022/08/25/windows-kb5012170-failing-to-install-0x800f0922/"
slug: "windows-kb5012170-failing-to-install-0x800f0922"
wp_id: 1575
categories: ["ConfigMgr", "MEMCM", "OSD", "PowerShell", "Windows 10"]
tags: ["BIOS", "ConfigMgr", "OSD", "SecureBoot", "TPM", "UEFI", "Win10", "Windows 10"]
description: "August 25, 2022 Windows KB5012170 is turning out to be one of those patches that is causing a ton of headaches. The biggest one is for those user’s that got the lovely BitLocker Recovery screen but had no idea what..."
comments: true
---

<p class="wp-block-paragraph">August 25, 2022</p>



<p class="wp-block-paragraph">Windows <a rel="noreferrer noopener" href="https://support.microsoft.com/en-us/topic/kb5012170-security-update-for-secure-boot-dbx-august-9-2022-72ff5eed-25b4-47c7-be28-c42bd211bb15" target="_blank">KB5012170</a> is turning out to be one of those patches that is causing a ton of headaches. The biggest one is for those user&#8217;s that got the lovely BitLocker Recovery screen but had no idea what their BitLocker recovery key is or where to find it. This happened to my father-in-law&#8217;s laptop and unfortunately the recovery key was not listed in his Microsoft account. His laptop was basically ransomwared without the ability to pay the ransom (luckily his son-in-law knows a thing or two about deploying Windows).</p>



<p class="wp-block-paragraph">The intent of this patch is actually good as it addresses three security vulnerabilities (CVEs) by updating the Secure Boot Forbidden Data (DBX) and blocking these compromised boot loaders. In other words, do not skip it, but rather take a crawl-walk-run approach when deploying it and be sure to test it thoroughly. Microsoft has now acknowledged another issue with this patch where it fails to install with error 0x800F0922. This is now listed on the support article under know issues:</p>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2022/08/image-4.png"><img loading="lazy" width="758" height="180" data-attachment-id="1579" data-orig-size="758,180" src="/wp-content/uploads/2022/08/image-4.png" alt="" class="wp-image-1579" sizes="auto, (max-width: 758px) 100vw, 758px" /></a></figure>



<p class="wp-block-paragraph">Although not as bad as the BitLocker issue, this one has some administrators scratching their head (and rightfully so). Microsoft says that updating the UEFI bios could help in some cases. However, if you have some models that are installing this update without any issues and the same models that are failing to install the update, the problem could be not with the UEFI bios version, but actually the TPM settings.</p>



<p class="wp-block-paragraph">Running this update on a HP ProBook 445 G8 that I have in my lab, I was getting this exact error code:</p>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2022/08/image-5.png"><img loading="lazy" width="1024" height="501" data-attachment-id="1581" data-orig-size="1896,928" src="/wp-content/uploads/2022/08/image-5.png" alt="" class="wp-image-1581" sizes="auto, (max-width: 1024px) 100vw, 1024px" /></a></figure>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2022/08/image-6.png"><img loading="lazy" width="767" height="594" data-attachment-id="1583" data-orig-size="767,594" src="/wp-content/uploads/2022/08/image-6.png" alt="" class="wp-image-1583" sizes="auto, (max-width: 767px) 100vw, 767px" /></a></figure>



<p class="wp-block-paragraph">Checking the TPM State configuration of this machine, I can see that the TPM State is set to Disable:</p>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2022/08/image-7.png"><img loading="lazy" width="841" height="485" data-attachment-id="1585" data-orig-size="841,485" src="/wp-content/uploads/2022/08/image-7.png" alt="" class="wp-image-1585" sizes="auto, (max-width: 841px) 100vw, 841px" /></a></figure>



<p class="wp-block-paragraph">(See my post <a href="/2016/01/31/how-to-inventory-hp-bios-and-uefi-settings-with-configmgr/" target="_blank" rel="noreferrer noopener">How to Inventory HP BIOS and UEFI Settings with ConfigMgr</a> on how to get this data back via hardware inventory)</p>



<p class="wp-block-paragraph">This also happens to be one of the settings that I talked about in my TPM Management &#8211; Getting Ready for Windows 11 session that I gave with <a rel="noreferrer noopener" href="https://twitter.com/mniehaus" target="_blank">Michael Niehaus</a> at <a href="https://mmsmoa.com/" target="_blank" rel="noreferrer noopener">MMSMOA</a> the past May:</p>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2022/08/image-8.png"><img loading="lazy" width="1024" height="568" data-attachment-id="1587" data-orig-size="1100,611" src="/wp-content/uploads/2022/08/image-8.png" alt="" class="wp-image-1587" sizes="auto, (max-width: 1024px) 100vw, 1024px" /></a></figure>



<p class="wp-block-paragraph">This can be monitored and remediated using by creating a CI using the following PowerShell and along with TPM State, be sure to set the TPM Activation Policy to &#8216;No prompts&#8217; so that the end user does not get prompted after the reboot:</p>



<pre class="wp-block-code"><code>#Discovery Script:
$SettingName = 'TPM State'
#-------------------------------------
$BIOSSetting = gwmi -class hp_biossetting -Namespace "root\hp\instrumentedbios" -Filter "Name='$SettingName'"
Write-Output $BIOSSetting.CurrentValue

#Remediation Script:
$SettingName = 'TPM State'
$Value = 'Enable' #Disable,Enable
$BIOSPW = 'Password1'
#-------------------------------------
$BIOS= gwmi -class hp_biossettinginterface -Namespace "root\hp\instrumentedbios"
$BIOSSetting = gwmi -class hp_biossetting -Namespace "root\hp\instrumentedbios"
If (($BIOSSetting | ?{ $_.Name -eq 'Setup Password' }).IsSet -eq 0)
{
    $Result = $BIOS.SetBIOSSetting($SettingName,$Value)
}
elseif (($BIOSSetting | ?{ $_.Name -eq 'Setup Password' }).IsSet -eq 1)
{
    $PW = "&lt;utf-16/&gt;$BIOSPW"
    $Result = $BIOS.SetBIOSSetting($SettingName,$Value,$PW)
}

#Discovery Script:
$SettingName = 'TPM Activation Policy'
#-------------------------------------
$BIOSSetting = gwmi -class hp_biossetting -Namespace "root\hp\instrumentedbios" -Filter "Name='$SettingName'"
Write-Output $BIOSSetting.CurrentValue
Write-Output $BIOSSetting.PossibleValues

#Remediation Script:
$SettingName = 'TPM Activation Policy'
$Value = 'No prompts' #Disable,Enable
$BIOSPW = 'Password1'
#-------------------------------------
$BIOS= gwmi -class hp_biossettinginterface -Namespace "root\hp\instrumentedbios"
$BIOSSetting = gwmi -class hp_biossetting -Namespace "root\hp\instrumentedbios"
If (($BIOSSetting | ?{ $_.Name -eq 'Setup Password' }).IsSet -eq 0)
{
    $Result = $BIOS.SetBIOSSetting($SettingName,$Value)
}
elseif (($BIOSSetting | ?{ $_.Name -eq 'Setup Password' }).IsSet -eq 1)
{
    $PW = "&lt;utf-16/&gt;$BIOSPW"
    $Result = $BIOS.SetBIOSSetting($SettingName,$Value,$PW)
}</code></pre>



<p class="wp-block-paragraph">These will configure the following settings:</p>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2022/08/image-9.png"><img loading="lazy" width="1024" height="576" data-attachment-id="1591" data-orig-size="1920,1080" src="/wp-content/uploads/2022/08/image-9.png" alt="" class="wp-image-1591" sizes="auto, (max-width: 1024px) 100vw, 1024px" /></a></figure>



<p class="wp-block-paragraph">These settings do need a reboot before attempting the patch install again, but after the reboot, the patch should install just fine.</p>



<p class="wp-block-paragraph">Originally posted on <a href="/">https://miketerrill.net/</a></p>
