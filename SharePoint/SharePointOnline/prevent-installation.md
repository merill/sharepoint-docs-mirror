---
title: Prevent users from installing the OneDrive sync app - SharePoint in Microsoft 365 | Microsoft Learn
description: Learn how to hide the Sync button to prevent users from downloading and installing the new OneDrive sync app.
canonicalUrl: https://learn.microsoft.com/en-us/sharepoint/prevent-installation
platformId: d5114362-365f-56d8-797e-66efc0ec6474
locale: en-us
uhfHeaderId: MSDocsHeader-SharePoint
page_type: conceptual
breadcrumb_path: /sharepoint/breadcrumb/toc.json
feedback_system: Standard
feedback_product_url: https://feedbackportal.microsoft.com/feedback/forum/06735c62-321c-ec11-b6e7-0022481f8472
recommendations: true
ms.reviewer: cagreen
ms.author: v-mactran
author: MachelleTranMSFT
manager: jtremper
ms.date: 2025-04-05T00:00:00Z
audience: Admin
f1.keywords: NOCSH
ms.topic: how-to
ms.service: onedrive
ms.localizationpriority: medium
ms.collection: M365-collaboration
ms.custom:
- admindeeplinkSPO
- onedrive-toc
search.appverid:
- ODB160
- ODB150
- MET150
ms.assetid: b59cf952-f5a3-40ae-9159-36d5f869422c
document_id: 6a85e485-26ac-05ee-8cb7-cb94ec5881c3
document_version_independent_id: 4d0a623b-20e3-7e6e-06a9-593d981278f1
original_content_git_url: https://github.com/MicrosoftDocs/OfficeDocs-SharePoint-pr/blob/live/SharePoint/SharePointOnline/prevent-installation.md
site_name: Docs
depot_name: office.OfficeDocs-SharePoint
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/office.OfficeDocs-SharePoint/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: prevent-installation
moniker_range_name: ''
source_path: SharePoint/SharePointOnline/prevent-installation.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/OfficeDocs-SharePoint/blob/public/SharePoint/SharePointOnline/prevent-installation.md
---

# Prevent users from installing the OneDrive sync app - SharePoint in Microsoft 365

The Sync button helps users install and set up the new OneDrive sync app. If you want to manage the rollout of the sync app to your organization, you can hide the Sync button on the OneDrive website to prevent your users from downloading the sync app themselves.

## To prevent users from downloading the OneDrive sync app

1. Go to [Settings in the new SharePoint admin center](https://go.microsoft.com/fwlink/?linkid=2185072), and sign in with an account that has [admin permissions](/en-us/sharepoint/sharepoint-admin-role) for your organization.

    Note

    If you have Office 365 operated by 21Vianet (China), [sign in to the Microsoft 365 admin center](https://go.microsoft.com/fwlink/p/?linkid=850627), then browse to the SharePoint admin center and open the Sharing page.
2. Select **Sync**.

    ![Sync settings in the SharePoint admin center](sharepointonline/media/sp-sync-settings.png)
3. Clear the **Show the Sync button on the OneDrive website** check box.
4. Select **Save**.