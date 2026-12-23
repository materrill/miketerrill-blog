---
title: "ConfigMgr 2012: Always including certain files in your Boot Images"
date: "2014-09-24T17:22:20-07:00"
lastmod: "2014-09-24T17:22:20-07:00"
url: "/2014/09/24/configmgr-2012-always-including-certain-files-in-your-boot-images/"
slug: "configmgr-2012-always-including-certain-files-in-your-boot-images"
wp_id: 104
categories: ["1E", "ConfigMgr", "OSD"]
tags: ["1E", "ConfigMgr", "DEVCONNECTIONS", "OSD"]
description: "Back in the ConfigMgr 2007 days, I wrote a similar blog called ConfigMgr OSD: Always including certain files in your Boot Images -think Trace32. I figured it was time to create a similar one for ConfigMgr 2012 since..."
comments: true
---

<p>Back in the ConfigMgr 2007 days, I wrote a similar blog called <a href="http://blogs.1e.com/2010/07/17/configmgr-osd-always-including-certain-files-in-your-boot-images-think-trace32/" target="_blank">ConfigMgr OSD: Always including certain files in your Boot Images -think Trace32</a>.  I figured it was time to create a similar one for ConfigMgr 2012 since some things have changed.  Even though CMTrace is now included in the boot image by default, there are still a few other utilities that I find useful to inject.  Plus, I do not like the fact that CMTrace is not in the path and you have to locate it in order to launch it (i.e. more typing from a command prompt).  Other things like your company&#8217;s background image is also nice to include as well.</p>
<p>After making the following changes, any time a boot image is generated (regardless of who does it), the files that you want will always be there.  First, on the Primary Site server, locate a file called osdinjection.xml and open it with Notepad (or your favorite editor).  It will be located in the ConfigMgr installation directory\bin\x64.  This file controls which files get injected into the WinPE Boot Images.  There is a section for each platform.  However, the two common platforms are x86 &lt;Architecture imgArch=”i386”&gt; and x64 &lt;Architecture imgArch=”x64”&gt;.  Underneath each of these sections, there will be a section for WPE, WDT and SCCM.  I add my additions under the SCCM section.  So, for including CMTrace in the Windows\System32 directory, you would add the following under the i386-SCCM section:</p>
<pre class="brush: xml; notranslate">
&lt;File name=&quot;CMTrace.exe&quot;&gt;
&lt;LocaleNeeded&gt;false&lt;/LocaleNeeded&gt;
&lt;Source&gt;bin\i386&lt;/Source&gt;
&lt;Destination&gt;Windows\System32&lt;/Destination&gt;
&lt;/File&gt;
</pre>
<p>Make sure to include it before the closing file list tag &lt;/Filelist&gt; and save the file.  Also, it is a good idea to make a backup of this file before editing it just in case something happens to the formatting or a tag accidentally gets deleted.  If the file gets corrupt, then all future Boot Images creations will fail. For the x64 boot image, add the following under the x64-SCCM section:</p>
<pre class="brush: xml; notranslate">
&lt;File name=&quot;CMTrace.exe&quot;&gt;
&lt;LocaleNeeded&gt;false&lt;/LocaleNeeded&gt;
&lt;Source&gt;bin\x64&lt;/Source&gt;
&lt;Destination&gt;Windows\System32&lt;/Destination&gt;
&lt;/File&gt;
</pre>
<p>Since both architectures of CMTrace.exe are already in the source file locations there is nothing else that needs to be done for these files.  Keep in mind for x64 Boot Images; you will need to use x64 executable files since there is not a WOW 32 bit subsystem in WinPE x64.</p>
<p>Let say you want to increase the log size and history from the default for bare metal builds to 5 MB and 5 roll over logs.  Using Notepad, create a file called smsts.ini with the following contents:</p>
<pre class="brush: xml; notranslate">
&#x5B;Logging]
LogMaxSize=5242880
LogMaxHistory=5
</pre>
<p>Save the file in the ConfigMgr installation directory\OSD\bin\i386. Next, we need to update both the i386 and x64 SCCM sections with the following:</p>
<p>Place the following under both the imgArch=&#8221;i386&#8243; and imgArch=&#8221;x64&#8243;, SCCM sections:</p>
<pre class="brush: xml; notranslate">
&lt;File name=&quot;smsts.ini&quot;&gt;
&lt;Destination&gt;Windows&lt;/Destination&gt;
&lt;LocaleNeeded&gt;false&lt;/LocaleNeeded&gt;
&lt;Source&gt;sms\bin\i386&lt;/Source&gt;
&lt;/File&gt;
</pre>
<p>Since the ini file is not platform specific, we can use the same file in both boot images and do not need to create two separate files.</p>
<p>If you always want to include your company’s background image in your boot images, simply rename it to winpe.jpg and copy it (replacing the existing winpe.jpg) into the ConfigMgr installation directory\OSD\bin\i386 directory.  Future upgrades and service packs may over write these files (including osdinjection.xml), so be sure to add it to your upgrade testing check list.</p>
<p>Add any other scripts, tools or utilities to your boot images using the above process (as long as they do not change frequently).  This prevents the need for having a reference package for WinPE stages.  It is best if they are small in size, otherwise your boot images will balloon in size.</p>
<p>Originally posted on <a href="/">http://miketerrill.net/</a></p>
