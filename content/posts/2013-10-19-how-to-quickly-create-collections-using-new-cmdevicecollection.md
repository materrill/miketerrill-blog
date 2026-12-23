---
title: "How to quickly create Collections using New-CMDeviceCollection"
date: "2013-10-19T21:13:14-07:00"
lastmod: "2013-10-19T21:13:14-07:00"
url: "/2013/10/19/how-to-quickly-create-collections-using-new-cmdevicecollection/"
slug: "how-to-quickly-create-collections-using-new-cmdevicecollection"
wp_id: 47
categories: ["ConfigMgr", "PowerShell"]
tags: ["ConfigMgr", "Windows PowerShell"]
description: "It is probably not everyday that you need to create a bunch of collections in ConfigMgr, however, you might find yourself setting up a new infrastructure, lab environment or just doing some load and performance..."
comments: true
---

<p>It is probably not everyday that you need to create a bunch of collections in ConfigMgr, however, you might find yourself setting up a new infrastructure, lab environment or just doing some load and performance testing that justifies the need for some automation. Using the technique I demonstrated in my previous post <a href="/2013/10/11/fun-with-powershell-formatting-numbers/" target="_blank">Fun with PowerShell &#8211; Formatting Numbers</a>, we can simply add an extra line inside the for loop to do just that.  By formatting the number of digits and using it as part of the collection name, your collections will have a consistent ordering when viewing them in the console.  Here is a quick example that creates 10 collections and places the formatted number at the end of the collection name:</p>
<pre class="brush: powershell; notranslate">
for ($x=1; $x -le 10; $x++){
#Format the number as two digits in order to maintain a consistent look for collection names, etc.
$a=&quot;{0:D2}&quot; -f $x
New-CMDeviceCollection -Name &quot;TEST_Collection_$a&quot; -LimitingCollectionName &quot;All Systems&quot;
}
</pre>
<p>Depending on your preference, you could also place the number either before the collection name or in the middle of the name.  Just remember to use the backtick (`) as an escape character if using an underscore after your variable.  So, if you wanted to put the number at the beginning of the name, the New-CMDeviceCollection line would look like this:</p>
<pre class="brush: powershell; notranslate">
New-CMDeviceCollection -Name &quot;$a`_TEST_Collection&quot; -LimitingCollectionName &quot;All Systems&quot;
</pre>
<p>When you need to clean up and delete your test collections, use the Remove-CMDeviceCollection command and place the wildcard asterisk in the place of the digits:</p>
<pre class="brush: powershell; notranslate">
Remove-CMDeviceCollection -Name &quot;TEST_Collection_*&quot; -Force
</pre>
<p>Automating collection creation is also a good way to enforce naming standards and keep your console neat and organized.</p>
