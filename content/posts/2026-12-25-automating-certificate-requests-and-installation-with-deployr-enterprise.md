---
title: Automating Certificate Requests and Installation with DeployR Enterprise
date: 2026-12-25
draft: false
categories:
  - DeployR
  - OSD
  - Windows
tags:
  - DeployR
  - OSD
  - Windows
  - PKI
  - Certificates
description: >-
  How to use DeployR Enterprise to automate certificate requests and
  installation during OSD.
comments: true
---
Windows certificates are a necessity for establishing trust. As you start building systems for cloud native and moving away from GPOs, you might realize that the GPO for auto enrollment of certificates made this really easy. There are other ways to do this in the native Microsoft ecosystem using Cloud PKI and Intune, however, when not able to utilize these technologies, you will likely need to come up with another method for requesting and installing certificates.

## How It Works

[DeployR Enterprise](https://2pintsoftware.com/products/deployr) has the ability to run server-side scripts securely on behalf of the client. By generating the key pair and certificate request on the client so that the private key is in the new OS's local machine store, the DeployR server can then submit the client request on behalf of the client. It can then approve and issue the certificate and then return it to the client to be installed. NOTE: The DeployR server needs to have the necessary rights to perform this function.

## Adding Your Root CA

If the RootCA is different from the one that is used for DeployR, it needs to be installed in the new OS before the certificate request can be done. DeployR makes this easy to do. If you already have a Root Certificates content item, simply add it to the source that you originally used. In this example, I have mine in `D:\Source\Other\Root CAs`:

![File Explorer listing 2PintDemo-RootCA.cer and ca.crt in the Root CAs folder](/wp-content/uploads/image.png)

Go to the content item and then click **Change content** and re-upload from the source:

![DeployR Root Certs content item with the Change content button highlighted](/wp-content/uploads/image-1.png)

Next, go to the **Windows PE x64** boot image and click **Generate**. This will inject the updated **Root Certs** content item into the boot image:

![Windows PE boot image content with Root Certs selected and Generate image highlighted](/wp-content/uploads/image-2.png)

As long as you have the **Configure new OS** step in your task sequence with the **Import root certs** option enabled, DeployR will automatically install the root certificates in the new OS:

![Configure new OS task sequence step with Import root certs enabled](/wp-content/uploads/image-3.png)

## Creating the Client Certificate Module

DeployR has the capability of running nested task sequences. Since I will be using these upcoming steps in multiple OS deployment task sequences, I create what Gary Blok and I like to refer to as a task sequence module (for those familiar with our WaaS task sequences, you know what I am talking about).

This task sequence module is called **Module - Client Certificate**. It contains a group called **Client Certificate**. By starting the modular task sequences with a group, it makes it easier to control the condition if the nested task sequence should run instead of having to remember to put it on every calling task sequence.

There are three steps in the group:

![Client Certificate group showing create, submit, and install certificate steps](/wp-content/uploads/image-4.png)

**Create client certificate request** is a **Run Powershell script** step that runs [New-CertRequest.ps1](https://github.com/2pintsoftware/2Pint-DeployR/blob/main/Samples/PowerShell%20Scripts/Client%20Certificates/New-CertRequest.ps1) in the new OS.

**Submit client certificate request** is a **Run server-side Powershell script** step that runs [Get-ClientCertificate.ps1](https://github.com/2pintsoftware/2Pint-DeployR/blob/main/Samples/PowerShell%20Scripts/Client%20Certificates/Get-ClientCertificate.ps1) on the DeployR server (update lines 42 and 45 with your CA and DNS suffix information). This script needs to be on the DeployR server in the DeployR content location under the `Scripts` directory (which may need to be created). See the [Run server-side script](https://documentation.2pintsoftware.com/deployr/reference/step-definitions/run-server-side-script) section in the documentation for more information.

**Install client certificate** is a **Run Powershell script** step that runs [Install-ClientCertificate.ps1](https://github.com/2pintsoftware/2Pint-DeployR/blob/main/Samples/PowerShell%20Scripts/Client%20Certificates/Install-ClientCertificate.ps1) in the new OS. 

## Adding the Module to Your Task Sequence

In the Windows OS deployment task sequence, once booted into the new full OS, add a **Run task sequence** step after the **Configure new OS** step and call the newly created **Module - Client Certificate** task sequence.

![Full OS task sequence with Client Certificate module after Configure new OS](/wp-content/uploads/image-5.png)

Now when a new system is built, it will have the root certificate and a client certificate automatically.

Originally posted on [https://miketerrill.net](https://miketerrill.net)
