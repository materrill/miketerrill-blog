---
title: "How to add computers listed in a text file to a collection"
date: "2013-11-03T07:20:02-07:00"
lastmod: "2013-11-03T07:20:02-07:00"
url: "/2013/11/03/how-to-add-computers-listed-in-a-text-file-to-a-collection/"
slug: "how-to-add-computers-listed-in-a-text-file-to-a-collection"
wp_id: 52
categories: ["ConfigMgr", "PowerShell"]
tags: ["ConfigMgr", "PowerShell"]
description: "Using the new ConfigMgr 2012 PowerShell cmdlets, there are three different ways to add computers to a device collection. Just like in the console, you can add computers via a direct membership rule..."
comments: true
---

<p>Using the new ConfigMgr 2012 PowerShell cmdlets, there are three different ways to add computers to a device collection.  Just like in the console, you can add computers via a direct membership rule (Add-CMDeviceCollectionMembershipRule), a query membership rule (Add-CMDeviceCollectionQueryMembershipRule) and also an include collection membership rule (Add-CMDeviceCollectionIncludeMembershipRule).  In order to use these cmdlets, the collection already needs to be created.  In my previous post <a href="/2013/10/19/how-to-quickly-create-collections-using-new-cmdevicecollection/" target="_blank">How to quickly create Collections using New-CMDeviceCollection</a>, I demonstrated one way of creating device collections based off of a for loop and using each loop as an index number in the collection name.</p>
<p>In this post, since we will be reading a list of computers from a text file, we will use the direct membership rule cmdlet Add-CMDeviceCollectionMembershipRule to add them to the collection.  Using this cmdlet, you can add a device resource object to one or more device collections.  Since collection names are unique in CM 12, it is easiest to reference the collection that you want to add objects to using the -CollectionName parameter.  For the device that we are trying to add, the easiest way is to get the resource ID and use the -ResourceId parameter.  We can get the resource ID of a device called PC01 using the Get-CMDevice cmdlet:</p>
<pre class="brush: powershell; notranslate">
(Get-CMDevice -Name PC01).ResourceID
</pre>
<p>Using the Add-CMDeviceCollectionDirectMembershipRule, we can add PC01 to the collection called Collection_01 with the following command:</p>
<pre class="brush: powershell; notranslate">
Add-CMDeviceCollectionDirectMembershipRule  -CollectionName Collection_01 -ResourceId $(get-cmdevice -Name PC01).ResourceID
</pre>
<p>Now we just need to read the computers in from a text file and add them to our collection. I created a text file called Collection_01.txt in D:\Collections and have added PC01, PC02, PC03 and PC99 (this one is not a valid client in my ConfigMgr lab). We can read these computers into a variable called $computers using the following command:</p>
<pre class="brush: powershell; notranslate">
$computers = Get-Content &quot;D:\Collections\Collection_01.txt&quot;
</pre>
<p>If we add the above commands to the following loop, we can loop through the variable $computers and add each computer to the specified collection:</p>
<pre class="brush: powershell; notranslate">
foreach($computer in $computers) {
   Add-CMDeviceCollectionDirectMembershipRule  -CollectionName Collection_01 -ResourceId $(get-cmdevice -Name $computer).ResourceID
}
</pre>
<p>If the computer name is already defined as a direct membership rule or it is not a valid client, it will produce an error. We can account for these errors by using try/catch functionality built into PowerShell. Inside of the for loop we can add:</p>
<pre class="brush: powershell; notranslate">
foreach($computer in $computers) {
   try {
      Add-CMDeviceCollectionDirectMembershipRule  -CollectionName $collectionname -ResourceId $(get-cmdevice -Name $computer).ResourceID
       }
   catch {
      &quot;Invalid client or direct membership rule may already exist: $computer&quot; | Out-File &quot;D:\Collections\Collection_01_error.log&quot; -Append
       }
}
</pre>
<p>Now, wouldn&#8217;t it be great if we could create the collections based on the file names that contained a list of computers and automatically add the computers to the correct collection? You bet &#8211; the following will do just that. It will look in D:\Collections\ for all text files, create a collection based on the file names (minus the file extension), create direct membership rules for each computer name of the respective collection, and create a log file in the same directory with the collection name of any invalid collections, clients or rules.</p>
<pre class="brush: powershell; notranslate">
#Create Collections and Membership Rules from Text Files
#Author: Mike Terrill
#Set path to collection directory
$collectiondir = &quot;D:\Collections\&quot;

#Pull only .TXT files into array
$filenames = Get-ChildItem $collectiondir* -include *.txt

for ($x=0; $x -lt ($filenames.Length); $x++) {
    $collectionname = $filenames.Name&#x5B;$x].Split(&quot;.&quot;)&#x5B;0]
    $collectionname
    #Add new collection based on the file name
    try {
        New-CMDeviceCollection -Name $collectionname -LimitingCollectionName &quot;All Systems&quot;
        }
    catch {
        &quot;Error creating collection - collection may already exist: $collectionname&quot; | Out-File &quot;$collectiondir\$collectionname`_invalid.log&quot; -Append
        }

    #Read list of computers from the text file
    $computers = Get-Content $filenames&#x5B;$x]
    foreach($computer in $computers) {
        try {
            Add-CMDeviceCollectionDirectMembershipRule  -CollectionName $collectionname -ResourceId $(get-cmdevice -Name $computer).ResourceID
            }
        catch {
            &quot;Invalid client or direct membership rule may already exist: $computer&quot; | Out-File &quot;$collectiondir\$collectionname`_invalid.log&quot; -Append
            }
    }
}
</pre>
<p>As always, be sure to test any scripts or cmdlets in a test environment. Automation can be a great thing if used correctly and a very bad thing if used incorrectly.</p>
<p>Disclaimer:<br />
Your use of these example scripts or cmdlets is at your sole risk. This information is provided &#8220;as-is&#8221;, without any warranty, whether express or implied, of accuracy, completeness, fitness for a particular purpose, title or non-infringement. I shall not be liable for any damages you may sustain by using these examples, whether direct, indirect, special, incidental or consequential.</p>
<p>Originally posted on <a href="/">http://miketerrill.net/</a></p>
