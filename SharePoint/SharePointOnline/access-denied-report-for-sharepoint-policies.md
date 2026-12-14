---
title: Access denied report for SharePoint policies (preview) - SharePoint in Microsoft 365 | Microsoft Learn
description: Use the access denied report to see which SharePoint policies block users in SharePoint and OneDrive. Learn how to run it in the admin center or PowerShell.
canonicalUrl: https://learn.microsoft.com/en-us/sharepoint/access-denied-report-for-sharepoint-policies
platformId: d0b25439-a96f-bd70-1ec4-17843a361ccf
locale: en-us
uhfHeaderId: MSDocsHeader-SharePoint
page_type: conceptual
breadcrumb_path: /sharepoint/breadcrumb/toc.json
feedback_system: Standard
feedback_product_url: https://feedbackportal.microsoft.com/feedback/forum/06735c62-321c-ec11-b6e7-0022481f8472
recommendations: true
ms.date: 2026-12-02T00:00:00Z
author: abiramisuresh
ms.author: abisuresh
ms.reviewer: stephkent
manager: samust
ms.topic: how-to
ms.service: sharepoint-online
ms.subservice: admin
audience: Admin
ai-usage: ai-assisted
document_id: 2ce48934-d461-fb16-7be7-7c69ea381eaa
document_version_independent_id: 4571cdbe-eb9c-631d-eb7c-5d804fb5d3c0
original_content_git_url: https://github.com/MicrosoftDocs/OfficeDocs-SharePoint-pr/blob/live/SharePoint/SharePointOnline/access-denied-report-for-sharepoint-policies.md
site_name: Docs
depot_name: office.OfficeDocs-SharePoint
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/office.OfficeDocs-SharePoint/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: access-denied-report-for-sharepoint-policies
moniker_range_name: ''
source_path: SharePoint/SharePointOnline/access-denied-report-for-sharepoint-policies.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/OfficeDocs-SharePoint/blob/public/SharePoint/SharePointOnline/access-denied-report-for-sharepoint-policies.md
---

# Access denied report for SharePoint policies (preview) - SharePoint in Microsoft 365

The access denied report helps administrators identify SharePoint and OneDrive access denials, the affected sites and users, and the policy responsible for each blocked action. SharePoint Administrators and Global Administrators can generate the report in the SharePoint admin center or by using the SharePoint Online Management Shell.

This report provides insights into access denials; it doesn't change your configured access policies.

Note

This report is in public preview and might not be available in every tenant.

## Supported policies

The report supports the following policies:

- Restricted access control.
- Unmanaged device.
- Information barrier.
- Restricted domain.
- Restricted access for OneDrive sites.
- IP address-based access policy.
- Authentication context.
- Sensitive by default.
- Block download for Microsoft 365 groups.
- Data loss prevention with device restrictions.
- Block download file type.
- Block access from everyone.
- Data loss prevention.

## Report details

- **Report frequency:** You can generate a new report at most once every 24 hours through the SharePoint admin center or PowerShell.
- **Reporting period:** Reports cover the last 28 days. Custom reporting periods aren't supported.
- **Policy filtering:** The SharePoint admin center report covers all supported policies and can't be run for a specific policy. To filter the access denied report to a specific policy, use the `-PolicyName` parameter in PowerShell.
- **Report history:** The SharePoint admin center displays only the latest completed report. You can list, view, and download previously completed reports in PowerShell using their report IDs.

## Before you begin

Your tenant needs a SharePoint Advanced Management (SAM) license or a Microsoft 365 Copilot license to run the access denied report.

To use PowerShell, use a supported version of the SharePoint Online Management Shell and connect to your tenant's SharePoint administration endpoint:

```powershell
Connect-SPOService -Url "https://<tenant>-admin.sharepoint.com"
```

Replace `<tenant>` with your tenant name.

## View the report in the SharePoint admin center

1. In the SharePoint admin center, expand **Reports**, and then select **Content policy analytics**.
2. Select **Run new report**.
3. After the report is available, review the sites with the highest access-denial activity.
4. Select **Download detailed report** to download a CSV file for analysis of the affected sites, users, and policies.

[![Screenshot of the access denied report on the Content policy analytics page in the SharePoint admin center.](sharepointonline/media/content-policy-analytics-access-denied-report.png)](sharepointonline/media/content-policy-analytics-access-denied-report.png#lightbox)

Although the description in the screenshot refers to "restricted site access," the report covers all the policies listed in Supported policies.

## Understand report information

The access denied report shows sites with the highest access-denial activity and identifies the policy responsible for each blocked action. The report displays the following information:

- **Site name**.
- **URL**.
- **Site sensitivity**.
- **Site type**.
- **Access denials**.
- **Unique users denied access**.
- **Policy**.

The detailed CSV report includes a **Policy** column. If you use scripts or downstream tools to process reports, review how they handle this column.

## Generate and manage reports with PowerShell

Use `Start-SPORestrictedAccessForSitesInsights` to generate an access denied report and `Get-SPORestrictedAccessForSitesInsights` to list reports, check their status, view denials, or download the detailed report.

### Generate a report for all supported policies

Omit `PolicyName` to generate an all-policy access denied report:

```powershell
Start-SPORestrictedAccessForSitesInsights -ActionsBlockedByPolicy
```

### Generate a report for a specific policy

Use `PolicyName` to filter a report to any one of the supported policies. Policy name matching is case-insensitive. Avoid leading or trailing spaces in the policy name.

For example, to generate a report for Restricted access for OneDrive sites:

```powershell
Start-SPORestrictedAccessForSitesInsights -ActionsBlockedByPolicy -PolicyName "Restricted access for OneDrive sites"
```

To generate a report for Restricted access control:

```powershell
Start-SPORestrictedAccessForSitesInsights -ActionsBlockedByPolicy -PolicyName "Restricted access control"
```

### List reports and check status

List generated reports with their IDs, creation times in UTC, and statuses:

```powershell
Get-SPORestrictedAccessForSitesInsights -ActionsBlockedByPolicy | Format-Table Id,CreatedDateTimeInUtc,Status
```

### View and download denials

After the report completes, select its ID from the list and replace `<report-id>` in the following examples with that ID. You can also use an earlier completed report's ID:

```powershell
Get-SPORestrictedAccessForSitesInsights -ActionsBlockedByPolicy -ReportId <report-id> -Content AllDenials
```

Download all denials as a CSV file:

```powershell
Get-SPORestrictedAccessForSitesInsights -ActionsBlockedByPolicy -ReportId <report-id> -Content AllDenials -Action Download
```

## Related information

- [Restricted access control for SharePoint sites](restricted-access-control).
- [Restrict access to OneDrive content](onedrive-site-access-restriction).
- [Use information barriers with SharePoint](/en-us/purview/information-barriers-sharepoint).
- [Control access from unmanaged devices](control-access-from-unmanaged-devices).
- [Control access based on network location](control-access-based-on-network-location).
- [Use authentication contexts with SharePoint sites](authentication-context-example).