---
title: "RDCMan v2.7 Unknown disconnection reason 3848"
date: "2014-11-26T13:26:07-07:00"
lastmod: "2014-11-26T13:26:07-07:00"
url: "/2014/11/26/rdcman-v2-7-unknown-disconnection-reason-3848/"
slug: "rdcman-v2-7-unknown-disconnection-reason-3848"
wp_id: 160
categories: ["PowerShell"]
tags: ["Hyper-V", "PowerShell", "RDCMan", "Remote Desktop Connection Manager", "Windows PowerShell"]
description: "Last week Microsoft released Remote Desktop Connection Manager version 2.7 (aka RDCMan). It has some really cool features and supports Windows 8.1 and Windows Server 2012 R2. This tool is essential if you run a lot..."
comments: true
---

<p><a href="/wp-content/uploads/2014/11/rdcman-logo.png"><img loading="lazy" data-attachment-id="166" data-orig-size="617,78" class="alignnone size-medium wp-image-166" src="/wp-content/uploads/2014/11/rdcman-logo.png" alt="RDCMan-logo" width="300" height="37" sizes="auto, (max-width: 300px) 100vw, 300px" /></a></p>
<p>Last week Microsoft released <a href="http://www.microsoft.com/en-us/download/details.aspx?id=44989" target="_blank">Remote Desktop Connection Manager version 2.7</a> (aka RDCMan).  It has some really cool features and supports Windows 8.1 and Windows Server 2012 R2.  This tool is essential if you run a lot of virtual machines.  One of the new features allows the ability to connect directly to virtual machines (called virtual machine connect-to-console support).  Configuring a connection for this new feature is rather easy once you have the ID of the virtual machine.  The following PowerShell command should do the trick:</p>
<pre class="brush: powershell; notranslate">
get-vm VMName | Select Id
</pre>
<p>Once you have this information, enter it on the Server Settings tab like in the following screen shot:</p>
<p><a href="/wp-content/uploads/2014/11/rdcman.png"><img loading="lazy" data-attachment-id="162" data-orig-size="542,442" class="alignnone size-medium wp-image-162" src="/wp-content/uploads/2014/11/rdcman.png" alt="RDCMan" width="300" height="244" sizes="auto, (max-width: 300px) 100vw, 300px" /></a></p>
<p>The Server name field is the name or IP address of the Hyper-V host and not the VM.</p>
<p>Once you have this setup, you should be all set&#8230;that is unless you get the following error like I did (BTW &#8211; I am running Windows 8.1 Enterprise x64 on my laptop as my Hyper-V host):</p>
<p><a href="/wp-content/uploads/2014/11/rdcman2.png"><img loading="lazy" data-attachment-id="163" data-orig-size="317,107" class="alignnone size-medium wp-image-163" src="/wp-content/uploads/2014/11/rdcman2.png" alt="RDCMan2" width="300" height="101" sizes="auto, (max-width: 300px) 100vw, 300px" /></a></p>
<p>Disconnected from VMNAME (192.168.1.243)<br />
[Unknown disconnection reason 3848]</p>
<p>The reason for the error appears to be that the Credential Security Service Provider (CredSSP) policy on the Hyper-V host is not enabled to authenticate user credentials from a remote location.  Setting the following registry keys fixed part of the problem for me.</p>
<pre class="brush: powershell; notranslate">
#Disclaimer:
#Your use of these example scripts or cmdlets is at your sole risk. This information is provided “as-is”, without any warranty, whether express or implied, of accuracy,
#completeness, fitness for a particular purpose, title or non-infringement. I shall not be liable for any damages you may sustain by using these examples, whether direct,
#indirect, special, incidental or consequential.

New-ItemProperty -Path HKLM:\SYSTEM\CurrentControlSet\Control\Lsa\Credssp\PolicyDefaults\AllowDefaultCredentials -Name Hyper-V -PropertyType String -Value &quot;Microsoft Virtual Console Service/*&quot; -Force
New-ItemProperty -Path HKLM:\SYSTEM\CurrentControlSet\Control\Lsa\Credssp\PolicyDefaults\AllowDefaultCredentialsDomain -Name Hyper-V -PropertyType String -Value &quot;Microsoft Virtual Console Service/*&quot; -Force
New-ItemProperty -Path HKLM:\SYSTEM\CurrentControlSet\Control\Lsa\Credssp\PolicyDefaults\AllowFreshCredentials -Name Hyper-V -PropertyType String -Value &quot;Microsoft Virtual Console Service/*&quot; -Force
New-ItemProperty -Path HKLM:\SYSTEM\CurrentControlSet\Control\Lsa\Credssp\PolicyDefaults\AllowFreshCredentialsDomain -Name Hyper-V -PropertyType String -Value &quot;Microsoft Virtual Console Service/*&quot; -Force
New-ItemProperty -Path HKLM:\SYSTEM\CurrentControlSet\Control\Lsa\Credssp\PolicyDefaults\AllowFreshCredentialsWhenNTLMOnly -Name Hyper-V -PropertyType String -Value &quot;Microsoft Virtual Console Service/*&quot; -Force
New-ItemProperty -Path HKLM:\SYSTEM\CurrentControlSet\Control\Lsa\Credssp\PolicyDefaults\AllowFreshCredentialsWhenNTLMOnlyDomain -Name Hyper-V -PropertyType String -Value &quot;Microsoft Virtual Console Service/*&quot; -Force
New-ItemProperty -Path HKLM:\SYSTEM\CurrentControlSet\Control\Lsa\Credssp\PolicyDefaults\AllowSavedCredentials -Name Hyper-V -PropertyType String -Value &quot;Microsoft Virtual Console Service/*&quot; -Force
New-ItemProperty -Path HKLM:\SYSTEM\CurrentControlSet\Control\Lsa\Credssp\PolicyDefaults\AllowSavedCredentialsDomain -Name Hyper-V -PropertyType String -Value &quot;Microsoft Virtual Console Service/*&quot; -Force
New-ItemProperty -Path HKLM:\SYSTEM\CurrentControlSet\Control\Lsa\Credssp\PolicyDefaults\AllowSavedCredentialsWhenNTLMOnly -Name Hyper-V -PropertyType String -Value &quot;Microsoft Virtual Console Service/*&quot; -Force
</pre>
<p>One other thing that I had to do in order to get this to work was to add my account into the local Hyper-V Administrators group on my Hyper-V host (even though my account was already a local administrator).  Now when you connect to a VM and you are prompted for credentials, use your credentials for the Hyper-V host for the initial prompt.  These credentials can also be saved on the RDCMan Server Properties under the Logon Credentials tab.  Once connected, that will bring you to the logon screen of the VM where the credentials for the VM are entered.</p>
<p>More information about the CredSSP policy issue, as well as alternate configurations (i.e. GPO), can be found in the following knowledge base article:</p>
<p><a href="http://support.microsoft.com/kb/954357" target="_blank">When I use the Virtual Machine Connection tool to connect to a virtual machine on a Windows Server 2008 Hyper-V-based computer I receive an error message: &#8220;A connection will not be made because credentials may not be sent to the remote computer&#8221;</a></p>
<p>Originally posted on <a href="/">http://miketerrill.net/</a></p>
