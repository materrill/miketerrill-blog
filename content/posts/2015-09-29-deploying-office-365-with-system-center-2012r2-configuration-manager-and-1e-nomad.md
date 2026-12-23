---
title: "Deploying Office 365 with System Center 2012/R2 Configuration Manager and 1E Nomad"
date: "2015-09-29T00:30:06-07:00"
lastmod: "2015-09-28T21:29:00-07:00"
url: "/2015/09/29/deploying-office-365-with-system-center-2012r2-configuration-manager-and-1e-nomad/"
slug: "deploying-office-365-with-system-center-2012r2-configuration-manager-and-1e-nomad"
wp_id: 260
categories: ["1E", "ConfigMgr"]
tags: ["1E", "ConfigMgr", "Nomad", "O365", "Office 365"]
description: "1 Overview Microsoft Office 365 introduces a new way to deploy and update Office 365 using Click-to-Run technology. Office 365 is typically installed using the Office 365 portal. However, this presents several..."
comments: true
---

<p><a href="/wp-content/uploads/2015/04/brandlogooffice365.png"><img loading="lazy" style="background-image:none;padding-top:0;padding-left:0;display:inline;padding-right:0;border:0;" title="BrandLogoOffice365" src="/wp-content/uploads/2015/04/brandlogooffice365_thumb.png" alt="BrandLogoOffice365" width="144" height="37" border="0" /></a></p>
<h3><a name="_Toc417831521"></a>1 Overview</h3>
<p>Microsoft Office 365 introduces a new way to deploy and update Office 365 using Click-to-Run technology. Office 365 is typically installed using the Office 365 portal. However, this presents several challenges in a managed environment. The first challenge is that users must be local administrators on their computers in order to install Office from the Office 365 portal. Hopefully in a well-managed environment, end users do not have local administrator rights, but that is a topic for another time. The second challenge is that the install binaries come from the Office Content Distribution Network (CDN). In other words, the necessary files are streamed down from the Internet to the user’s computer. This also presents a challenge in corporate environments where Internet network connections and Wide Area Network links are already bandwidth constrained. Lastly, Office 365 does not integrate with System Center 2012/R2 Configuration Manager Software Updates (or Windows Update), and instead use the Office CDN for updating and patching Office 365 installations.</p>
<p>Fortunately the Office 365 Team has released the Office Deployment Tool which aides in deploying and updating Office 365 installations from on-premises locations. This document will outline one method on how the Office Deployment Tool can be used to deploy Office 365 with System Center 2012/R2 Configuration and <a href="http://www.1e.com/nomad-windows-software-deployment/">1E Nomad</a> and leverage the bandwidth efficiencies and peer to peer capabilities from <a href="http://www.1e.com/nomad-windows-software-deployment/">1E Nomad</a>.</p>
<p>Disclaimer:</p>
<p>Your use of these example scripts is at your sole risk. This information is provided &#8220;as-is&#8221;, without any warranty, whether express or implied, of accuracy, completeness, fitness for a particular purpose, title or non-infringement. I shall not be liable for any damages you may sustain by using these examples, whether direct, indirect, special, incidental or consequential.</p>
<h3><a name="_Toc417831522"></a>2 Getting Started</h3>
<p>The first thing that is required is the Office Deployment Tool. This is available <a href="http://www.microsoft.com/en-us/download/details.aspx?id=36778">here</a> on the Microsoft Download Center or simply search for “Office Deployment Tool Download” using your favorite search engine (Note: there is a new version of the tool for the Office 2016 release). After downloading the exe, run it, accept the license agreement and click continue.</p>
<p><a href="/wp-content/uploads/2015/04/001-o365.jpg"><img loading="lazy" style="background-image:none;padding-top:0;padding-left:0;display:inline;padding-right:0;border:0;" title="001 O365" src="/wp-content/uploads/2015/04/001-o365_thumb.jpg" alt="001 O365" width="244" height="155" border="0" /></a></p>
<p>Create a folder called Office 365 in a preferred location, for this example we will use \Downloads\Office 365.</p>
<p><a href="/wp-content/uploads/2015/04/002-o365.jpg"><img loading="lazy" style="background-image:none;padding-top:0;padding-left:0;display:inline;padding-right:0;border:0;" title="002 O365" src="/wp-content/uploads/2015/04/002-o365_thumb.jpg" alt="002 O365" width="244" height="239" border="0" /></a></p>
<p>After running, it should display a “Files extracted successfully.” message. If not, make sure you have proper access to the target directory.</p>
<p><a href="/wp-content/uploads/2015/04/003-o365.jpg"><img loading="lazy" style="background-image:none;padding-top:0;padding-left:0;display:inline;padding-right:0;border:0;" title="003 O365" src="/wp-content/uploads/2015/04/003-o365_thumb.jpg" alt="003 O365" width="244" height="87" border="0" /></a></p>
<p>The target directory should contain two files – a sample configuration.xml and setup.exe.</p>
<p><a href="/wp-content/uploads/2015/04/004-o365.jpg"><img loading="lazy" style="background-image:none;padding-top:0;padding-left:0;display:inline;padding-right:0;border:0;" title="004 O365" src="/wp-content/uploads/2015/04/004-o365_thumb.jpg" alt="004 O365" width="244" height="80" border="0" /></a></p>
<p>Make a copy of the configuration.xml file and call it download.xml. Edit the file so that it contains the following contents (be careful of word wrap):</p>
<pre class="brush: powershell; notranslate">

&lt;Configuration&gt;
&lt;Add SourcePath=&quot;\\CM12PS1.contoso.com\ContentSource\Packages\Microsoft\Office 365 x86&quot; OfficeClientEdition=&quot;32&quot; &gt;
&lt;Product ID=&quot;O365ProPlusRetail&quot;&gt;
&lt;Language ID=&quot;en-us&quot; /&gt;
&lt;/Product&gt;
&lt;Product ID=&quot;VisioProRetail&quot;&gt;
&lt;Language ID=&quot;en-us&quot; /&gt;
&lt;/Product&gt;
&lt;/Add&gt;
&lt;/Configuration&gt;

</pre>
<p>This will download the source files for the 32-bit version of Office Professional Plus and also the 32-bit version of Visio Professional. Adjust the products accordingly, downloading all of the Office Products that are used in your environment. If there are users that do not use some products (like Visio Professional), then multiple deployment configuration files can be created. For more information on the various options, please refer to the <a href="https://technet.microsoft.com/en-us/library/jj219426.aspx">Reference for Click-to-Run configuration.xml file</a>.</p>
<p>For the SourcePath, enter the location of your Configuration Manager package repository.</p>
<h3><a name="_Toc417831523"></a>3 Setup the Office 365 Source Files</h3>
<p>Open a command prompt and navigate to the directory containing the Office Deployment Tool (for my example this is C:\Users\Administrator.CONTOSO\Downloads\Office 365). Run setup.exe using the following command line:</p>
<p>Setup.exe /download download.xml</p>
<p><a href="/wp-content/uploads/2015/04/005-o365.jpg"><img loading="lazy" style="background-image:none;padding-top:0;padding-left:0;display:inline;padding-right:0;border:0;" title="005 O365" src="/wp-content/uploads/2015/04/005-o365_thumb.jpg" alt="005 O365" width="244" height="126" border="0" /></a></p>
<p>This could take a few minutes depending on the speed of your Internet connection. The above configuration downloads about 1.08 GB of source files. The following directory structure will look like the following (the screen shot is from the April 2015 release and the version changes monthly):</p>
<p><a href="/wp-content/uploads/2015/04/006-o365.jpg"><img loading="lazy" style="background-image:none;padding-top:0;padding-left:0;display:inline;padding-right:0;border:0;" title="006 O365" src="/wp-content/uploads/2015/04/006-o365_thumb.jpg" alt="006 O365" width="213" height="213" border="0" /></a></p>
<p>Copy setup.exe (from the Downloads\Office 365 directory) to the Office 365 x86 folder.</p>
<p>Create a file called Install.xml in the Office 365 x86 folder with the following contents (be careful of word wrap):</p>
<pre class="brush: powershell; notranslate">

&lt;Configuration&gt;
&lt;Add SourcePath=&quot;C:\Preload\Office365&quot; OfficeClientEdition=&quot;32&quot; &gt;
&lt;Product ID=&quot;O365ProPlusRetail&quot;&gt;
&lt;Language ID=&quot;en-us&quot; /&gt;
&lt;/Product&gt;
&lt;Product ID=&quot;VisioProRetail&quot;&gt;
&lt;Language ID=&quot;en-us&quot; /&gt;
&lt;/Product&gt;
&lt;/Add&gt;
&lt;Updates Enabled=&quot;TRUE&quot; UpdatePath=&quot;C:\Preload\Office365&quot; /&gt;
&lt;Display Level=&quot;None&quot; AcceptEULA=&quot;TRUE&quot; /&gt;
&lt;Logging Level=&quot;Standard&quot; Path=&quot;%temp%&quot; /&gt;
&lt;Property Name=&quot;AUTOACTIVATE&quot; Value=&quot;1&quot; /&gt;
&lt;/Configuration&gt;

</pre>
<p>This will point both the SourePath and the UpdatePath to a local path called C:\Preload\Office365 on the user’s computer. It will install Office 365 from this location and it will also update from this location. The UpdatePath could be defined as an internal share, however, you would lose the intelligent bandwidth and peer to peer capabilities that Nomad provides when deploying updates.</p>
<p>The above configuration file will install the following components:<br />
Access 2013<br />
Excel 2013<br />
InfoPath Designer 2013<br />
InfoPath Filler 2013<br />
OneDrive for Business 2013<br />
OneNote2013<br />
Outlook 2013<br />
PowerPoint 2013<br />
Publisher 2013<br />
Send to OneNote 2013<br />
Skype for Business 2015<br />
Visio 2013<br />
Word 2013<br />
Office 2013 Tools</p>
<p>Chances are not all components will be installed in your environment, so for more information on the various options, please refer to the <a href="https://technet.microsoft.com/en-us/library/jj219426.aspx">Reference for Click-to-Run configuration.xml file</a>. You can even create multiple configuration files (and corresponding CM Programs as seen below) all within the same package.</p>
<p>Next, create a file called Install.bat (yes I know &#8211; a bat file, right?  But you would be surprised how many companies have not switched to PowerShell yet) in the Office 365 x86 folder with the following contents (be careful of word wrap):</p>
<pre class="brush: powershell; notranslate">

@ECHO OFF
REM Install.bat
REM Version 1
REM 4/25/2015

IF EXIST C:\Preload GOTO MDO365

MD C:\Preload

:MDO365

IF EXIST C:\Preload\Office365 GOTO CLEANUP

MD C:\Preload\Office365

:CLEANUP

IF EXIST C:\Preload\Office365\Office (

RD /S /Q C:\Preload\Office365\Office

)

DEL /F /Q C:\Preload\Office365\*.*

SET SOURCEDIR=%~dp0

SET O365CACHE=C:\Preload\Office365\

XCOPY *. %O365CACHE% /T /E

SETLOCAL ENABLEDELAYEDEXPANSION

for /R %~dp0 %%G IN (*.*) do (

SET SOURCE=%%G

SET DEST=!SOURCE:%SOURCEDIR%=%O365CACHE%!

fsutil hardlink create !DEST! !SOURCE!

)

ENDLOCAL

REM Delete Install.bat from the Preload\Office365 directory

DEL /F /Q C:\Preload\Office365\Install.bat

IF &quot;%1&quot;==&quot;/pre-cache&quot; GOTO END

%O365CACHE%Setup.exe /configure %O365CACHE%install.xml

:END

</pre>
<p>Since we are installing and upgrading Office 365 from the local disk, we create a set directory that will be used throughout the process. This is done because the directory in the CCM Cache will be a random character and the configuration file needs a set path. The contents will be hard linked from the CCM Cache to the C:\Preload\Office365 directory in order to minimize required disk space (it is already hard linked from the Nomad cache in to the CCM Cache). Effectively, the contents are only on the disk once with three pointers.</p>
<p>Since the files change between updates, the Office 365 cache location is cleared of any previous files and then new hard links are created with the new files. This keeps the Office 365 cache from growing and taking up unnecessary disk space. Since the script is creating hard links, the process takes a split second.</p>
<p>The contents of the Office 365 x86 directory should now look like the following:</p>
<p><a href="/wp-content/uploads/2015/04/007-o365.jpg"><img loading="lazy" style="background-image:none;padding-top:0;padding-left:0;display:inline;padding-right:0;border:0;" title="007 O365" src="/wp-content/uploads/2015/04/007-o365_thumb.jpg" alt="007 O365" width="244" height="78" border="0" /></a></p>
<h3><a name="_Toc417831524"></a>4 Create the Office 365 Package in CM</h3>
<p>In the Configuration Manager Console, create a new Package in the Software Library.</p>
<p><a href="/wp-content/uploads/2015/04/008-o365.jpg"><img loading="lazy" style="background-image:none;padding-top:0;padding-left:0;display:inline;padding-right:0;border:0;" title="008 O365" src="/wp-content/uploads/2015/04/008-o365_thumb.jpg" alt="008 O365" width="244" height="224" border="0" /></a></p>
<p>Populate the following package information using the same source folder as above:</p>
<p><a href="/wp-content/uploads/2015/04/009-o365.jpg"><img loading="lazy" style="background-image:none;padding-top:0;padding-left:0;display:inline;padding-right:0;border:0;" title="009 O365" src="/wp-content/uploads/2015/04/009-o365_thumb.jpg" alt="009 O365" width="244" height="206" border="0" /></a></p>
<p>Choose Standard program as the program type:</p>
<p><a href="/wp-content/uploads/2015/04/010-o365.jpg"><img loading="lazy" style="background-image:none;padding-top:0;padding-left:0;display:inline;padding-right:0;border:0;" title="010 O365" src="/wp-content/uploads/2015/04/010-o365_thumb.jpg" alt="010 O365" width="244" height="206" border="0" /></a></p>
<p>Populated the following information about the standard program:</p>
<p><a href="/wp-content/uploads/2015/04/011-o365.jpg"><img loading="lazy" style="background-image:none;padding-top:0;padding-left:0;display:inline;padding-right:0;border:0;" title="011 O365" src="/wp-content/uploads/2015/04/011-o365_thumb.jpg" alt="011 O365" width="244" height="206" border="0" /></a></p>
<p>Enter the corresponding requirements:</p>
<p><a href="/wp-content/uploads/2015/04/012-o365.jpg"><img loading="lazy" style="background-image:none;padding-top:0;padding-left:0;display:inline;padding-right:0;border:0;" title="012 O365" src="/wp-content/uploads/2015/04/012-o365_thumb.jpg" alt="012 O365" width="244" height="206" border="0" /></a></p>
<p>On the Nomad Settings page, enable Nomad and set the desired Cache Priority:</p>
<p><a href="/wp-content/uploads/2015/04/013-o365.jpg"><img loading="lazy" style="background-image:none;padding-top:0;padding-left:0;display:inline;padding-right:0;border:0;" title="013 O365" src="/wp-content/uploads/2015/04/013-o365_thumb.jpg" alt="013 O365" width="244" height="206" border="0" /></a></p>
<p>Confirm the information on the summary screen:</p>
<p><a href="/wp-content/uploads/2015/04/014-o365.jpg"><img loading="lazy" style="background-image:none;padding-top:0;padding-left:0;display:inline;padding-right:0;border:0;" title="014 O365" src="/wp-content/uploads/2015/04/014-o365_thumb.jpg" alt="014 O365" width="244" height="206" border="0" /></a></p>
<p>Confirm the successful creation and click Close:</p>
<p><a href="/wp-content/uploads/2015/04/015-o365.jpg"><img loading="lazy" style="background-image:none;padding-top:0;padding-left:0;display:inline;padding-right:0;border:0;" title="015 O365" src="/wp-content/uploads/2015/04/015-o365_thumb.jpg" alt="015 O365" width="244" height="206" border="0" /></a></p>
<p>Back in the console under Packages, right-click on the Office 365 package and select Create Program:</p>
<p><a href="/wp-content/uploads/2015/04/016-o365.jpg"><img loading="lazy" style="background-image:none;padding-top:0;padding-left:0;display:inline;padding-right:0;border:0;" title="016 O365" src="/wp-content/uploads/2015/04/016-o365_thumb.jpg" alt="016 O365" width="244" height="81" border="0" /></a></p>
<p>Select Standard program:</p>
<p><a href="/wp-content/uploads/2015/04/017-o365.jpg"><img loading="lazy" style="background-image:none;padding-top:0;padding-left:0;display:inline;padding-right:0;border:0;" title="017 O365" src="/wp-content/uploads/2015/04/017-o365_thumb.jpg" alt="017 O365" width="244" height="207" border="0" /></a></p>
<p>For the program name use Update Office 365 Cache with the command line: Install.bat /pre-cache:</p>
<p><a href="/wp-content/uploads/2015/04/018-o365.jpg"><img loading="lazy" style="background-image:none;padding-top:0;padding-left:0;display:inline;padding-right:0;border:0;" title="018 O365" src="/wp-content/uploads/2015/04/018-o365_thumb.jpg" alt="018 O365" width="244" height="207" border="0" /></a></p>
<p>Use 1 GB for the estimated disk space and the same platform requirements as before:</p>
<p><a href="/wp-content/uploads/2015/04/019-o365.jpg"><img loading="lazy" style="background-image:none;padding-top:0;padding-left:0;display:inline;padding-right:0;border:0;" title="019 O365" src="/wp-content/uploads/2015/04/019-o365_thumb.jpg" alt="019 O365" width="244" height="207" border="0" /></a></p>
<p>Confirm the information on the summary screen:</p>
<p><a href="/wp-content/uploads/2015/04/020-o365.jpg"><img loading="lazy" style="background-image:none;padding-top:0;padding-left:0;display:inline;padding-right:0;border:0;" title="020 O365" src="/wp-content/uploads/2015/04/020-o365_thumb.jpg" alt="020 O365" width="244" height="207" border="0" /></a></p>
<p>Confirm the successful creation and click Close:</p>
<p><a href="/wp-content/uploads/2015/04/021-o365.jpg"><img loading="lazy" style="background-image:none;padding-top:0;padding-left:0;display:inline;padding-right:0;border:0;" title="021 O365" src="/wp-content/uploads/2015/04/021-o365_thumb.jpg" alt="021 O365" width="244" height="207" border="0" /></a></p>
<h3><a name="_Toc417831525"></a>5 Distribute the Package to the DP(s)</h3>
<p>Back in the console under Packages, right-click on the Office 365 package, select Distribute Content:</p>
<p><a href="/wp-content/uploads/2015/04/022-o365.jpg"><img loading="lazy" style="background-image:none;padding-top:0;padding-left:0;display:inline;padding-right:0;border:0;" title="022 O365" src="/wp-content/uploads/2015/04/022-o365_thumb.jpg" alt="022 O365" width="244" height="159" border="0" /></a></p>
<p>Review the selected content and click Next:</p>
<p><a href="/wp-content/uploads/2015/04/023-o365.jpg"><img loading="lazy" style="background-image:none;padding-top:0;padding-left:0;display:inline;padding-right:0;border:0;" title="023 O365" src="/wp-content/uploads/2015/04/023-o365_thumb.jpg" alt="023 O365" width="244" height="207" border="0" /></a></p>
<p>Select the correct Distribution Points or Distribution Point Group:</p>
<p><a href="/wp-content/uploads/2015/04/024-o365.jpg"><img loading="lazy" style="background-image:none;padding-top:0;padding-left:0;display:inline;padding-right:0;border:0;" title="024 O365" src="/wp-content/uploads/2015/04/024-o365_thumb.jpg" alt="024 O365" width="244" height="207" border="0" /></a></p>
<p>On the summary page confirm the settings and click Next:</p>
<p><a href="/wp-content/uploads/2015/04/025-o365.jpg"><img loading="lazy" style="background-image:none;padding-top:0;padding-left:0;display:inline;padding-right:0;border:0;" title="025 O365" src="/wp-content/uploads/2015/04/025-o365_thumb.jpg" alt="025 O365" width="244" height="207" border="0" /></a></p>
<p>On the completion page, confirm success and click Close:</p>
<p><a href="/wp-content/uploads/2015/04/026-o365.jpg"><img loading="lazy" style="background-image:none;padding-top:0;padding-left:0;display:inline;padding-right:0;border:0;" title="026 O365" src="/wp-content/uploads/2015/04/026-o365_thumb.jpg" alt="026 O365" width="244" height="207" border="0" /></a></p>
<h3><a name="_Toc417831526"></a>6 Create the Office 365 Collection</h3>
<p>Create the collection that will be used to deploy Office 365 and also update the local Office 365 cache. Depending on your preference and deployment strategy, two collections can be created instead of one. One can be for the initial deployment and the other can be for updating the Office 365 cache on a monthly, quarterly or as needed basis. For this purposes of this document, we will keep it simple and only create one collection.</p>
<p>In the CM console under Device Collections, right-click and select Create Device Collection:</p>
<p><a href="/wp-content/uploads/2015/04/027-o365.jpg"><img loading="lazy" style="background-image:none;padding-top:0;padding-left:0;display:inline;padding-right:0;border:0;" title="027 O365" src="/wp-content/uploads/2015/04/027-o365_thumb.jpg" alt="027 O365" width="244" height="142" border="0" /></a></p>
<p>Give the collection the name Office 365 and select a corresponding limiting collection:</p>
<p><a href="/wp-content/uploads/2015/04/028-o365.jpg"><img loading="lazy" style="background-image:none;padding-top:0;padding-left:0;display:inline;padding-right:0;border:0;" title="028 O365" src="/wp-content/uploads/2015/04/028-o365_thumb.jpg" alt="028 O365" width="244" height="223" border="0" /></a></p>
<p>Add a couple of test systems to the Office 365 collection that is being created:</p>
<p><a href="/wp-content/uploads/2015/04/029-o365.jpg"><img loading="lazy" style="background-image:none;padding-top:0;padding-left:0;display:inline;padding-right:0;border:0;" title="029 O365" src="/wp-content/uploads/2015/04/029-o365_thumb.jpg" alt="029 O365" width="244" height="223" border="0" /></a></p>
<p>Confirm the settings on the summary page:</p>
<p><a href="/wp-content/uploads/2015/04/030-o365.jpg"><img loading="lazy" style="background-image:none;padding-top:0;padding-left:0;display:inline;padding-right:0;border:0;" title="030 O365" src="/wp-content/uploads/2015/04/030-o365_thumb.jpg" alt="030 O365" width="244" height="223" border="0" /></a></p>
<p>On the completion page, confirm the successful completion and click Close:</p>
<p><a href="/wp-content/uploads/2015/04/031-o365.jpg"><img loading="lazy" style="background-image:none;padding-top:0;padding-left:0;display:inline;padding-right:0;border:0;" title="031 O365" src="/wp-content/uploads/2015/04/031-o365_thumb.jpg" alt="031 O365" width="244" height="223" border="0" /></a></p>
<h3><a name="_Toc417831527"></a>7 Create the Office 365 Installation Deployment</h3>
<p>Now create the Deployment that will install Office 365 on systems that are in the collection that was just created in the previous step. In the console under Packages, right-click and select Deploy.</p>
<p><a href="/wp-content/uploads/2015/04/032-o365.jpg"><img loading="lazy" style="background-image:none;padding-top:0;padding-left:0;display:inline;padding-right:0;border:0;" title="032 O365" src="/wp-content/uploads/2015/04/032-o365_thumb.jpg" alt="032 O365" width="244" height="159" border="0" /></a></p>
<p>Select Install Office 365 for the software and Office 365 for the collection:</p>
<p><a href="/wp-content/uploads/2015/04/033-o365.jpg"><img loading="lazy" style="background-image:none;padding-top:0;padding-left:0;display:inline;padding-right:0;border:0;" title="033 O365" src="/wp-content/uploads/2015/04/033-o365_thumb.jpg" alt="033 O365" width="244" height="204" border="0" /></a></p>
<p>Verify that the content is on the required Distribution Points/Groups:</p>
<p><a href="/wp-content/uploads/2015/04/034-o365.jpg"><img loading="lazy" style="background-image:none;padding-top:0;padding-left:0;display:inline;padding-right:0;border:0;" title="034 O365" src="/wp-content/uploads/2015/04/034-o365_thumb.jpg" alt="034 O365" width="244" height="204" border="0" /></a></p>
<p>On the Deployment Settings page, leave the Purpose set to Required for an unattended installation:</p>
<p><a href="/wp-content/uploads/2015/04/035-o365.jpg"><img loading="lazy" style="background-image:none;padding-top:0;padding-left:0;display:inline;padding-right:0;border:0;" title="035 O365" src="/wp-content/uploads/2015/04/035-o365_thumb.jpg" alt="035 O365" width="244" height="204" border="0" /></a></p>
<p>Set the schedule and rerun behavior:</p>
<p><a href="/wp-content/uploads/2015/04/036-o365.jpg"><img loading="lazy" style="background-image:none;padding-top:0;padding-left:0;display:inline;padding-right:0;border:0;" title="036 O365" src="/wp-content/uploads/2015/04/036-o365_thumb.jpg" alt="036 O365" width="244" height="204" border="0" /></a></p>
<p>Click Next on the User Experience:</p>
<p><a href="/wp-content/uploads/2015/04/037-o365.jpg"><img loading="lazy" style="background-image:none;padding-top:0;padding-left:0;display:inline;padding-right:0;border:0;" title="037 O365" src="/wp-content/uploads/2015/04/037-o365_thumb.jpg" alt="037 O365" width="244" height="204" border="0" /></a></p>
<p>On the Distribution Points page, since we are using Nomad we can safely select Download content from distribution point and run locally for slow and unreliable network boundaries (which also includes undefined network boundaries). That is another benefit of Nomad is the fact that you do not need to ever worry about managing boundaries in order for it to work (unlike other solutions). In addition, enabled Allow clients to use a fallback source location for content (since with Nomad, you probably only have a couple of Distribution Points in the datacenter).</p>
<p><a href="/wp-content/uploads/2015/04/038-o365.jpg"><img loading="lazy" style="background-image:none;padding-top:0;padding-left:0;display:inline;padding-right:0;border:0;" title="038 O365" src="/wp-content/uploads/2015/04/038-o365_thumb.jpg" alt="038 O365" width="244" height="204" border="0" /></a></p>
<p>On the Summary page, verify the settings and click Next:</p>
<p><a href="/wp-content/uploads/2015/04/039-o365.jpg"><img loading="lazy" style="background-image:none;padding-top:0;padding-left:0;display:inline;padding-right:0;border:0;" title="039 O365" src="/wp-content/uploads/2015/04/039-o365_thumb.jpg" alt="039 O365" width="244" height="204" border="0" /></a></p>
<p>Verify that the Deploy Software Wizard completed successfully:</p>
<p><a href="/wp-content/uploads/2015/04/040-o365.jpg"><img loading="lazy" style="background-image:none;padding-top:0;padding-left:0;display:inline;padding-right:0;border:0;" title="040 O365" src="/wp-content/uploads/2015/04/040-o365_thumb.jpg" alt="040 O365" width="244" height="204" border="0" /></a></p>
<h3><a name="_Toc417831528"></a>8 Verify Installation</h3>
<p>Logging onto PC01, we see using the Nomad Branch GUI that it is the master and is downloading the package from the CM Distribution Point:</p>
<p><a href="/wp-content/uploads/2015/04/041-o365.jpg"><img loading="lazy" style="background-image:none;padding-top:0;padding-left:0;display:inline;padding-right:0;border:0;" title="041 O365" src="/wp-content/uploads/2015/04/041-o365_thumb.jpg" alt="041 O365" width="244" height="140" border="0" /></a></p>
<p>Whereas on PC02, it is pulling the Office 365 package from PC01 (notice the mode – SMB from Peer):</p>
<p><a href="/wp-content/uploads/2015/04/042-o365.jpg"><img loading="lazy" style="background-image:none;padding-top:0;padding-left:0;display:inline;padding-right:0;border:0;" title="042 O365" src="/wp-content/uploads/2015/04/042-o365_thumb.jpg" alt="042 O365" width="244" height="140" border="0" /></a></p>
<p>Back in the CM console, we see that both installed successfully:</p>
<p><a href="/wp-content/uploads/2015/04/043-o365.jpg"><img loading="lazy" style="background-image:none;padding-top:0;padding-left:0;display:inline;padding-right:0;border:0;" title="043 O365" src="/wp-content/uploads/2015/04/043-o365_thumb.jpg" alt="043 O365" width="244" height="144" border="0" /></a></p>
<p>Using fsutil, you can see that the files are only on the disk once and have multiple pointers (i.e. hard links). One points to the Nomad cache, one to the CM Cache and the last one to the Preload\Office365 directory:</p>
<p><a href="/wp-content/uploads/2015/04/044-o365.jpg"><img loading="lazy" style="background-image:none;padding-top:0;padding-left:0;display:inline;padding-right:0;border:0;" title="044 O365" src="/wp-content/uploads/2015/04/044-o365_thumb.jpg" alt="044 O365" width="244" height="125" border="0" /></a></p>
<h3><a name="_Toc417831529"></a>9 Create the Update Office 365 Cache Deployment</h3>
<p>Now it is time to create the Update Office 365 Cache Deployment. Office 365 is updated on the second Tuesday of the month with updates and/or security patches. The process is combined, so there is currently no way to split out just the security updates. The version is displayed on the Account page of anyone of the Office applications. This is from the April 2015 release (version 15.0.4711.1002, which is the same as a subdirectory in our Office 365 package as seen above):</p>
<p><a href="/wp-content/uploads/2015/04/045-o365.jpg"><img loading="lazy" style="background-image:none;padding-top:0;padding-left:0;display:inline;padding-right:0;border:0;" title="045 O365" src="/wp-content/uploads/2015/04/045-o365_thumb.jpg" alt="045 O365" width="244" height="204" border="0" /></a></p>
<p>The following knowledge base article lists all of the Office 365 updates: <a href="https://support.microsoft.com/en-us/gp/office-2013-365-update">https://support.microsoft.com/en-us/gp/office-2013-365-update</a></p>
<p>The Office 365 package can be updated monthly, every other month, or quarterly depending on your company’s patching frequency. Keep in mind that each of the files change in the monthly download, so the majority of the files will need to be cached. Also, it is probably best to test them out on a pilot group prior to releasing them to the entire enterprise. This discussion goes beyond the subject of this article, but there is a version property that can be used in the configuration file.</p>
<p>In the CM Console under Packages, right-click on the Office 365 package and select Deploy:</p>
<p><a href="/wp-content/uploads/2015/04/032-o3651.jpg"><img loading="lazy" style="background-image:none;padding-top:0;padding-left:0;display:inline;padding-right:0;border:0;" title="032 O365" src="/wp-content/uploads/2015/04/032-o365_thumb1.jpg" alt="032 O365" width="244" height="159" border="0" /></a></p>
<p>Select Update Office 365 Cache for the software and Office 365 for the collection:</p>
<p><a href="/wp-content/uploads/2015/04/047-o365.jpg"><img loading="lazy" style="background-image:none;padding-top:0;padding-left:0;display:inline;padding-right:0;border:0;" title="047 O365" src="/wp-content/uploads/2015/04/047-o365_thumb.jpg" alt="047 O365" width="244" height="204" border="0" /></a></p>
<p>Verify that the content is on the required Distribution Points/Groups:</p>
<p><a href="/wp-content/uploads/2015/04/034-o3651.jpg"><img loading="lazy" style="background-image:none;padding-top:0;padding-left:0;display:inline;padding-right:0;border:0;" title="034 O365" src="/wp-content/uploads/2015/04/034-o365_thumb1.jpg" alt="034 O365" width="244" height="204" border="0" /></a></p>
<p>On the Deployment Settings page, leave the Purpose set to Required for an unattended installation:</p>
<p><a href="/wp-content/uploads/2015/04/035-o3651.jpg"><img loading="lazy" style="background-image:none;padding-top:0;padding-left:0;display:inline;padding-right:0;border:0;" title="035 O365" src="/wp-content/uploads/2015/04/035-o365_thumb1.jpg" alt="035 O365" width="244" height="204" border="0" /></a></p>
<p>Set the schedule and rerun behavior. Since this is just updating the Office 365 Cache, this example configures it to run on the third Tuesday of every month and the rerun behavior is set to Always rerun program:</p>
<p><a href="/wp-content/uploads/2015/04/050-o365.jpg"><img loading="lazy" style="background-image:none;padding-top:0;padding-left:0;display:inline;padding-right:0;border:0;" title="050 O365" src="/wp-content/uploads/2015/04/050-o365_thumb.jpg" alt="050 O365" width="244" height="204" border="0" /></a></p>
<p>Click Next on the User Experience:</p>
<p><a href="/wp-content/uploads/2015/04/037-o3651.jpg"><img loading="lazy" style="background-image:none;padding-top:0;padding-left:0;display:inline;padding-right:0;border:0;" title="037 O365" src="/wp-content/uploads/2015/04/037-o365_thumb1.jpg" alt="037 O365" width="244" height="204" border="0" /></a></p>
<p>Just like the Install Office 365 Deployment, on the Distribution Points page, since we are using Nomad we can safely select Download content from distribution point and run locally for slow and unreliable network boundaries (which also includes undefined network boundaries). That is another benefit of Nomad is the fact that you do not need to ever worry about managing boundaries in order for it to work (unlike other solutions). In addition, enabled Allow clients to use a fallback source location for content (since with Nomad, you probably only have a couple of Distribution Points in the datacenter).</p>
<p><a href="/wp-content/uploads/2015/04/038-o3651.jpg"><img loading="lazy" style="background-image:none;padding-top:0;padding-left:0;display:inline;padding-right:0;border:0;" title="038 O365" src="/wp-content/uploads/2015/04/038-o365_thumb1.jpg" alt="038 O365" width="244" height="204" border="0" /></a></p>
<p>On the Summary page, verify the settings and click Next:</p>
<p><a href="/wp-content/uploads/2015/04/053-o365.jpg"><img loading="lazy" style="background-image:none;padding-top:0;padding-left:0;display:inline;padding-right:0;border:0;" title="053 O365" src="/wp-content/uploads/2015/04/053-o365_thumb.jpg" alt="053 O365" width="244" height="204" border="0" /></a></p>
<p>Verify that the Deploy Software Wizard completed successfully:</p>
<p><a href="/wp-content/uploads/2015/04/054-o365.jpg"><img loading="lazy" style="background-image:none;padding-top:0;padding-left:0;display:inline;padding-right:0;border:0;" title="054 O365" src="/wp-content/uploads/2015/04/054-o365_thumb.jpg" alt="054 O365" width="244" height="204" border="0" /></a></p>
<p>Now on the third Tuesday of every month, the clients will update their Office 365 cache with the latest binaries. Office 365 updates are done from a scheduled task on the local system and will be updated accordingly after the next cycle.</p>
<h3><a name="_Toc417831530"></a>10 Summary</h3>
<p>The above process outlines one method for deploying and updating Office 365 in a managed environment by leveraging the current investment in System Center 2012/R2 Configuration Manager and 1E Nomad. This process will overcome the challenges that were mentioned in the beginning of this article. It will allow companies to deploy and update Office 365 without causing negative impact to the corporate WAN links and Internet connections.  It can be used without Nomad, but then you lose the P2P functionality and intelligent bandwidth management when downloading from a DP.  So a word to the wise if you don&#8217;t use Nomad &#8211; be careful!!!!  Or better yet &#8211; head over to <a href="http://www.1e.com" target="_blank">www.1e.com</a>!</p>
<h3><a name="_Toc417831531"></a>11 Reference Links</h3>
<p><a href="http://www.microsoft.com/en-us/download/details.aspx?id=36778">Office Deployment Tool for Click-to-Run</a></p>
<p><a href="https://technet.microsoft.com/en-us/library/jj219423.aspx">Deploy Click-to-Run for Office 365 products by using the Office Deployment Tool</a></p>
<p><a href="https://technet.microsoft.com/en-us/library/dn761709.aspx">Overview of the update process for Office 365 ProPlus</a></p>
<p><a href="http://blogs.technet.com/b/office_resource_kit/archive/2014/01/21/managing-updates-for-office-365-proplus-part-1.aspx">Managing Updates for Office 365 ProPlus – Part 1</a></p>
<p><a href="http://blogs.technet.com/b/office_resource_kit/archive/2014/01/28/managing-updates-for-office-365-proplus-part-2.aspx">Managing Updates for Office 365 ProPlus – Part 2</a></p>
<p><a href="http://www.microsoft.com/en-us/server-cloud/products/system-center-2012-r2-configuration-manager/">System Center 2012 R2 Configuration Manager</a></p>
<p><a href="http://www.1e.com/nomad-windows-software-deployment/">1E Nomad</a></p>
<p>Originally posted on <a href="/">http://miketerrill.net/</a></p>
