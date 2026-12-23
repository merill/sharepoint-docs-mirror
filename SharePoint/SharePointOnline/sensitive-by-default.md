---
title: Prevent guest access to files while DLP rules are applied - SharePoint in Microsoft 365 | Microsoft Learn
description: Learn how to block external sharing of newly added SharePoint and OneDrive files while they're scanned for DLP rules.
canonicalUrl: https://learn.microsoft.com/en-us/sharepoint/sensitive-by-default
platformId: 0b8c1800-fbec-3fce-8448-99b791593bee
locale: en-us
uhfHeaderId: MSDocsHeader-SharePoint
page_type: conceptual
breadcrumb_path: /sharepoint/breadcrumb/toc.json
feedback_system: Standard
feedback_product_url: https://feedbackportal.microsoft.com/feedback/forum/06735c62-321c-ec11-b6e7-0022481f8472
recommendations: true
ms.date: 2026-12-22T00:00:00Z
ms.reviewer: samust
ms.author: deniseb
author: denisebmsft
manager: dansimp
audience: Admin
f1.keywords: NOCSH
ms.topic: how-to
ms.service: sharepoint-online
ms.subservice: admin
ms.collection:
- M365-collaboration
- essentials-compliance
- M365-sam
ms.localizationpriority: medium
search.appverid:
- SPO160
- BSA160
- GSP150
- MET150
document_id: 6a19bcff-df5b-bc9f-269d-482d44d70b61
document_version_independent_id: 31a35f88-d3ca-f765-7678-339ad81771f9
original_content_git_url: https://github.com/MicrosoftDocs/OfficeDocs-SharePoint-pr/blob/live/SharePoint/SharePointOnline/sensitive-by-default.md
site_name: Docs
depot_name: office.OfficeDocs-SharePoint
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/office.OfficeDocs-SharePoint/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: sensitive-by-default
moniker_range_name: ''
source_path: SharePoint/SharePointOnline/sensitive-by-default.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/OfficeDocs-SharePoint/blob/public/SharePoint/SharePointOnline/sensitive-by-default.md
---

# Prevent guest access to files while DLP rules are applied - SharePoint in Microsoft 365

Note

Any user whose usertype is member are considered internal and users with member type Guest are only considered external.

When new files are added to SharePoint or OneDrive in Microsoft 365, it takes a while for [Microsoft Purview Data Loss Prevention (DLP) policy](/en-us/microsoft-365/compliance/dlp-learn-about-dlp) to scan the content and apply rules to help protect sensitive content. If external sharing is turned on, sensitive content could be shared and accessed by guests before the DLP rule finishes processing.

Instead of turning off external sharing entirely, you can mark the files in your organization as sensitive by default. This blocks guest access to new content until it's scanned for sensitive content and DLP policies that include content-based conditions are applied. Guests are notified that the file is being scanned if they attempt to access it during this time.

Once a file is crawled and no content that would block sharing per DLP rules is detected, guests can access the file. If the policy identifies sensitive content in the document that matches DLP rules, the normal behavior defined by those DLP rules is applied.

This feature doesn't block access to a file if:

- the content has already been crawled and no sensitive content was found that matches the conditions in any DLP rules,
- or if the file has properties that match exemptions in DLP rules that allow it to be shared.

This feature applies to newly added files in SharePoint and OneDrive. It doesn't block sharing if an existing file is changed.

## How DLP policy coverage affects guest access

When **sensitive by default** is on, guests can't access any new file in SharePoint or OneDrive until Microsoft Purview DLP evaluates it. This includes sites and OneDrive accounts that no DLP policy covers. What happens next depends on whether a DLP policy covers the file's location:

- **If a DLP policy covers the location:**
    - If no DLP rule restricts sharing the content with guest users, guests can access the file once DLP evaluation completes.
    - If a DLP rule restricts guest access, the file will continue to be blocked for guest users.
    - If other DLP rules match the file event, their respective actions will be applied.
- **If no DLP policy covers the location:** The temporary block is removed once DLP evaluation completes for that file event.

Sensitive by default only covers the time between when a new file is added and when DLP evaluation completes. It doesn't replace DLP coverage. To have new files checked for sensitive content before guests can access them, include all SharePoint sites and OneDrive accounts in your DLP policies.

For information about how to create a DLP rule, see [Learn how to create and turn on a DLP policy](/en-us/microsoft-365/compliance/create-test-tune-dlp-policy).

## Mark files as sensitive by default

This feature is configured using PowerShell.

1. [Download the latest SharePoint Online Management Shell](https://go.microsoft.com/fwlink/p/?LinkId=255251).

    Note

    If you installed a previous version of the SharePoint Online Management Shell, go to **Add or remove programs** and uninstall "SharePoint Online Management Shell."
2. Connect to SharePoint as a [SharePoint Administrator](/en-us/sharepoint/sharepoint-admin-role) or [above](/en-us/microsoft-365/admin/add-users/about-admin-roles) in Microsoft 365. To learn how, see [Getting started with SharePoint Online Management Shell](/en-us/powershell/sharepoint/sharepoint-online/connect-sharepoint-online).
3. Run the following command:

    ```PowerShell
    Set-SPOTenant -MarkNewFilesSensitiveByDefault BlockExternalSharing 
    ```

    To disable this feature, run the following command:

    ```PowerShell
    Set-SPOTenant -MarkNewFilesSensitiveByDefault AllowExternalSharing
    ```

Note

It might take up to 60 minutes for this new setting to take effect.