---
title: Use app-enforced restrictions - SharePoint in Microsoft 365 | Microsoft Learn
description: Learn how to set a conditional access policy in the Microsoft Entra admin center to use app-enforced restrictions in SharePoint.
canonicalUrl: https://learn.microsoft.com/en-us/sharepoint/app-enforced-restrictions
platformId: e68b6dfc-affd-4162-1ec5-fef797057c2c
locale: en-us
uhfHeaderId: MSDocsHeader-SharePoint
page_type: conceptual
breadcrumb_path: /sharepoint/breadcrumb/toc.json
feedback_system: Standard
feedback_product_url: https://feedbackportal.microsoft.com/feedback/forum/06735c62-321c-ec11-b6e7-0022481f8472
recommendations: true
ms.date: 2020-10-07T00:00:00Z
ms.reviewer: samust
ms.author: ruihu
author: maggierui
manager: jtremper
audience: Admin
f1.keywords: NOCSH
ms.topic: how-to
ms.service: sharepoint-online
ms.subservice: admin
ms.localizationpriority: medium
ms.collection:
- Strat_SP_admin
- M365-collaboration
search.appverid:
- SPO160
- MET150
- BSA160
document_id: b03f90ae-ce47-fddb-bbd6-9c6310a6da44
document_version_independent_id: b06a11ec-975e-ae62-b0ad-c89e9bb50392
original_content_git_url: https://github.com/MicrosoftDocs/OfficeDocs-SharePoint-pr/blob/live/SharePoint/SharePointOnline/app-enforced-restrictions.md
site_name: Docs
depot_name: office.OfficeDocs-SharePoint
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/office.OfficeDocs-SharePoint/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: app-enforced-restrictions
moniker_range_name: ''
source_path: SharePoint/SharePointOnline/app-enforced-restrictions.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/OfficeDocs-SharePoint/blob/public/SharePoint/SharePointOnline/app-enforced-restrictions.md
---

# Use app-enforced restrictions - SharePoint in Microsoft 365

These steps in the Microsoft Entra admin center tell Azure to use the SharePoint site-level access settings you specify.

1. On the [Conditional Access | Policies page](https://aad.portal.azure.com/#blade/Microsoft_AAD_IAM/ConditionalAccessBlade/Policies) of the Microsoft Entra admin center, select **New policy**.

    ![Conditional access policies in the Microsoft Entra admin center](sharepointonline/media/azure-ca-new-policy.png)
2. In the **Name** box, type a name for the policy.
3. Select **Users and groups**, and then select whether you want the policy to apply to all users or only select users or groups.
4. Select **Cloud apps or actions**, select **Select apps**, search for **SharePoint**, select **Office 365 SharePoint Online**, and then select **Select**.

    ![Selecting the SharePoint app](sharepointonline/media/azure-ca-policy-cloud-app.png)
5. Select **Conditions**, select **Client apps**, switch **Configure** to **Yes**, keep all the clients selected, and then select **Done**.
6. Select **Session**, select **Use app enforced restrictions**, and then select **Select**.

    ![Selecting to control access using app enforced restrictions](sharepointonline/media/azure-ca-policy-session.png)
7. Enable the policy and select **Create**.