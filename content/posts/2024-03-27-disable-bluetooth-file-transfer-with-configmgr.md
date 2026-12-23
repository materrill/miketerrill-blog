---
title: "Disable Bluetooth File Transfer with ConfigMgr"
date: "2024-03-27T18:53:53-07:00"
lastmod: "2024-10-14T21:03:39-07:00"
url: "/2024/03/27/disable-bluetooth-file-transfer-with-configmgr/"
slug: "disable-bluetooth-file-transfer-with-configmgr"
wp_id: 1595
categories: ["ConfigMgr", "PowerShell", "Windows 10"]
tags: ["automation", "Bluetooth", "ConfigMgr", "Intune", "PowerShell", "Win10", "windows", "Windows 10"]
description: "March 27, 2024 Update: Add {0000111F-0000-1000-8000-00805F9B34FB} for certain Polycom Bluetooth devices. I recently got a request to see if it was possible to disable Bluetooth file transfer without disabling..."
comments: true
---

<p class="wp-block-paragraph">March 27, 2024</p>



<figure class="wp-block-image size-large is-resized"><a href="/wp-content/uploads/2024/03/image.png"><img loading="lazy" width="648" height="577" data-attachment-id="1660" data-orig-size="648,577" src="/wp-content/uploads/2024/03/image.png" alt="" class="wp-image-1660" style="width:317px;height:auto" sizes="auto, (max-width: 648px) 100vw, 648px" /></a></figure>



<p class="wp-block-paragraph">Update: Add {0000111F-0000-1000-8000-00805F9B34FB} for certain Polycom Bluetooth devices.</p>



<p class="wp-block-paragraph">I recently got a request to see if it was possible to disable Bluetooth file transfer without disabling Bluetooth (because that would be bad) using Configuration Manager. Challenge accepted! First things first, read up on the <a href="https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-bluetooth" target="_blank" rel="noreferrer noopener">Bluetooth Policy CSP</a> to see if it is possible and what all is involved. Second, do a search on the internet to see if someone else has already solved this problem. After searching and searching, the only thing that I found was blogs that regurgitated the docs on how to completely disable Bluetooth. That was a non-started with all of the Bluetooth devices today.</p>



<p class="wp-block-paragraph">Back to the policy to see if I could create a PowerShell script that could be used in a Configuration Item and Configuration Baseline. In the CSP, there is a setting called <a href="https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-bluetooth#bluetooth-servicesallowedlist" target="_blank" rel="noreferrer noopener">ServicesAllowedList</a>. This default for this setting is an empty string and it means that everything is allowed. However, once a value is defined, then whatever is in that value is allowed and everything else is blocked. These services are in the form of a UUID.</p>



<p class="wp-block-paragraph">In my searches, I had found some suggestions of using AppLocker to block the executable that is used for Bluetooth file transfer called Fsquirt. However, from the searches, it appears that this might not block file transfers from 3rd-party apps that use the Microsoft Bluetooth API. There are two services, called OBEX Object Push (OPP) (which is for file transfer) and Object Exchange (OBEX) (which is the protocol used for file transfer), that when disabled should block any Bluetooth file transfer.</p>



<p class="wp-block-paragraph">This left 14 UUIDs that needed to be set for the value in order for other Bluetooth devices to continue to work. Using a little bit of PowerShell running as SYSTEM (this setting can only be set as SYSTEM, running as Admin is not enough), we can check to see that this value is set correctly and set it if it is not.</p>



<p class="wp-block-paragraph">In ConfigMgr, create new CI. Be sure to select &#8220;This configuration item contains application settings&#8221;:<br>Or download here: <br><a href="https://1drv.ms/u/s!ApeSspcdSGMliaYFcPIdeGxWXa7Eyw?e=fczTok">Bluetooth File Transfer &#8211; Disable</a> <br><a href="https://1drv.ms/u/s!ApeSspcdSGMliaYG-8GAoaiUDTtgSw?e=duk9aH">Bluetooth File Transfer &#8211; Enable</a></p>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2022/10/image-1.png"><img loading="lazy" width="770" height="741" data-attachment-id="1601" data-orig-size="770,741" src="/wp-content/uploads/2022/10/image-1.png" alt="" class="wp-image-1601" sizes="auto, (max-width: 770px) 100vw, 770px" /></a></figure>



<p class="wp-block-paragraph">On the <strong>Detection Methods</strong> step, enter the following PowerShell. This will be used to determine if the system has Bluetooth. It could also be modified to be used for exceptions.</p>



<pre class="wp-block-code"><code>#Detect Bluetooth Devices
$BluetoothDevices = Get-WmiObject 'Win32_PnPEntity' | Where-Object {$_.Caption -like '*Bluetooth*'}
if ($BluetoothDevices) {
    Write-Output "Bluetooth Device(s) Detected"
    }</code></pre>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2022/10/image-2.png"><img loading="lazy" width="770" height="741" data-attachment-id="1603" data-orig-size="770,741" src="/wp-content/uploads/2022/10/image-2.png" alt="" class="wp-image-1603" sizes="auto, (max-width: 770px) 100vw, 770px" /></a></figure>



<p class="wp-block-paragraph">On the <strong>Settings</strong> step, click the <strong>New</strong> button to create a new Setting. Give it the name <strong>Bluetooth File Transfer &#8211; Disable</strong>.</p>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2022/10/image-3.png"><img loading="lazy" width="654" height="621" data-attachment-id="1605" data-orig-size="654,621" src="/wp-content/uploads/2022/10/image-3.png" alt="" class="wp-image-1605" sizes="auto, (max-width: 654px) 100vw, 654px" /></a></figure>



<p class="wp-block-paragraph">For the <strong>Discovery script</strong>, use the following PowerShell. This contains the 14 UUIDs that are to be allowed:</p>



<pre class="wp-block-code"><code>#Disable Bluetooth File Transfer
#Discovery Script
#22.10.15
$Compliance = "Compliant"
$TargetServicesAllowedList = "{0000111E-0000-1000-8000-00805F9B34FB};{00001203-0000-1000-8000-00805F9B34FB};{00001108-0000-1000-8000-00805F9B34FB};{00001200-0000-1000-8000-00805F9B34FB};{0000110B-0000-1000-8000-00805F9B34FB};{0000110C-0000-1000-8000-00805F9B34FB};{0000110E-0000-1000-8000-00805F9B34FB};{0000110F-0000-1000-8000-00805F9B34FB};{00001124-0000-1000-8000-00805F9B34FB};{00001801-0000-1000-8000-00805F9B34FB};{00001812-0000-1000-8000-00805F9B34FB};{00001800-0000-1000-8000-00805F9B34FB};{0000180A-0000-1000-8000-00805F9B34FB};{00001813-0000-1000-8000-00805F9B34FB}"
$CurrentServicesAllowedList = (Get-CimInstance -Namespace 'root\cimv2\mdm\dmmap' -Query 'Select * from MDM_Policy_Result01_Bluetooth02').ServicesAllowedList

if ($CurrentServicesAllowedList -ne $TargetServicesAllowedList) 
    {
    $Compliance = "Non-compliant"
    }

$Compliance</code></pre>



<p class="wp-block-paragraph">For the <strong>Remediation script</strong>, use the following PowerShell.</p>



<pre class="wp-block-code"><code>#Disable Bluetooth File Transfer
#Remediation Script
#22.10.15
$Compliance = "Compliant"
$TargetServicesAllowedList = "{0000111E-0000-1000-8000-00805F9B34FB};{00001203-0000-1000-8000-00805F9B34FB};{00001108-0000-1000-8000-00805F9B34FB};{00001200-0000-1000-8000-00805F9B34FB};{0000110B-0000-1000-8000-00805F9B34FB};{0000110C-0000-1000-8000-00805F9B34FB};{0000110E-0000-1000-8000-00805F9B34FB};{0000110F-0000-1000-8000-00805F9B34FB};{00001124-0000-1000-8000-00805F9B34FB};{00001801-0000-1000-8000-00805F9B34FB};{00001812-0000-1000-8000-00805F9B34FB};{00001800-0000-1000-8000-00805F9B34FB};{0000180A-0000-1000-8000-00805F9B34FB};{00001813-0000-1000-8000-00805F9B34FB}"
$CurrentServicesAllowedList = (Get-CimInstance -Namespace 'root\cimv2\mdm\dmmap' -Query 'Select * from MDM_Policy_Result01_Bluetooth02').ServicesAllowedList

if ($CurrentServicesAllowedList -ne $TargetServicesAllowedList) 
    {
    $Compliance = "Non-compliant"
    }

if ($Compliance = "Non-compliant") {
    #Check for Instance
    $BluetoothPolicy = Get-CimInstance -Namespace 'root\cimv2\mdm\dmmap' -Query 'Select * from MDM_Policy_Config01_Bluetooth02'

    #Turn off Bluetooth file transfer
    #If Bluetooth policy exists then set ServicesAllowedList
    if ($BluetoothPolicy)
        {
        $Result = Set-CimInstance -InputObject $BluetoothPolicy -Property @{ParentID="./Vendor/MSFT/Policy/Config";InstanceID="Bluetooth";ServicesAllowedList=$TargetServicesAllowedList}
        }
    #If Bluetooth policy does not exist then create it and set ServicesAllowedList
    else {
        $Result = New-CimInstance -Namespace 'root\cimv2\mdm\dmmap' -ClassName 'MDM_Policy_Config01_Bluetooth02' -Property @{ParentID="./Vendor/MSFT/Policy/Config";InstanceID="Bluetooth";ServicesAllowedList=$TargetServicesAllowedList}
        }
    }
Exit $Result.ReturnValue</code></pre>



<p class="wp-block-paragraph">NOTE: If you might be wondering why I double check for compliance again in the remediation script is because there is a bug in CM that we have hit twice now after upgrades. The remediation script will just randomly run on systems. This created a mess when our site balancing script decided to run causing tens of thousands of clients to re-assign their site (which the discovery script has a very controlled fashion for doing so but the remediation did not have the logic). Now we include this for any major changes just to be safe.</p>



<p class="wp-block-paragraph">Create a <strong>Compliance Rule</strong> using the following settings:</p>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2022/10/image-4.png"><img loading="lazy" width="606" height="632" data-attachment-id="1609" data-orig-size="606,632" src="/wp-content/uploads/2022/10/image-4.png" alt="" class="wp-image-1609" sizes="auto, (max-width: 606px) 100vw, 606px" /></a></figure>



<p class="wp-block-paragraph">Finish creating the CI and then create a Baseline. Be sure to change the <strong>Purpose</strong> to <strong>Optional</strong>. This way if a device that is targeted does not have Bluetooth, it will just not be applicable.</p>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2022/10/image-5.png"><img loading="lazy" width="624" height="607" data-attachment-id="1611" data-orig-size="624,607" src="/wp-content/uploads/2022/10/image-5.png" alt="" class="wp-image-1611" sizes="auto, (max-width: 624px) 100vw, 624px" /></a></figure>



<p class="wp-block-paragraph">Create a test collection and deploy the Baseline.</p>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2022/10/image-6.png"><img loading="lazy" width="644" height="655" data-attachment-id="1614" data-orig-size="644,655" src="/wp-content/uploads/2022/10/image-6.png" alt="" class="wp-image-1614" sizes="auto, (max-width: 644px) 100vw, 644px" /></a></figure>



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



<p class="wp-block-paragraph">Add the device to the collection that was set up earlier for the Baseline deployment and make sure it shows up under the <strong>Configuration Manager Properties</strong> under the <strong>Configurations</strong> tab and that it has been evaluated and is compliant.</p>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2022/10/image-16.png"><img loading="lazy" width="400" height="486" data-attachment-id="1632" data-orig-size="400,486" src="/wp-content/uploads/2022/10/image-16.png" alt="" class="wp-image-1632" sizes="auto, (max-width: 400px) 100vw, 400px" /></a></figure>



<p class="wp-block-paragraph">Click the View Report button and it should show that setting has been remediated.</p>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2022/10/image-17.png"><img loading="lazy" width="1024" height="874" data-attachment-id="1634" data-orig-size="1066,910" src="/wp-content/uploads/2022/10/image-17.png" alt="" class="wp-image-1634" sizes="auto, (max-width: 1024px) 100vw, 1024px" /></a></figure>



<p class="wp-block-paragraph">Repeat the test above and this time it should say that the transfer was not completed and that file transfer is disabled by policy.</p>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2022/10/image-18.png"><img loading="lazy" width="672" height="550" data-attachment-id="1636" data-orig-size="672,550" src="/wp-content/uploads/2022/10/image-18.png" alt="" class="wp-image-1636" sizes="auto, (max-width: 672px) 100vw, 672px" /></a></figure>



<p class="wp-block-paragraph">Keep in mind that this setting will persist even if the device is no longer targeted with the <strong>Bluetooth File Transfer &#8211; Disable</strong> Baseline. In the links above, I have also created a CI and Baseline that will enable file transfer again by clearing the ServicesAllowedList value. Be sure to test this in your environment with the various Bluetooth devices that are used to ensure there are no issues. In the testing that I have done, everything has continued to work, and I am able to pair/use Bluetooth devices. If you do run into any issues, please leave a comment below. Also, open up a support case with the vendor as they might have their own GUID that can be added.</p>



<p class="wp-block-paragraph">Originally posted on&nbsp;<a href="/">https://miketerrill.net/</a></p>
