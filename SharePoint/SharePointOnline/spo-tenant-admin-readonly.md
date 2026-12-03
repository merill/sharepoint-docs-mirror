---
layout: Conceptual
title: Prepare for transitioning classic pages in SharePoint admin center - SharePoint in Microsoft 365 | Microsoft Learn
canonicalUrl: https://learn.microsoft.com/en-us/sharepoint/spo-tenant-admin-readonly
breadcrumb_path: /sharepoint/breadcrumb/toc.json
uhfHeaderId: MSDocsHeader-SharePoint
feedback_system: Standard
feedback_product_url: https://feedbackportal.microsoft.com/feedback/forum/06735c62-321c-ec11-b6e7-0022481f8472
recommendations: true
description: Classic pages in the SharePoint admin center tenant admin site are becoming read-only or retired. Learn what's changing and how to move to modern admin experiences.
author: shrutygupta0297-pm
ms.author: shrutgupta
ms.reviewer: stephkent
ms.service: sharepoint-online
ms.topic: retired
ms.date: 2026-12-02T00:00:00.0000000Z
ms.subservice: admin
ms.collection: bap-ai-copilot
locale: en-us
document_id: 7e4e05da-c336-ea0c-7a1a-5cf5e49f36b7
document_version_independent_id: f4cdc5f3-2ffc-6fad-9bd9-dc49d1becb0e
original_content_git_url: https://github.com/MicrosoftDocs/OfficeDocs-SharePoint-pr/blob/live/SharePoint/SharePointOnline/spo-tenant-admin-readonly.md
site_name: Docs
depot_name: office.OfficeDocs-SharePoint
page_type: conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/office.OfficeDocs-SharePoint/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: spo-tenant-admin-readonly
moniker_range_name: 
monikers: []
item_type: Content
source_path: SharePoint/SharePointOnline/spo-tenant-admin-readonly.md
cmProducts:
- https://authoring-docs-microsoft.poolparty.biz/devrel/9d7be3ef-f27c-4c7f-9eba-67c3cd429995
- https://microsoft-devrel.poolparty.biz/DevRelOfferingOntology/68e4b2d8-b70c-4019-b49a-d1f8881e2aea
spProducts:
- https://authoring-docs-microsoft.poolparty.biz/devrel/feeb50f3-b677-44f9-b3a6-5f2f58182b0d
- https://microsoft-devrel.poolparty.biz/DevRelOfferingOntology/67b2ba1a-6f74-4044-a48a-f0f8ad076b8f
platformId: d019dd75-cb59-27e3-d559-dbc53ae9c5f0
---

# Prepare for transitioning classic pages in SharePoint admin center - SharePoint in Microsoft 365 | Microsoft Learn

As part of this effort of [modernizing](/en-us/sharepoint/classic-user-created-page-deprecation) administration experiences in SharePoint admin center, the classic pages in the tenant admin site will no longer support edits. Depending on the page, the page will either move to read-only mode or be retired.

## Why this change is happening

Classic pages and legacy customization models rely on server-side rendering and custom scripting. These technologies can increase security risk, administrative complexity, and maintenance costs. They also limit the consistency, manageability, and pace of innovation available with modern experiences.

## What is changing

Once rolled out, classic pages in the tenant admin site of the SharePoint admin center will become either read-only or retired.

In-app banners on classic SharePoint admin site pages indicate the intended outcome for that page:

- **This page is becoming read-only**: You will still be able to open and view the page, but you can't save or edit it.
- **This page is being retired**: The page will be removed from active use and will no longer be available.

Note

Banner messaging is the authoritative indicator per page.

## Take action

- If the banner indicates **read-only**, use that page for reference only.
- If the banner indicates **retired**, use the modern admin experience.

## Impact to admins

- Existing operational workflows that depend on classic page edits might be interrupted after rollout.
- Read-only pages might remain useful for historical/reference visibility where applicable.
- Editing tasks must move to current supported [modern admin experiences](guide-to-sharepoint-modern-experience).

## More information

- [Upcoming changes to classic publishing sites, classic pages, and custom scripting in SharePoint Online](/en-us/sharepoint/classic-user-created-page-deprecation)
- [Guide to the modern experience in SharePoint](guide-to-sharepoint-modern-experience)