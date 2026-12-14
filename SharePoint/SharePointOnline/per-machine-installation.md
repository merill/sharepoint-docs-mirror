---
title: Install the sync app per-machine (Windows) - SharePoint in Microsoft 365 | Microsoft Learn
description: In this article, you learn how to install the OneDrive sync app once for a Windows PC with multiple users.
canonicalUrl: https://learn.microsoft.com/en-us/sharepoint/per-machine-installation
platformId: cc676573-2815-3573-0afa-fb172e129da6
locale: en-us
uhfHeaderId: MSDocsHeader-SharePoint
page_type: conceptual
breadcrumb_path: /sharepoint/breadcrumb/toc.json
feedback_system: Standard
feedback_product_url: https://feedbackportal.microsoft.com/feedback/forum/06735c62-321c-ec11-b6e7-0022481f8472
recommendations: true
ms.date: 2024-11-05T00:00:00Z
ms.reviewer: garezni
ms.author: v-mactran
author: MachelleTranMSFT
manager: jtremper
audience: Admin
f1.keywords: CSH
ms.topic: install-set-up-deploy
ms.service: onedrive
ms.localizationpriority: medium
ms.custom:
- Adm_O365
- seo-marvel-apr2020
- onedrive-toc
search.appverid:
- MET150
- BCS160
ms.collection:
- Strat_OD_admin
- M365-collaboration
ms.assetid: 6891b561-a52d-4ade-9f39-b492285e2c9b
document_id: d03e432e-17b8-cdf8-5cd1-158f19d493e4
document_version_independent_id: 699feed2-7123-c54d-8e01-4be30466f3e4
original_content_git_url: https://github.com/MicrosoftDocs/OfficeDocs-SharePoint-pr/blob/live/SharePoint/SharePointOnline/per-machine-installation.md
site_name: Docs
depot_name: office.OfficeDocs-SharePoint
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/office.OfficeDocs-SharePoint/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: per-machine-installation
moniker_range_name: ''
source_path: SharePoint/SharePointOnline/per-machine-installation.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/OfficeDocs-SharePoint/blob/public/SharePoint/SharePointOnline/per-machine-installation.md
---

# Install the sync app per-machine (Windows) - SharePoint in Microsoft 365

By default, the OneDrive sync app installs per-user, meaning that you need to install the app for each user on a machine. With the per-machine installation option, you need to install the app once on a PC. This option is especially useful for computers with multiple users and for when you don't want executable files running from a user profile.

Other than where the sync app is installed, the behavior is the same.

## Updates

The OneDrive sync app with the installation option of either per-machine or per-user both use the [same release notes](https://support.office.com/article/845dcf18-f921-435e-bf28-4e24b95e5fc0), support the same update rings, and update in the same time-frame. [More info about the sync app update process](sync-client-update-process).

If you're moving from per-user to per-machine, update settings aren't affected.

## Requirements

The per-machine installation's system requirements are the same as the per-user installation.

The per-machine installation option supports syncing OneDrive and SharePoint files in Microsoft 365 and in SharePoint Server 2019.

The per-machine installation option provides automatic transitioning from the [previous OneDrive sync app (Groove.exe)](transition-from-previous-sync-client).

## Deployment instructions

1. Download OneDriveSetup.exe.
2. Run "OneDriveSetup.exe /allusers" from a command prompt window (which results in a User Account Control prompt) or by using Microsoft Endpoint Configuration Manager.

- The per-user option installs OneDrive for each user account on a PC under the %localappdata% folder.
- The per-machine option installs OneDrive under the "Program Files (x86)" or "Program Files" directory (depending on the OS architecture).

When setup completes, OneDrive starts. If accounts were added on the computer, they're migrated automatically.

## Verify per-machine installation

To verify that you have the per-machine installation, you can use the following registry detection rule in Configuration Manager:

| Field | Value |
| --- | --- |
| Hive | HKEY\_LOCAL\_MACHINE |
| Key | SOFTWARE\Microsoft\OneDrive |
| Name | Version |
| 32-bit on 64-bit | TRUE |
| Type | REG\_SZ |
| Value | 19.043.0304.0007 |

## Revert back to the per-user sync app

We don't support automated migration from per-machine to per-user. To revert back after installing per-machine, uninstall the sync app and [install the latest released version](https://go.microsoft.com/fwlink/?linkid=844652) without the "/allusers" parameter.