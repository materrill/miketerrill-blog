---
title: "Creating Schedules with New-CMSchedule"
date: "2013-10-15T03:21:12+00:00"
lastmod: "2013-10-15T03:23:23+00:00"
url: "/2013/10/15/creating-schedules-with-new-cmschedule/"
slug: "creating-schedules-with-new-cmschedule"
wp_id: 35
categories: ["ConfigMgr", "PowerShell"]
tags: ["ConfigMgr", "PowerShell"]
description: "If you ever did any schedule creation prior to the two new PowerShell cmdlets (New-CMSchedule and Convert-CMSchedule), then you probably already know how tricky it was working with scheduled tokens and are going to..."
comments: true
---

<p>If you ever did any schedule creation prior to the two new PowerShell cmdlets (New-CMSchedule and Convert-CMSchedule), then you probably already know how tricky it was working with scheduled tokens and are going to welcome these new cmdlets.  In this blog post, I am going to show you how easy it is to use New-CMSchedule to create a weekly recurring schedule.</p>
<p>Schedules are used for many things in ConfigMgr, such as collection evaluation cycles, deployment times and even certain client settings.  For this example, we will create a collection evaluation schedule.  The first thing we need to do is determine what kind of schedule we want to create.  Let&#8217;s select a weekly recurring schedule that runs every Saturday at 9:00 PM.  For simplicity, we will start this on 10/12/2013.  Using the console, the schedule would look like this:</p>
<p><a href="/wp-content/uploads/2013/10/custom-schedule.jpg"><img data-attachment-id="40" data-orig-size="444,356" loading="lazy" class="alignnone size-medium wp-image-40" alt="Custom Schedule" src="/wp-content/uploads/2013/10/custom-schedule.jpg" width="300" height="240" sizes="auto, (max-width: 300px) 100vw, 300px" /></a></p>
<p>From this, we can extract the following information:<br />
Start time: 10/12/2013 9:00 PM<br />
Day of the week: Saturday<br />
Recur every: 1 week</p>
<p>We can easily create this schedule using the following command:</p>
<pre class="brush: powershell; notranslate">
New-CMSchedule -Start &quot;10/12/2013 9:00 PM&quot; -DayOfWeek Saturday -RecurCount 1
</pre>
<p>Assign this schedule to the variable $Schedule so that we can use it to create a new collection:</p>
<pre class="brush: powershell; notranslate">
$Schedule = New-CMSchedule -Start &quot;10/12/2013 9:00 PM&quot; -DayOfWeek Saturday -RecurCount 1
</pre>
<p>Create a new collection called TEST-Collection Schedule using the following command:</p>
<pre class="brush: powershell; notranslate">
New-CMDeviceCollection -Name &quot;TEST-Collection Schedule&quot; -LimitingCollectionName &quot;All Systems&quot; -RefreshSchedule $Schedule -RefreshType Periodic
</pre>
<p>NOTE: There are actually four different refresh types that can be set, however, the current cmdlet only supports three of them. If you want to configure incremental updates and full collection evaluation based on a schedule, you will need to set this directly</p>
<p>If you open the collection properties up using the console, you will notice that you now have a collection called TEST-Collection Schedule and it has a custom refresh schedule like the one pictured above.</p>
<p>This is just one example on how easy it is to create schedules in ConfigMgr using the New-CMSchedule cmdlet.</p>
