---
layout: Conceptual
title: Create and manage organization page templates in SharePoint - SharePoint in Microsoft 365 | Microsoft Learn
canonicalUrl: https://learn.microsoft.com/en-us/sharepoint/organization-page-templates
breadcrumb_path: /sharepoint/breadcrumb/toc.json
uhfHeaderId: MSDocsHeader-SharePoint
feedback_system: Standard
feedback_product_url: https://feedbackportal.microsoft.com/feedback/forum/06735c62-321c-ec11-b6e7-0022481f8472
recommendations: true
ms.date: 2026-11-24T00:00:00.0000000Z
ms.reviewer: 
ms.author: ruihu
author: maggierui
manager: jtremper
ai-usage: ai-assisted
audience: Admin
f1.keywords:
- NOCSH
ms.topic: how-to
ms.service: sharepoint-online
ms.subservice: sites-pages
ms.localizationpriority: medium
ms.collection:
- M365-collaboration
ms.custom:
- admindeeplinkSPO
- onedrive-toc
description: Learn how to create, publish, and manage organization page templates in the SharePoint brand center.
locale: en-us
document_id: 9a682f11-54ec-2cfc-ffe9-28c171bb2c30
document_version_independent_id: 3e1204e6-4135-25be-8274-eae85a4b9095
original_content_git_url: https://github.com/MicrosoftDocs/OfficeDocs-SharePoint-pr/blob/live/SharePoint/SharePointOnline/organization-page-templates.md
site_name: Docs
depot_name: office.OfficeDocs-SharePoint
page_type: conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/office.OfficeDocs-SharePoint/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: organization-page-templates
moniker_range_name: 
monikers: []
item_type: Content
source_path: SharePoint/SharePointOnline/organization-page-templates.md
cmProducts:
- https://authoring-docs-microsoft.poolparty.biz/devrel/9d7be3ef-f27c-4c7f-9eba-67c3cd429995
spProducts:
- https://authoring-docs-microsoft.poolparty.biz/devrel/feeb50f3-b677-44f9-b3a6-5f2f58182b0d
platformId: b9e2d5b5-cb04-b446-ff19-c183e836051d
---

# Create and manage organization page templates in SharePoint - SharePoint in Microsoft 365 | Microsoft Learn

Organization page templates provide reusable, approved starting points for page creation across sites in your organization.

Brand center site editors create, manage, and publish organization page templates in the SharePoint site associated with your brand center. Published templates appear in the **From your organization** section of the SharePoint Templates gallery for authors who have access.

[![Screenshot of published organization page templates in the From your organization section of the SharePoint Templates gallery.](sharepointonline/media/organization-page-templates/organization-template-gallery.png)](sharepointonline/media/organization-page-templates/organization-template-gallery.png#lightbox)

Note

Organization page templates are currently rolling out and might not yet be available for your organization.

## Create and publish an organization page template

Note

To create organization page templates, your administrator must first [enable the SharePoint brand center](brand-center-overview#setting-up-the-brand-center).

1. Open the SharePoint site associated with your brand center, and create or edit the page that you want to use as a template.
2. Add the layout, web parts, and reusable content that authors need.
3. Open the menu next to **Save and exit**, and select **Save as template**.
4. In the **Save this page as a template** dialog, select **Organization page template**, and then select **Save**. Choose **Site page template** instead if the template is intended only for the brand center site.

    [![Screenshot of the Save as template menu option and the Organization page template option in the Save this page as a template dialog.](sharepointonline/media/organization-page-templates/organization-template-save.png)](sharepointonline/media/organization-page-templates/organization-template-save.png#lightbox)
5. Open the saved organization page template and review its content. **Publish** it when it's ready for use so authors with access can discover and use it in the Templates gallery.

If your organization requires approval before publishing templates, configure page approval in the **Site Pages** library of the SharePoint site associated with your brand center. Approval is configured for the library, not for individual templates, and uses SharePoint's existing page approval process. Learn more in [Approval flow for modern pages](https://support.microsoft.com/sharepoint/sites-pages/approval-flow-for-modern-pages).

## Manage organization page templates

In the brand center app, open the SharePoint branding experience, and then go to the **Organization page templates** section:

- Select **New template** to start creating a template in the associated brand center site.
- Select **See all templates** to open the template collection in the associated brand center site.

[![Screenshot of the Organization page templates section in the brand center app, showing New template and See all templates.](sharepointonline/media/organization-page-templates/organization-template-management.png)](sharepointonline/media/organization-page-templates/organization-template-management.png#lightbox)

Organization page templates are stored in the **Organization Templates** folder in the brand center site's **Site Pages** library.

**Edit:** To edit an organization page template, open it from the **Organization Templates** folder and select **Edit**. Save your changes, and publish the updated template when it's ready. Updating a template doesn't change pages that authors previously created from it.

**Delete:** To delete an organization page template, select it from the **Organization Templates** folder, right-click the template, and select **Delete**.

## Use organization page templates across geographies

Organization page templates support [Microsoft 365 Multi-Geo](/en-us/microsoft-365/enterprise/microsoft-365-multi-geo). Create and manage templates in the brand center in your tenant's primary geography. Authors with access can use published templates to create pages on sites in other geographies.

### Web part compatibility and known limitations

Some web parts might not display as expected in the preview or on pages created from a template in another geography. For custom web parts, make sure the required components are available in both the brand center site and the sites where authors use the templates.

Before making a template broadly available, test its preview and create a page from it in the intended geographies. Review the resulting page's content and links, and update any site-specific configuration before publishing.

## Related information

- [SharePoint brand center](brand-center-overview)
- [Page templates in SharePoint](https://support.microsoft.com/en-us/sharepoint/sites-pages/page-templates-in-sharepoint#choose-a-template)