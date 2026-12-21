---
lab:
  title: Exercise 1 - Configure retention policies
  module: Module 3 - Implement and manage retention
  description: Create and manage retention labels and policies, including auto-apply and adaptive scopes, and validate data recovery in Microsoft Purview.
  duration: 90 minutes
  level: 200
  islab: true
---

## WWL Tenants - Terms of use

If you are being provided with a tenant as part of an instructor-led training delivery, please note that the tenant is made available for the purpose of supporting the hands-on labs in the instructor-led training.

Tenants should not be shared or used for purposes outside of hands-on labs. The tenant used in this course is a trial tenant and cannot be used or accessed after the class is over and is not eligible for extension.

Tenants must not be converted to a paid subscription. Tenants obtained as part of this course remain the property of Microsoft Corporation and we reserve the right to obtain access and repossess at any time.

# Lab 3 - Exercise 1 - Implement and manage retention

You are Joni Sherman, a Compliance Administrator at Contoso Ltd. The company is tightening its data security strategy to reduce risk exposure related to financial data and privileged communications. You've been asked to configure Microsoft Purview retention solutions that support audit readiness, limit unnecessary data retention, and ensure proper oversight for sensitive communications by using both static and adaptive retention controls.

**Tasks**:

1. Create a retention label
1. Publish a retention label
1. Create an auto-apply retention label policy
1. Create a static retention policy
1. Create an adaptive scope
1. Create an adaptive retention policy
1. Recover SharePoint content

**Estimated time:** 60-90 minutes

## Task 1 – Create a retention label

In this task, you'll create a retention label for sensitive financial data that needs to be retained for auditing and investigation purposes.

1. Log into Client 1 VM (SC-401-CL1) as the **SC-401-CL1\admin** account.

1. In Microsoft Edge, navigate to **`https://purview.microsoft.com`** and sign in as `JoniS@WWLxZZZZZZ.onmicrosoft.com` (where ZZZZZZ is your unique tenant prefix provided by your lab hosting provider). User account passwords are provided by your lab hosting provider.

1. Navigate to **Solutions** > **Data Lifecycle Management** > **Retention labels**.

1. On the **Labels** page, select **+ Create a label**.

1. On the **Name your retention label** page, enter:

   - **Name**: `Sensitive Financial Records`
   - **Description for users**: `Use for financial files with sensitive data that must be retained for audit or security purposes.`
   - **Description for admins**: `Retains high-impact financial data for 5 years to support audits and security investigations.`

1. Select **Next**.

1. On the **Define label settings** page, select **Retain items forever or for a specific period**, then select **Next**.

1. On the **Define the retention period** page, ensure these values are set for the retention period configuration input:

    - **Retain items for**: 5 Years
    - **Start the retention period based on**: When items were last modified

1. Select **Next**.

1. On the **Choose what happens after the retention period** page, select **Delete items automatically**, then select **Next**.

1. On the **Review and finish** page, select **Create label**.

1. On the **Your retention label is created** page, select the option to **Do nothing**, then select **Done**.

You've created a retention label that retains financial content for five years and deletes it afterward to reduce data exposure.

## Task 2 – Publish a retention label

In this task, you'll publish the retention label so users can apply it in Microsoft 365 services like Exchange, SharePoint, and OneDrive.

1. In Microsoft Purview, navigate to **Solutions** > **Data Lifecycle Management** > **Retention labels**.

1. Select the checkbox next to the **Sensitive Financial Records** label, then select the **Publish labels** icon (![Publish labels icon](../Media/publish-labels-icon.png)) to publish this retention label.

1. On the **Choose labels to publish** page, verify the **Sensitive Financial Records** label is selected, then select **Next**.

1. On the **Policy Scope** page, select **Next**.

1. On the **Choose the type of retention policy to create** page, select **Static**, then select **Next**.

1. On the **Choose where to publish labels** page, select **Let me choose specific locations** and select:

    - Exchange mailboxes
    - SharePoint classic and communication sites
    - OneDrive accounts
    - Deselect all other locations

1. Select **Next**.

1. On the **Name your policy** page, enter:

    - **Name**: `Sensitive Financial Data Retention`
    - **Description**: `Makes the 'Sensitive Financial Records' label available to users in Exchange, SharePoint, and OneDrive.`

1. Select **Next**.

1. On the **Finish** page, select **Submit**.

1. On the **Your retention label was published** page, select **Done**.

You've published the retention label, making it available for users to apply in key Microsoft 365 services.

## Task 3 – Create an auto-apply retention label policy

In this task, you'll configure and test a policy that will automatically apply an existing retention label to content containing personal financial information when the policy is turned on.

1. In Microsoft Purview, navigate to **Solutions** > **Data Lifecycle Management** > **Policies** > **Label policies**.

1. On the **Label policies** page, select **Auto-apply a label** to start the label configuration.

1. On the **Let's get started** page, enter:

   - **Name**: `Auto-apply Personal Financial PII`
   - **Description**: `Applies an existing retention label to personal financial data to support audit and investigation requirements.`

1. Select **Next**.

1. On the **Choose the type of content you want to apply this label to** page, select **Apply label to content that contains sensitive info**, then select **Next**.

1. On the **Content that contains sensitive info** page, select the **Financial** category, then select the **U.S. Gramm-Leach-Bliley Act (GLBA)** regulation, then select **Next**.

1. On the **Define content that contains sensitive info** page, select **Next**.

1. On the **Policy Scope** page, select **Next**.

1. On the **Choose the type of retention policy to create​** page, select **Static**.

1. On the **Choose where to automatically apply the label** page, select **Let me choose specific locations** and select:

    - Exchange mailboxes
    - SharePoint classic and communication sites
    - OneDrive accounts
    - Deselect all other locations

1. Select **Next**.

1. On the **Choose a label to auto-apply** page, select **+ Add label**.

1. On the **Choose a label** flyout, select **Sensitive Financial Records**, then select **Add**.

1. Back on the **Choose a label to auto-apply** page, select **Next**.

1. On the **Decide whether to test or run your policy**, select **Test the policy before running it**, then select **Next**.

1. On the **Review and finish** page, select **Submit**, then select **Done** on the **Your auto-labeling policy has been created** page.

You've created an auto-apply policy in test mode to identify personal financial data that would receive the retention label. The policy won't apply labels until it's turned on.

## Task 4 – Create a static retention policy

In this task, you'll create a static retention policy for Microsoft Teams content to help reduce long-term data risk.

1. In Microsoft Purview, navigate to **Solutions** > **Data Lifecycle Management** > **Policies** > **Retention policies**.

1. On the **Retention policies** page, select **+ New retention policy**.

1. On the **Name your retention policy** page, enter:

   - **Name**: `Teams Retention`
   - **Description**: `Retains Teams chats and channel messages for 3 years, then deletes them to reduce long-term data risk.`

1. Select **Next**.

1. On the **Policy Scope** page, select **Next**.

1. On the **Choose the type of retention policy to create** page, select **Static**, then select **Next**.

1. On the **Choose where to apply this policy** page, enable:

   - Teams channel messages
   - Teams chats
   - Leave all other locations disabled.

1. Select **Next**.

1. On the **Decide if you want to retain content, delete it, or both** page, ensure these values are set for the retention configuration:

   - Select **Retain items for a specific period**.
   - Under **Retain items for a specific period**, select **Custom** from the dropdown list
   - Change the years field to `3`
   - **Start the retention period based on**: When items were created
   - **At the end of the retention period**: Delete items automatically

1. Select **Next**.

1. On the **Review and finish** page, select **Submit**, then select **Done** on the **You successfully created a retention policy** page.

You've configured a static retention policy that retains Teams messages for three years before automatically deleting them.

## Task 5 – Create an adaptive scope

In this task, you'll define an adaptive scope that targets Microsoft 365 groups associated with leadership and operations roles.

1. In Microsoft Purview, navigate to **Settings** > **Roles and scopes** > **Adaptive scopes**.

1. On the **Adaptive scopes** page, select **+ Create scope**.

1. On the **Name your adaptive policy scope** page, enter:

    - **Name**: `Leadership and Ops Groups`
    - **Description**: `Targets Leadership and Operations M365 groups with privileged access to sensitive data.`

1. Select **Next**.

1. On the **Assign admin unit** page, select **Next**.

1. On the **What type of scope do you want to create?** page, select **Microsoft 365 Groups**, then select **Next**.

1. On the **Create the query to define groups** page, in the **Group attributes** section, ensure these values are selected for the group attribute configuration:

   - Select the **Attribute** dropdown, then select **Name**
   - Leave the default **is equal to** value in the next field
   - Enter `Leadership` as the **Value**

1. Add a second attribute by selecting **+ Add attribute** on the **Create the query to define groups** page. In the new field under the one you just configured, configure these values:

   - Select the dropdown for the query operator and update it from **And** to **Or**
   - Select the **Attribute** dropdown, then select **Name**
   - Leave the default **is equal to** value in the next field
   - Enter `Operations` as the **Value**

1. Select **Next**.

1. On the **Review and finish** page, select **Submit**.

1. Once your adaptive scope is created, select **Done** on the **Your scope was created** page.

You've created an adaptive scope to support targeted retention for privileged groups in the organization.

## Task 6 – Create an adaptive retention policy

In this task, you'll use the adaptive scope you created to configure a retention policy for Microsoft 365 groups with sensitive responsibilities.

1. In Microsoft Purview, navigate to **Solutions** > **Data Lifecycle Management** > **Policies** > **Retention policies**.

1. On the **Retention policies** page, select **+ New retention policy**.

1. On the **Name your retention policy** page, enter:

    - **Name**: `Privileged Group Retention`
    - **Description**: `Retains content from Leadership and Operations groups for 5 years to support audit and investigation.`

1. Select **Next**.

1. On the **Policy Scope** page, select **Next**.

1. On the **Choose the type of retention policy to create** page, select **Adaptive**, then select **Next**.

1. On the **Choose adaptive policy scopes and locations** page, select **+ Add scopes**.

1. On the **Choose adaptive policy scopes** flyout panel, select the checkbox for **Leadership and Ops Groups**, then select **Add** at the bottom of the panel.

1. Back on the **Choose adaptive policy scopes and locations** page, under **Choose locations to apply the policy**, ensure that:

    - Microsoft 365 Group mailboxes & sites
    - Leave all other locations disabled.

1. Select **Next**.

1. On the **Decide if you want to retain content, delete it, or both** page, ensure these values are set for the retention configuration:

   - Select **Retain items for a specific period**.
   - Under **Retain items for a specific period**, select **5 years** from the dropdown list
   - **Start the retention period based on**: When items were last modified
   - **At the end of the retention period**: Delete items automatically

1. Select **Next**.

1. On the **Review and finish** page, select **Submit**.

1. Select **Done** once the policy is created.

You've created a retention policy that applies to content owned by privileged groups, retaining it for five years before deletion.

## Task 7 – Recover SharePoint content

In this task, you'll simulate restoring a deleted document from a SharePoint site to validate your recovery options.

1. You should still be logged into Client 1 VM (SC-401-CL1) as the **SC-401-CL1\admin** account and logged in as Joni Sherman in Microsoft Purview.

1. Select the App launcher (the grid icon) in the top-left corner, then select **SharePoint** from the sub-menu.

   ![Screenshot showing where the App launcher (grid icon) is to display the Apps menu.](../Media/sharepoint-app-launcher.png)

1. On the SharePoint landing page, search for `Benefits`, then select **Benefits @ Contoso** from the search results.

1. In the left sidebar, select **Documents**.

1. On the **Documents** page, select the checkbox for **Vacation Policies.pptx**, then select **Delete** from the action bar.

1. On the **Delete?** dialog, select **Delete**.

1. On the left sidebar, select **Recycle bin**.

1. On the **Recycle bin** page, right-click **Vacation Policies.pptx**, then select **Restore**.

1. On the left sidebar, select **Documents** and notice the file has been restored.

You have successfully recovered a deleted document from a SharePoint site.
