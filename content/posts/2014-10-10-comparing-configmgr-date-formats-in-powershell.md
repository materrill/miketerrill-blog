---
title: "Comparing ConfigMgr Date Formats in PowerShell"
date: "2014-10-10T15:45:54-07:00"
lastmod: "2014-10-10T15:48:42-07:00"
url: "/2014/10/10/comparing-configmgr-date-formats-in-powershell/"
slug: "comparing-configmgr-date-formats-in-powershell"
wp_id: 142
categories: ["ConfigMgr", "PowerShell"]
tags: ["ConfigMgr", "PowerShell", "Windows PowerShell"]
description: "If you have worked with ConfigMgr much, you know that uses WMI to stores tons of information. WMI uses the CIM_DATETIME format, which looks like this: yyyymmddHHMMSS.mmmmmmsUUU. In order to work with this in..."
comments: true
---

<p>If you have worked with ConfigMgr much, you know that uses WMI to stores tons of information.  WMI uses the <a href="http://msdn.microsoft.com/en-us/library/aa387237(v=vs.85).aspx" target="_blank">CIM_DATETIME </a>format, which looks like this: <em>yyyymmddHHMMSS.mmmmmmsUUU</em>.  In order to work with this in PowerShell, you need to convert it into something that the Get-Date cmdlet can understand.  Here are two ways that you can accomplish this:</p>
<p>Using the <a href="http://msdn.microsoft.com/en-us/library/system.management.managementdatetimeconverter(v=vs.110).aspx" target="_blank">ManagementDateTimeConverter Class</a>:</p>
<pre class="brush: powershell; notranslate">
get-date (&#x5B;system.management.managementdatetimeconverter]::todatetime('20141004185400.000000+***'))
</pre>
<p>or by using the ConvertToDateTime() method:</p>
<pre class="brush: powershell; notranslate">
(&#x5B;wmi]&quot;&quot;).ConvertToDateTime('20141004185400.000000+***')
</pre>
<p>And here is an example for a required deployment policy comparing the EnforcementDeadline to the current date:</p>
<pre class="brush: powershell; notranslate">
$EnforcementDate = Get-WmiObject -Namespace &quot;root\ccm\Policy\Machine\RequestedConfig&quot; -Class CCM_ApplicationCIAssignment | Where-Object { (($_.AssignmentName -eq 'My Application_Install') -and ($_.EnforcementDeadline -ne $null))}
$DeadlinePast = $EnforcementDate.ConvertToDateTime($y.EnforcementDeadline) -lt (Get-Date)
</pre>
<p>Originally posted on <a href="/">http://miketerrill.net/</a></p>
