---
title: "ConfigMgr and PowerShell ISE (x86)"
date: "2013-10-12T23:04:18+00:00"
lastmod: "2013-10-12T23:05:03+00:00"
url: "/2013/10/12/configmgr-and-powershell-ise-x86/"
slug: "configmgr-and-powershell-ise-x86"
wp_id: 33
categories: ["ConfigMgr", "PowerShell"]
tags: ["ConfigMgr", "PowerShell"]
description: "I typically run the PowerShell ISE (x86) (instead of the PowerShell command prompt) when running commands and writing scripts for ConfigMgr. It provides the flexibility to highlight portions of your script and..."
comments: true
---

<p>I typically run the PowerShell ISE (x86) (instead of the PowerShell command prompt) when running commands and writing scripts for ConfigMgr. It provides the flexibility to highlight portions of your script and execute just that section. You can also echo out the contents of a variable on the command line below at any time to see if it matches up with your expected results &#8211; very handy for troubleshooting.</p>
<p>My friend <a href="http://www.gregramsey.net">Greg Ramsey</a> wrote a great article (<a href="http://gregramsey.net/2012/11/28/configmgr-and-powershell-preparing-your-environment-part-ii">ConfigMgr and PowerShell-Preparing Your Environment &#8211; Part II/</a>) on how to create a shortcut to a script that will automatically load the ConfigMgr module.  If you save your file as Microsoft.PowerShell_profile.ps1 and copy the it into C:\Windows\SysWOW64\WindowsPowerShell\v1.0\, the next time any user on that system runs PowerShell ISE (x86) it will automatically load the ConfigMgr module and set the psdrive to your preferred site.</p>
<p>Remember, this requires PowerShell 3 or later and the ConfigMgr 2012 Admin SP1 (with SP1 CU2 or later for best results) Console in order to work.  Since the ConfigMgr PowerShell module is 32-bit, it needs to be run in 32-bit PowerShell in order to work.</p>
<p>Hopefully you find this trick useful and it gets you using PowerShell with ConfigMgr more often.</p>
