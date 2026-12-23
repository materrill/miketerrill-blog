---
title: "Protecting My Precious MEMCM"
date: "2022-07-05T20:53:37-07:00"
lastmod: "2022-07-06T07:01:27-07:00"
url: "/2022/07/05/protecting-my-precious-memcm/"
slug: "protecting-my-precious-memcm"
wp_id: 1464
categories: ["ConfigMgr", "MEMCM"]
tags: ["CB", "ConfigMgr", "InfoSec", "MEMCM", "MFA", "SCCM", "Security", "Smart Card"]
description: "If you have worked with Microsoft Endpoint Manager Configuration Manager (MEMCM, CM for short and previously known as SCCM) for more than a day, you are probably aware of its immense power that it can yield on any..."
comments: true
---

<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2022/06/gollum.jpg"><img loading="lazy" width="1024" height="448" data-attachment-id="1466" data-orig-size="1187,520" src="/wp-content/uploads/2022/06/gollum.jpg" alt="" class="wp-image-1466" sizes="auto, (max-width: 1024px) 100vw, 1024px" /></a></figure>



<p class="wp-block-paragraph">If you have worked with Microsoft Endpoint Manager Configuration Manager (MEMCM, CM for short and previously known as SCCM) for more than a day, you are probably aware of its immense power that it can yield on any and all of the clients it manages. It has an extremely mature <a rel="noreferrer noopener" href="https://docs.microsoft.com/en-us/mem/configmgr/core/servers/deploy/configure/configure-role-based-administration" target="_blank">Role Based Administration</a> model that allows for very granular control to give only a certain level of access to only those that need it. This can minimize disasters such as deploying an unintended task sequence to the All Systems collection.</p>



<p class="wp-block-paragraph">In larger organizations (and those that take risk seriously), this is hopefully a utilized feature. However, in smaller organizations or those where there are only a few CM admins, this might not be the case and those admins might have Full Administrator rights. Regardless of the model, CM Full Administrator accounts should be protected with the maximum security possible. This means that a separate elevated account should be used for this function and not a day-to-day user account that is also used for email, web browsing, etc. If you are using a day-to-day user account and it has CM Full Administrator access, stop reading now and implement a separate elevated account!</p>



<p class="wp-block-paragraph">In today&#8217;s threat landscape, just a separate elevated account is not good enough. These elevated accounts should also be protected using multi-factor authentication (MFA). The good news is that CM natively supports <a rel="noreferrer noopener" href="https://docs.microsoft.com/en-us/mem/configmgr/core/plan-design/security/plan-for-security#sms-provider-authentication" target="_blank">two different types of MFA</a> &#8211; certificate authentication and <a rel="noreferrer noopener" href="https://docs.microsoft.com/en-us/windows/security/identity-protection/hello-for-business/hello-overview" target="_blank">Windows Hello for Business</a> (which is <a rel="noreferrer noopener" href="https://docs.microsoft.com/en-us/windows/security/identity-protection/hello-for-business/hello-overview#the-difference-between-windows-hello-and-windows-hello-for-business" target="_blank">not to be confused with Windows Hello</a>).</p>



<p class="wp-block-paragraph">In this post, I am going to focus on using certificate authentication using smart cards. If you are thinking &#8220;great, I might as well stop reading now since I don&#8217;t have any access to smart cards&#8221;, don&#8217;t worry as I am going to focus on using virtual smart cards. This is something that anyone with a PKI and TPM will be able to easily configure and implement.</p>



<h2 class="wp-block-heading">Part 1: Creating the Virtual Smart Card Certificates</h2>



<p class="wp-block-paragraph">The first thing we need to do is create a certificate template that can be used with smart cards. Open up the <strong>Certificate Authority</strong> and then right-click on <strong>Certificate Templates</strong> and select <strong>Manage</strong>.</p>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2022/07/image.png"><img loading="lazy" width="752" height="524" data-attachment-id="1499" data-orig-size="752,524" src="/wp-content/uploads/2022/07/image.png" alt="" class="wp-image-1499" sizes="auto, (max-width: 752px) 100vw, 752px" /></a></figure>



<p class="wp-block-paragraph">In the <strong>Certificate Templates Console</strong>, find and right-click on the template called <strong>Smartcard Logon</strong> and select <strong>Duplicate Template</strong>.</p>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2022/07/image-1.png"><img loading="lazy" width="1002" height="764" data-attachment-id="1501" data-orig-size="1002,764" src="/wp-content/uploads/2022/07/image-1.png" alt="" class="wp-image-1501" sizes="auto, (max-width: 1002px) 100vw, 1002px" /></a></figure>



<p class="wp-block-paragraph">On the <strong>Properties of New Template General</strong> tab, give it a display name of <strong>TPM Virtual Smart Card Logon</strong> and select the desired <strong>Validity period</strong> and <strong>Renewal period</strong>.</p>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2022/07/image-2.png"><img loading="lazy" width="400" height="559" data-attachment-id="1503" data-orig-size="400,559" src="/wp-content/uploads/2022/07/image-2.png" alt="" class="wp-image-1503" sizes="auto, (max-width: 400px) 100vw, 400px" /></a></figure>



<p class="wp-block-paragraph">On the <strong>Request Handling</strong> tab, ensure the purpose is set to <strong>Signature and smartcard logon</strong> and under <strong>Do the following when the subject is enrolled and when the private key associated with this certificate is used:</strong> is set to <strong>Prompt the user during enrollment</strong>.</p>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2022/07/image-3.png"><img loading="lazy" width="400" height="559" data-attachment-id="1505" data-orig-size="400,559" src="/wp-content/uploads/2022/07/image-3.png" alt="" class="wp-image-1505" sizes="auto, (max-width: 400px) 100vw, 400px" /></a></figure>



<p class="wp-block-paragraph">On the <strong>Cryptography</strong> tab, select <strong>Requests must use one of the following providers:</strong> and select the <strong>Microsoft Base Smart Card Crypto Provider</strong>. </p>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2022/07/image-4.png"><img loading="lazy" width="400" height="559" data-attachment-id="1507" data-orig-size="400,559" src="/wp-content/uploads/2022/07/image-4.png" alt="" class="wp-image-1507" sizes="auto, (max-width: 400px) 100vw, 400px" /></a></figure>



<p class="wp-block-paragraph">On the <strong>Security</strong> tab, add a group that you would like to control who has access to request Smart Card certificates. For this example, I am just going to use <strong>Authenticated Users</strong>. Grant the group both <strong>Read</strong> and <strong>Enroll</strong> permissions.</p>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2022/07/image-6.png"><img loading="lazy" width="400" height="559" data-attachment-id="1511" data-orig-size="400,559" src="/wp-content/uploads/2022/07/image-6.png" alt="" class="wp-image-1511" sizes="auto, (max-width: 400px) 100vw, 400px" /></a></figure>



<p class="wp-block-paragraph">Back in the <strong>Certificate Authority</strong> console, right-click on <strong>Certificate Templates</strong> again and select <strong>New &gt; Certificate Template to Issue</strong>.</p>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2022/07/image-8.png"><img loading="lazy" width="754" height="526" data-attachment-id="1516" data-orig-size="754,526" src="/wp-content/uploads/2022/07/image-8.png" alt="" class="wp-image-1516" sizes="auto, (max-width: 754px) 100vw, 754px" /></a></figure>



<p class="wp-block-paragraph">In the<strong> Enable Certificate Templates</strong> window, select the newly created <strong>TPM Virtual Smart Card Logon</strong> template and click <strong>OK</strong>.</p>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2022/07/image-9.png"><img loading="lazy" width="583" height="372" data-attachment-id="1518" data-orig-size="583,372" src="/wp-content/uploads/2022/07/image-9.png" alt="" class="wp-image-1518" sizes="auto, (max-width: 583px) 100vw, 583px" /></a></figure>



<p class="wp-block-paragraph"><br></p>



<h2 class="wp-block-heading">Part 2: Installing the Virtual Smart Card and requesting the Virtual Smart Card Certificate</h2>



<p class="wp-block-paragraph">If you are connecting from a VM, ensure that it has TPM enabled. This can be done under the Security node in the Hyper-V settings.</p>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2022/07/image-10.png"><img loading="lazy" width="722" height="687" data-attachment-id="1520" data-orig-size="722,687" src="/wp-content/uploads/2022/07/image-10.png" alt="" class="wp-image-1520" sizes="auto, (max-width: 722px) 100vw, 722px" /></a></figure>



<p class="wp-block-paragraph">In the running Operating System, make sure the TPM is ready for use. This can be done by running the <strong>TPM Management</strong> console (tpm.msc).</p>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2022/07/image-11.png"><img loading="lazy" width="940" height="523" data-attachment-id="1522" data-orig-size="940,523" src="/wp-content/uploads/2022/07/image-11.png" alt="" class="wp-image-1522" sizes="auto, (max-width: 940px) 100vw, 940px" /></a></figure>



<p class="wp-block-paragraph">Open an elevated command prompt and run the following command and select the desired PIN:<br><strong>tpmvscmgr.exe create /name VirtualSC /pin prompt /adminkey random /generate</strong><br><strong>NOTE</strong>: this command needs to be run from a console session and cannot be run from an RDP session (or a Hyper-V Enhanced session).</p>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2022/07/image-12.png"><img loading="lazy" width="979" height="512" data-attachment-id="1524" data-orig-size="979,512" src="/wp-content/uploads/2022/07/image-12.png" alt="" class="wp-image-1524" sizes="auto, (max-width: 979px) 100vw, 979px" /></a></figure>



<p class="wp-block-paragraph">Running under the account that the Smart Card certificate needs to be assigned, open up the Certificate Manager for the current user (<strong>certmgr.msc</strong>). Right on the <strong>Personal</strong> folder and select <strong>All Tasks &gt; Request New Certificate</strong>.</p>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2022/07/image-13.png"><img loading="lazy" width="874" height="522" data-attachment-id="1526" data-orig-size="874,522" src="/wp-content/uploads/2022/07/image-13.png" alt="" class="wp-image-1526" sizes="auto, (max-width: 874px) 100vw, 874px" /></a></figure>



<p class="wp-block-paragraph">In the <strong>Certificate Enrollment</strong> wizard, on the <strong>Before you Begin</strong> step, click <strong>Next</strong>.</p>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2022/07/image-15.png"><img loading="lazy" width="629" height="461" data-attachment-id="1530" data-orig-size="629,461" src="/wp-content/uploads/2022/07/image-15.png" alt="" class="wp-image-1530" sizes="auto, (max-width: 629px) 100vw, 629px" /></a></figure>



<p class="wp-block-paragraph">On the <strong>Select Certificate Enrollment Policy</strong> step, select <strong>Active Directory Enrollment Policy</strong> and then click <strong>Next</strong>.</p>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2022/07/image-16.png"><img loading="lazy" width="629" height="461" data-attachment-id="1531" data-orig-size="629,461" src="/wp-content/uploads/2022/07/image-16.png" alt="" class="wp-image-1531" sizes="auto, (max-width: 629px) 100vw, 629px" /></a></figure>



<p class="wp-block-paragraph">On the <strong>Request Certificates</strong> step, select the <strong>TPM Virtual Smart Card Logon</strong> certificate and then click <strong>Enroll</strong>.</p>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2022/07/image-17.png"><img loading="lazy" width="629" height="461" data-attachment-id="1533" data-orig-size="629,461" src="/wp-content/uploads/2022/07/image-17.png" alt="" class="wp-image-1533" sizes="auto, (max-width: 629px) 100vw, 629px" /></a></figure>



<p class="wp-block-paragraph">On the Windows Security prompt &#8211; Enrolling for: TPM Virtual Smart Card Logon, enter the PIN that was created earlier with the Virtual Smart.</p>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2022/07/image-18.png"><img loading="lazy" width="627" height="459" data-attachment-id="1535" data-orig-size="627,459" src="/wp-content/uploads/2022/07/image-18.png" alt="" class="wp-image-1535" sizes="auto, (max-width: 627px) 100vw, 627px" /></a></figure>



<p class="wp-block-paragraph">If the certificate enrollment was successful, the <strong>Certificate Installation Results</strong> will look like the following. </p>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2022/07/image-19.png"><img loading="lazy" width="629" height="461" data-attachment-id="1537" data-orig-size="629,461" src="/wp-content/uploads/2022/07/image-19.png" alt="" class="wp-image-1537" sizes="auto, (max-width: 629px) 100vw, 629px" /></a></figure>



<h2 class="wp-block-heading">Part 3: Configuring the account to require the Smart Card</h2>



<p class="wp-block-paragraph">In <strong>Active Directory Users and Computers</strong>, locate the user account. On the <strong>Account</strong> tab, under <strong>Account options:</strong> select <strong>Smart card is required for interactive logon</strong>. This will force the multi factor authentication for logging onto windows and include the MFA claim in the user&#8217;s authentication token.</p>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2022/07/image-20.png"><img loading="lazy" width="409" height="535" data-attachment-id="1539" data-orig-size="409,535" src="/wp-content/uploads/2022/07/image-20.png" alt="" class="wp-image-1539" sizes="auto, (max-width: 409px) 100vw, 409px" /></a></figure>



<p class="wp-block-paragraph">If the user attempts to log on to Windows using only the password only, the following message is displayed &#8211; &#8220;You must use Windows Hello or a smart card to sign in.&#8221;. </p>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2022/07/image-21.png"><img loading="lazy" width="1024" height="575" data-attachment-id="1541" data-orig-size="1366,768" src="/wp-content/uploads/2022/07/image-21.png" alt="" class="wp-image-1541" sizes="auto, (max-width: 1024px) 100vw, 1024px" /></a></figure>



<h2 class="wp-block-heading">Part 4: Configuring CM to use Certificate Authentication</h2>



<p class="wp-block-paragraph">First configure a designated group or an account that is already a Full Administrator in CM as a MEMCM Break Glass Admin and then disable the account(s). This will be used in case of an emergency (like if a certificate has expired or a machine that had the Virtual Smart Card installed is no longer accessible). </p>



<p class="wp-block-paragraph">After this is done, sign on with the account that was used to request the Virtual Smart Card certificate, using the Smart Card to log into Windows. In the <strong>CM Console</strong>, open the <strong>Hierarchy Settings Properties</strong>. On the <strong>Authentication</strong> tab, select <strong>Certificate authentication</strong>. Read the warning impact &#8211; yes, all administrators that need to access CM will now need to have a Virtual Smart Card (unless you create an exclude group for them &#8211; but the idea is to make CM more secure, right?). </p>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2022/07/image-22.png"><img loading="lazy" width="673" height="779" data-attachment-id="1543" data-orig-size="673,779" src="/wp-content/uploads/2022/07/image-22.png" alt="" class="wp-image-1543" sizes="auto, (max-width: 673px) 100vw, 673px" /></a></figure>



<p class="wp-block-paragraph">Under the <strong>Exclude the following users or groups</strong> section, add the Break Glass account(s) or group that was configured above. </p>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2022/07/image-23.png"><img loading="lazy" width="673" height="779" data-attachment-id="1545" data-orig-size="673,779" src="/wp-content/uploads/2022/07/image-23.png" alt="" class="wp-image-1545" sizes="auto, (max-width: 673px) 100vw, 673px" /></a></figure>



<p class="wp-block-paragraph">Attempting to launch the <strong>CM Console</strong> without using the Virtual Smart Card will show that the console is unable to connect. </p>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2022/07/image-24.png"><img loading="lazy" width="1024" height="588" data-attachment-id="1547" data-orig-size="1080,621" src="/wp-content/uploads/2022/07/image-24.png" alt="" class="wp-image-1547" sizes="auto, (max-width: 1024px) 100vw, 1024px" /></a></figure>



<p class="wp-block-paragraph">Next, sign into Windows using the Virtual Smart Card. It is the Sign-in option that looks like a security chip.</p>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2022/07/image-25.png"><img loading="lazy" width="1024" height="641" data-attachment-id="1549" data-orig-size="1410,883" src="/wp-content/uploads/2022/07/image-25.png" alt="" class="wp-image-1549" sizes="auto, (max-width: 1024px) 100vw, 1024px" /></a></figure>



<p class="wp-block-paragraph">Launch the CM Console and it will now be able to connect. </p>



<figure class="wp-block-image size-large"><a href="/wp-content/uploads/2022/07/image-26.png"><img loading="lazy" width="1024" height="588" data-attachment-id="1550" data-orig-size="1080,621" src="/wp-content/uploads/2022/07/image-26.png" alt="" class="wp-image-1550" sizes="auto, (max-width: 1024px) 100vw, 1024px" /></a></figure>



<h2 class="wp-block-heading">Summary</h2>



<p class="wp-block-paragraph">Hopefully this post helps get you on the right track towards further locking down and protecting <strong>My Precious MEMCM</strong>. I have recently seen blog posts from the InfoSec community on Twitter poking more and more at CM, they know that once they get access to CM it is game over! Therefore, the more deadbolts that can be locked, the better.</p>



<p class="wp-block-paragraph">Originally posted on <a href="/">https://miketerrill.net/</a></p>



<p class="wp-block-paragraph"><br></p>
