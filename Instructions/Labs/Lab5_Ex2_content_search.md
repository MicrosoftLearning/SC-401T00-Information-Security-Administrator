---
lab:
  title: Exercise 2 - Perform a content search
  module: Module 5 - Audit and search activity in Microsoft Purview
  description: Assign eDiscovery permissions and perform a keyword-based content search to identify sensitive data across Microsoft 365.
  duration: 30 minutes
  level: 100
  islab: true
  primarytopics:
    - Microsoft Purview
---

## WWL Tenants - Terms of use

If you are being provided with a tenant as part of an instructor-led training delivery, please note that the tenant is made available for the purpose of supporting the hands-on labs in the instructor-led training.

Tenants should not be shared or used for purposes outside of hands-on labs. The tenant used in this course is a trial tenant and cannot be used or accessed after the class is over and is not eligible for extension.

Tenants must not be converted to a paid subscription. Tenants obtained as part of this course remain the property of Microsoft Corporation and we reserve the right to obtain access and repossess at any time.

# Lab 5 - Exercise 2 - Perform a content search

You are Joni Sherman, an Information Security Administrator at Contoso Ltd. The organization has received an alert that sensitive financial data may have been exposed. You've been asked to use Microsoft Purview to search for content containing key financial terms across Microsoft 365 services. Your goal is to determine whether any sensitive content was shared inappropriately and support the investigation.

**Tasks**:

1. Assign eDiscovery permissions
1. Search for content using sensitive financial terms

**Estimated time:** 20-30 minutes

## Task 1 – Assign eDiscovery permissions

In this task, you'll assign eDiscovery permissions to Joni Sherman so she can perform a content search in Microsoft Purview.

1. Sign into Client 1 VM (SC-401-CL1) as the **SC-401-CL1\admin** account.

1. Open **Microsoft Edge** in an InPrivate window by right-clicking Microsoft Edge from the task bar and selecting **New InPrivate window**.

1. Navigate to **`https://purview.microsoft.com`**, and sign in as **MOD Administrator**, `admin@WWLxZZZZZZ.onmicrosoft.com` (where ZZZZZZ is your unique tenant prefix provided by your lab hosting provider). Admin's password should be provided by your lab hosting provider.

1. In the left sidebar, select **Settings** > **Roles and Scopes** > **Role groups**.

1. On the **Role groups for Microsoft Purview solutions** page, search for `eDiscovery`, then select **eDiscovery Manager**.

1. On the **eDiscovery Manager** flyout panel, select the **Members** tab. Select **+ Add Managers**, then select **Choose users**.

1. On the **Choose users** flyout panel, search for `Joni`, select the checkbox for **Joni Sherman**, then select **Select** at the bottom of the panel.

1. Back on the **eDiscovery Manager** flyout panel, select **Done**. When prompted to update the role group, select **Confirm**.

1. On the **Members** tab of the **eDiscovery Manager** flyout panel, verify **Joni Sherman** appears under **eDiscovery Manager**, then close the flyout. If the flyout has closed, select **eDiscovery Manager** from the role groups list to reopen it.

1. Close the InPrivate window.

You've assigned eDiscovery permissions to Joni Sherman, enabling her to search for sensitive content as part of the investigation.

## Task 2 – Search for content using sensitive financial terms

1. Return to the Microsoft Edge window where you're signed in as Joni Sherman.

1. In Microsoft Purview, navigate to **Solutions** > **eDiscovery**.

1. On the **Cases** page, select the dropdown next to **Create case**, then select **Create search**.

   ![Screenshot showing where to create a search in eDiscovery.](../Media/ediscovery-create-search.png)

1. On the **New search** dialog, enter:

   - **Case name**: `Financial Data Exposure Review`
   - **Search name**: `Financial Data Leak Investigation`
   - **Case description**: `Case opened to support security investigation efforts by identifying potential exposure of sensitive financial terms in Microsoft 365 content.`
   - **Search description**: `Search targets common high-risk financial keywords to support data security monitoring and policy validation.`

1. Select **Create** to create the search.

1. On the **Financial Data Leak Investigation** page, under **Data sources**, select **+** (plus sign) > **+ Add data sources**.

   ![Screenshot showing add data sources in Content Search.](../Media/content-search-data-sources.png)

1. On the **Search for sources** flyout, select the **Finance team** group, then select **Save and close**.

1. In the **Condition builder** pane, add the keywords `bank account` and `credit card`, then select **Run query**.

   ![Screenshot showing the condition builder in Content Search.](../Media/content-search-query-builder.png)

1. In the **Choose search results** flyout, under **Statistics**, select the checkboxes for **Include categories** and **Include query keywords report**, then select **Run query**.

1. Wait for the search to complete, then review the **Statistics** tab to view a summary of search metrics.

1. Select **Run query** again. In the **Choose search results** flyout, select **Sample**.

1. Set the number of sample items per location to **10** and the number of locations to **10**, then select **Run query**.

1. Wait for sample generation to complete, then select the **Sample** tab and open a matched item to preview its content.

   > **Note: No matching content**<br>If the search returns no matches, verify the selected data sources and keywords before generating samples. An empty result doesn't provide content to preview.

You've performed a keyword-based content search to help identify whether sensitive financial data was shared inappropriately. These results support security investigations and help guide risk response.
