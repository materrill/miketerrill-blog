---
title: "How to Deploy Dell Command | PowerShell Provider with ConfigMgr"
date: "2016-10-23T19:27:26-07:00"
lastmod: "2016-10-23T19:27:26-07:00"
url: "/2016/10/23/how-to-deploy-dell-command-powershell-provider-with-configmgr/"
slug: "how-to-deploy-dell-command-powershell-provider-with-configmgr"
wp_id: 651
categories: ["ConfigMgr", "PowerShell", "Windows 10"]
tags: ["BIOS", "ConfigMgr", "Dell", "PowerShell", "SCCM", "SecureBoot", "UEFI", "Win10", "Windows 10", "Windows PowerShell"]
description: "Dell provides multiple tools for getting and setting their BIOS/UEFI settings. In previous posts, I have talked about Dell Command | Monitor, which can be used to inventory Dell specific hardware settings using..."
comments: true
---

<p><a href="/wp-content/uploads/2016/10/dell-command-powershell-provider.jpg"><img loading="lazy" data-attachment-id="664" data-orig-size="455,65" class="alignnone size-medium wp-image-664" src="/wp-content/uploads/2016/10/dell-command-powershell-provider.jpg" alt="dell-command-powershell-provider" width="300" height="43" sizes="auto, (max-width: 300px) 100vw, 300px" /></a></p>
<p>Dell provides multiple tools for getting and setting their BIOS/UEFI settings. In previous posts, I have talked about Dell Command | Monitor, which can be used to inventory Dell specific hardware settings using Configuration Manager (see <a href="/2016/05/08/how-to-inventory-dell-bios-and-uefi-settings-with-configmgr-part-1/" target="_blank">How to Inventory Dell BIOS and UEFI Settings with ConfigMgr Part 1</a> and <a href="/2016/05/09/how-to-inventory-dell-bios-and-uefi-settings-with-configmgr-part-2/" target="_blank">How to Inventory Dell BIOS and UEFI Settings with ConfigMgr Part 2)</a>. I have also showed <a href="/2015/08/24/how-to-create-a-dell-command-configure-package-in-configmgr/" target="_blank">How to create a Dell Command | Configure Package in ConfigMgr </a> that can be used in a task sequence to make BIOS/UEFI changes. The Dell Command | Configure utility, also know as CCTK, can be used to get values as well as set values. Dell also has the <a href="http://en.community.dell.com/techcenter/enterprise-client/w/wiki/6901.dell-command-powershell-provider" target="_blank">Dell Command | PowerShell Provider </a>that allows you to get and set BIOS/UEFI settings with (you guessed it) PowerShell. Now you are probably wondering why do I need this PowerShell Provider when I have the CCTK? Good question!</p>
<p>It really comes down to the task at hand and how you plan to create a solution for it. If you simply just need to set a setting or two, then the CCTK might be the best bet. But if you are looking to get information and then execute an action, well then PowerShell is going to be a better tool for the job (think about Configuration Manager Settings Management). The downside is that you need PowerShell version 3.0 or later (for DellBIOSProvider 1.1), which mean that you will need to add PowerShell to your Boot Images if you plan on using it in WinPE (which adds around 100MB to the size).</p>
<p>So lets jump in and see what it takes to get the Dell Command | PowerShell Provider deployed using Configuration Manager. The first thing you want to do is install the latest version (DellBIOSProvider 1.1 is the most current version at the time of this blog). On a Dell test system that has access to the Internet, download the latest version from the <a href="https://www.powershellgallery.com/packages/DellBIOSProvider/1.1" target="_blank">PowerShell Gallery </a>(BTW &#8211; the download links to the Dell Support site on the <a href="http://en.community.dell.com/techcenter/enterprise-client/w/wiki/6901.dell-command-powershell-provider" target="_blank">Dell Command | PowerShell Provider </a>TechCenter site have not been updated and still point to version 1.0).</p>
<ol>
<li>On your Dell test system, open PowerShell and run the following command to download the PowerShell Provider from the PowerShell Gallery (it may prompt you to install some additional items first):<br />
Save-Module -Name DellBIOSProvider -Path c:\temp<br />
NOTE: You could distribute the commands on the PowerShell Gallery page if you allow all of your computers to connect to the Internet and install modules from the PowerShell gallery. Otherwise, continue reading for how to deploy it with Configuration Manager.<br />
<a href="/wp-content/uploads/2016/10/001-dellbiosprovider-1-1.jpg"><img loading="lazy" data-attachment-id="658" data-orig-size="823,493" class="alignnone size-medium wp-image-658" src="/wp-content/uploads/2016/10/001-dellbiosprovider-1-1.jpg" alt="001-dellbiosprovider-1-1" width="300" height="180" sizes="auto, (max-width: 300px) 100vw, 300px" /></a></li>
<li>Copy the entire contents to your Application source repository. I have created the following subdirectory structure in my Application source repository: \\ContentSource\Applications\Dell\Command-PowerShell Provider\1.1\x64 and copied the DellBIOSProvider folder into this directory.<br />
<a href="/wp-content/uploads/2016/10/002-dellbiosprovider-1-1.jpg"><img loading="lazy" data-attachment-id="659" data-orig-size="1003,501" class="alignnone size-medium wp-image-659" src="/wp-content/uploads/2016/10/002-dellbiosprovider-1-1.jpg" alt="002-dellbiosprovider-1-1" width="300" height="150" sizes="auto, (max-width: 300px) 100vw, 300px" /></a></li>
<li>Create a file called Install-x64.ps1 in this directory with the following contents:
<pre class="brush: powershell; notranslate">
#Copy the DellBIOSProvider files into the Windows PowerShell Modules directory
Copy-Item -Path &quot;$pwd\DellBIOSProvider\&quot; -Destination &quot;$env:ProgramFiles\WindowsPowerShell\Modules\DellBIOSProvider\1.1&quot; -Recurse -Force

#Import the DellBIOSProvider module into current session only for success/fail testing during deployment
#Either modify default system profiles or start scripts with the following command
Import-Module &quot;DellBIOSProvider&quot;

</pre>
</li>
<li>Your Application source directory should now contain the DellBIOSProvider folder and Install-x64.ps1.<br />
<a href="/wp-content/uploads/2016/10/003-dellbiosprovider-1-1.jpg"><img loading="lazy" data-attachment-id="660" data-orig-size="1003,501" class="alignnone size-medium wp-image-660" src="/wp-content/uploads/2016/10/003-dellbiosprovider-1-1.jpg" alt="003-dellbiosprovider-1-1" width="300" height="150" sizes="auto, (max-width: 300px) 100vw, 300px" /></a></li>
<li>In the ConfigMgr Console, create a new Application, select Manually specify the application information and click Next.</li>
<li>On the General Information tab, Fill in Dell Command | PowerShell Provider for the Name, Dell for the Publisher, 1.1 for the Software version, check Allow this application to be installed from the Install Application task sequence action without being deployed and click Next.</li>
<li>On the Application Catalog tab, optionally enter additional information and select an icon (I like to use the icon from the CCTK GUI) and click Next.</li>
<li>On the Deployment Types tab, click the Add button.</li>
<li>On the General tab of the Create Deployment Type Wizard, select Script Installer from the Type drop down and click Next.</li>
<li>On the General Information tab, enter Install-x64 and click Next.</li>
<li>On the Content tab, browse to your Application source repository (I use \\ContentSource\Applications\Dell\Command-PowerShell Provider\1.1\x64). For the Installation program use: powershell.exe -ExecutionPolicy Bypass -file &#8220;.\Install-x64.ps1&#8221; (NOTE: you depending on how your ConfigMgr PowerShell Client setting is configured you might not need the -ExecutionPolicy Bypass in the command line).</li>
<li>On the Detection Method tab, click Add Clause.</li>
<li>On the Detection Rule window, leave the Setting Type to File System and the Type to File. For the Path enter: %PROGRAMFILES%\WindowsPowerShell\Modules\DellBIOSProvider\1.1 and for the File or folder name enter DellBIOSProvider.dll. Uncheck This file or folder is associated with a 32-bit application on 64-bit systems. Leave the setting This file system setting must exist on the target system to indicate presence of this application and click OK. NOTE: Dell has not increased the version of this DLL to 1.1. It is still listed as 1.0.0.0. The other alternative is to use the timestamp on the file if detecting presence is not good enough for your environment.</li>
<li>Back on the Detection Method tab, verify that the newly created detection method rule shows up and click Next.</li>
<li>On the User Experience tab, change the Installation behavior to Install for System, the Logon requirement to Whether or not a user is logged on, the Installation program visibility to Hidden and click Next.</li>
<li>On the Requirements tab, click Add.</li>
<li>On the Create Requirement, select the 64-bit operating systems that you support in your environment and click OK.</li>
<li>Back on the Requirements tab, add any other requirements that are necessary for your environment and click Next.</li>
<li>On the Dependencies tab, add any dependencies that are required in your environment and click Next. NOTE: the Dell PowerShell Provider does have a dependency on the Visual C++ Runtimes so if these are not deployed in your environment you may need to add them as a dependency. For the exact versions, see the Dell Command | PowerShell Provider documentation.</li>
<li>On the Summary tab, verify the information and click Next.</li>
<li>On the Completion tab, verify the success and click Close.</li>
<li>Back on the Deployment Types tab, click Next. NOTE: use the same process on a 32-bit system if you support 32-bit in your environment.</li>
<li>On the Summary tab, verify the information and click Next.</li>
<li>On the Completion tab, verify the success and click Close.</li>
<li>You will now see the Application with one Deployment Type listed in the console. Now we need to distribute the content to the Distribution Point(s). Right-click and select Distribute Content.</li>
<li>On the General screen of the Distribute Content Wizard, click Next.</li>
<li>On the Content screen, click Next.</li>
<li>On the Content Destination screen, select the desired Distribution Point Group (or Distribution Point) and click Next.</li>
<li>On the Summary screen, confirm the settings and click Next.</li>
<li>On the Completion screen, verify the wizard completed successfully and click Close.</li>
<li>Now we need to create a collection that contains only Dell workstation clients that we can use to deploy the newly created Dell Command | PowerShell Provider Application. See step number 35 on <a href="/2016/05/08/how-to-inventory-dell-bios-and-uefi-settings-with-configmgr-part-1/" target="_blank">How to Inventory Dell BIOS and UEFI Settings with ConfigMgr Part 1</a> on how to do this.</li>
<li>Create a test deployment of the Dell Command | PowerShell Provider Application and verify that it is installing correctly. Create a collection called Dell Command | PowerShell Provider 1.1 and limit it to the previously created Dell Workstation Clients collection. Add a few Dell test machines. Back in the Software Library in the ConfigMgr Console, right click on Dell Command | PowerShell Provider Application and select Deploy.</li>
<li>On the General screen of the Deploy Software Wizard, select the Dell Command | PowerShell Provider 1.1 collection and click Next. Note: Be sure to thoroughly test this in a lab first!</li>
<li>On the Content screen, verify that the content has already been distributed to the Distribution Point Group(s)/Distribution Point(s) and click Next.</li>
<li>On the Deployment Settings screen, choose Required for the Purpose and click Next.</li>
<li>On the Scheduling screen, select the desired schedule and click Next.</li>
<li>On the User Experience screen, select the desired settings and click Next.</li>
<li>On the Alerts screen, click Next.</li>
<li>On the Summary screen, verify the settings and click Next.</li>
<li>On the Completion screen, verify the wizard completed successfully and click Close.</li>
<li>Next, verify that it installed successfully by looking in Software Center or browse to C:\Program Files\WindowsPowerShell\Modules on a test system and you should see the DellBIOSProvider directory with all of the files. Open up an elevated PowerShell prompt and run: Import-Module DellBIOSProvider. If this is successful you can run Get-DellBiosSettings and it should list out the BIOS settings for the current system.<br />
<a href="/wp-content/uploads/2016/10/004-powershell-prompt.jpg"><img loading="lazy" data-attachment-id="661" data-orig-size="859,216" class="alignnone size-medium wp-image-661" src="/wp-content/uploads/2016/10/004-powershell-prompt.jpg" alt="004-powershell-prompt" width="300" height="75" sizes="auto, (max-width: 300px) 100vw, 300px" /></a><br />
<a href="/wp-content/uploads/2016/10/005-powershell-prompt.jpg"><img loading="lazy" data-attachment-id="662" data-orig-size="1109,752" class="alignnone size-medium wp-image-662" src="/wp-content/uploads/2016/10/005-powershell-prompt.jpg" alt="005-powershell-prompt" width="300" height="203" sizes="auto, (max-width: 300px) 100vw, 300px" /></a></li>
</ol>
<p>Now that Dell Command | PowerShell Provider is deployed, we can run a number of PowerShell commands on Dell systems to both get and set Dell BIOS settings (even some settings that Dell Command | Monitor does not report). In the future I will write more posts on how you can use ConfigMgr to leverage this new PowerShell provider.</p>
<p>Originally posted on <a href="/">https://miketerrill.net/</a></p>
