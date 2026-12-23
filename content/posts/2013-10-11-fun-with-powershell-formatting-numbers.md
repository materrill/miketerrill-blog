---
title: "Fun with PowerShell – Formatting Numbers"
date: "2013-10-11T16:57:08+00:00"
lastmod: "2013-10-11T17:03:05+00:00"
url: "/2013/10/11/fun-with-powershell-formatting-numbers/"
slug: "fun-with-powershell-formatting-numbers"
wp_id: 5
categories: ["PowerShell"]
tags: ["PowerShell"]
description: "Recently, I had the need to develop a consistent numbering format in order to maintain character length and ordering for collection names in ConfigMgr. The basic idea was to create 31 collections, each that have the..."
comments: true
---

<p>Recently, I had the need to develop a consistent numbering format in order to maintain character length and ordering for collection names in ConfigMgr.  The basic idea was to create 31 collections, each that have the number in the name a keeping all of them to two digits.  So, for the numbers less than ten, adding a leading zero will maintain this two digit format.  Luckily, this is very easy to do inside PowerShell using the .NET formatting methods.</p>
<p>Starting with the number 1, we can format this as 01 using the following command:</p>
<p>&#8220;{0:D2}&#8221; -f 1</p>
<p>Create a quick loop from 1 to 10 and you see that you have a nicely formatted two digit output:</p>
<pre class="brush: powershell; notranslate">

for ($x=1; $x -le 10; $x++){
#Format the number as two digits
&quot;{0:D2}&quot; -f $x
}

</pre>
<p>This can be expanded to the number of digits that are required.  Also, there are other format types as well: C is for currency, P is for percentage and X is for hexadecimal.</p>
