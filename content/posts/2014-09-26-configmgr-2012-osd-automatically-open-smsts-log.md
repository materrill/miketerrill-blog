---
title: "ConfigMgr 2012 OSD: Automatically Open SMSTS log"
date: "2014-09-26T09:12:58-07:00"
lastmod: "2016-12-19T07:02:27-07:00"
url: "/2014/09/26/configmgr-2012-osd-automatically-open-smsts-log/"
slug: "configmgr-2012-osd-automatically-open-smsts-log"
wp_id: 113
categories: ["1E", "ConfigMgr", "OSD"]
tags: ["1E", "ConfigMgr", "DEVCONNECTIONS", "OSD"]
description: "I was doing an OSD project about 5 years ago when I came up with the idea of automatically opening the smsts.log file using Trace32 (now replaced by CMTrace). I am always up for a challenge to see if something can be..."
comments: true
---

<p>I was doing an OSD project about 5 years ago when I came up with the idea of automatically opening the smsts.log file using Trace32 (now replaced by CMTrace).  I am always up for a challenge to see if something can be done, so I set out to see if I could make it happen.  By automatically opening the smsts.log, I could save a ton of time during the development and testing phase of engineering the task sequence.</p>
<p>Back in the ConfigMgr 2007 days, you would have to hit F8 in order to bring up the command prompt and then hopefully you remembered to put the Trace32 on the boot image for the WinPE phases.  Now in CM12, CMTrace is included in the boot image, however, it is not in the path (see my other post called <a href="/2014/09/24/configmgr-2012-always-including-certain-files-in-your-boot-images/" target="_blank">ConfigMgr 2012: Always including certain files in your Boot Images</a> for a little trick to put CMTrace in the System32 directory so that it is in the path and can be launched from any directory).  After you launch the log viewer for the first time, the first thing it does is ask you if you want to make it the default log viewer before it will continue.  Setting a couple of registry keys ahead of time is all that it takes to prevent this from being displayed.</p>
<p>After that, it is a matter of launching the log viewer and calling smsts.log.  There are two things to consider for this action: 1. Depending on the scenario (i.e. new computer or refresh), you need to know how to launch CMTrace and 2. Depending on the scenario and place in the task sequence, you need to know where the smsts.log is located.  For #1, you can launch CMTrace directly if you are in WinPE or the newly installed OS during State Restore.  If starting from a currently installed OS (i.e. refresh scenario), then you need to use a utility from the MDT Toolkit called ServiceUI.exe in order to make CMTrace visible.  For #2, the smsts.log file starts in different locations based on the scenario and it also moves around during the task sequence.</p>
<p>With that said, let&#8217;s take a look at the steps that need to get inserted into a ConfigMgr R2-MDT client task sequence:</p>
<p><a href="/wp-content/uploads/2014/09/01-osd-debug1.jpg"><img loading="lazy" data-attachment-id="118" data-orig-size="296,225" class="alignnone size-full wp-image-118" src="/wp-content/uploads/2014/09/01-osd-debug1.jpg" alt="01 OSD-Debug" width="296" height="225" sizes="auto, (max-width: 296px) 100vw, 296px" /></a></p>
<p>Each *DEBUG* Group has a condition on the Task Sequence Variable DEBUG (DEBUG equals &#8220;TRUE&#8221;).  This variable can be set on a Collection or System Resource.</p>
<p><strong>Set OS Target Architecture</strong>: this step is used to set the architecture of the OS that is being applied.  For an example, use the value x64 if the new OS being installed is Windows 8.1 Enterprise x64.  This is used later in order to copy the correct architecture version of CMTrace and ServiceUI onto the target OS.</p>
<p><strong>Use Toolkit Package</strong> and <strong>Gather</strong>: This step is used to obtain CMTrace (<em>which needs to be copied into the MDT Toolkit Package</em>) and ServiceUI utilities, and also determine the current architecture under the refresh scenario.</p>
<p><strong>Copy CMTrace</strong>: This step is also used in the refresh scenario and is used to copy the correct architecture version of CMTrace into System32 (which minimizes the number of registry setting steps).</p>
<p><strong>Set Default Log Viewer HKCU</strong>: These three steps set the necessary registry keys in order to prevent CMTrace from prompting to be the default log viewer.  Yes, they could be done via a script with a package or a very long command line, but I kept them split out and in Run Command Line steps for simplicity.</p>
<p><strong>Open SMSTS Log-NEWCOMPUTER</strong>: This step opens the smsts.log in a new computer scenario using the following command: cmd /c &#8220;start x:\Windows\System32\CMTrace.exe x:\Windows\Temp\SMSTSLog\smsts.log&#8221;</p>
<p><strong>Open SMSTS Log-REFRESH</strong>: This step opens the smsts.log in a refresh scenario using the following command: &#8220;%deployroot%\tools\%architecture%\ServiceUI.exe&#8221; -process:tsprogressui.exe -nowait %WINDIR%\System32\CMTrace.exe %_SMSTSLogPath%\smsts.log</p>
<p>Each time the task sequence boots into a new OS, the above registry entries need to be set.  The following screen shots show each of the phases below:</p>
<p>Refresh scenario booting into WinPE:</p>
<p><a href="/wp-content/uploads/2014/09/02-osd-debug1.jpg"><img loading="lazy" data-attachment-id="119" data-orig-size="296,352" class="alignnone size-medium wp-image-119" src="/wp-content/uploads/2014/09/02-osd-debug1.jpg" alt="02 OSD-Debug" width="252" height="300" sizes="auto, (max-width: 252px) 100vw, 252px" /></a></p>
<p>Copying CMTrace and ServiceUI into the new OS and then rebooting into the target OS:</p>
<p><a href="/wp-content/uploads/2014/09/03-osd-debug1.jpg"><img loading="lazy" data-attachment-id="120" data-orig-size="296,305" class="alignnone size-medium wp-image-120" src="/wp-content/uploads/2014/09/03-osd-debug1.jpg" alt="03 OSD-Debug" width="291" height="300" sizes="auto, (max-width: 291px) 100vw, 291px" /></a></p>
<p>Closing CMTrace at the end of the task sequence:</p>
<p><a href="/wp-content/uploads/2014/09/04-osd-debug1.jpg"><img loading="lazy" data-attachment-id="121" data-orig-size="296,225" class="alignnone size-full wp-image-121" src="/wp-content/uploads/2014/09/04-osd-debug1.jpg" alt="04 OSD-Debug" width="296" height="225" sizes="auto, (max-width: 296px) 100vw, 296px" /></a></p>
<p>In summary, here are the steps for getting this up and running in your environment.  This assumes that you already have MDT integrated with ConfigMgr 2012 R2:</p>
<p>1. Add both the x86 and x64 version of CMTrace.exe to your MDT Toolkit Package.  They can be found in ConfigMgr install directory\OSD\bin\i386 and ConfigMgr install directory\OSD\bin\x64.  In the MDT Toolkit Package place the x86 version in .\Tools\x86 and the x64 version in .\Tools\x64.  Be sure to update your Distribution Points after adding the files.</p>
<p>2. Download the <a href="https://1drv.ms/u/s!ApeSspcdSGMlhfJZbu1RTDjmK2v0PQ">Client Task Sequence &#8211; DEBUG.xm</a><a href="http://1drv.ms/1rdXzqW">l </a>and copy it into the SCCM directory where the Microsoft Deployment Toolkit is installed (i.e. C:\Program Files\Microsoft Deployment Toolkit\SCCM).</p>
<p>3. Use the Create MDT Task Sequence action and select Client Task Sequence &#8211; DEBUG in the Choose Template drop down.  Complete the wizard and edit the newly created task sequence.  Select the step Set OS Target Architecture and edit the value to reflect the architecture of the WIM that is being deployed.</p>
<p>4. Create a Deployment and target a Collection.</p>
<p>5. On the targeted Collection, create a variable called DEBUG and set the value to TRUE.  Add some test machines, start a deployment and watch the smsts.log open automatically!</p>
<p>Originally posted on <a href="/">http://miketerrill.net/</a></p>
