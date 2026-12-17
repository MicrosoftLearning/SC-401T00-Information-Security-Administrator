---
lab:
  title: Exercise 2 - Implement Adaptive Protection
  module: Module 4 - Implement Insider Risk Management
  description: Configure Adaptive Protection by linking insider risk policies with DLP and Conditional Access to apply risk-based controls in Microsoft Purview and Entra.
  duration: 60 minutes
  level: 200
  islab: true
  primarytopics:
    - Microsoft Purview
---

# Lab 4 - Exercise 2 - Implement Adaptive Protection

 > **Warning: Skip this exercise.**<br>Due to a temporary lab environment issue, the Adaptive Protection condition might not be available in the DLP rule editor on lab tenants. Without this condition, the DLP integration in Task 2 and its verification in Task 4 can't be completed. Skip this exercise and continue with the next one. This does not impact any other exercises in the lab set.

You are Joni Sherman, the Information Security Administrator for Contoso Ltd. Your role involves protecting sensitive data and responding to insider risks. To enhance protection, you'll enable Microsoft Purview Adaptive Protection, which dynamically adjusts data loss prevention (DLP) enforcement based on insider risk levels.

**Tasks**:

1. Assign an insider risk policy to Adaptive Protection
1. Configure adaptive protection settings for your DLP policy
1. Configure Conditional Access with Adaptive Protection
1. Enable Adaptive Protection

**Estimated time:** 45-60 minutes

## Task 1 – Assign an insider risk policy to Adaptive Protection

1. Sign into the Client 1 VM (SC-401-CL1) as the **SC-401-CL1\admin** account.

1. In **Microsoft Edge**, navigate to **`https://purview.microsoft.com`** and sign in as **Joni Sherman** `JoniS@WWLxZZZZZZ.onmicrosoft.com` (where ZZZZZZ is your unique tenant prefix provided by your lab hosting provider). User account passwords are provided by your lab hosting provider.

1. In the Microsoft Purview portal, navigate to **Solutions** > **Insider Risk Management** > **Users** > **Adaptive Protection**.

1. From the left navigation pane, select **Insider risk levels**.

1. On the **Insider risk levels** page:

   - In the **Insider risk policy** dropdown, select the **Data leaks policy** you created in a previous exercise.
   - Leave the default risk level settings unchanged.
   - Select **Save**.

You've linked an insider risk policy to Adaptive Protection, enabling dynamic risk-based actions across Microsoft Purview.

## Task 2 – Configure adaptive protection settings for your DLP policy

Now that Adaptive Protection is linked to your insider risk policy, you'll update a DLP policy to respond to elevated risk levels by blocking sharing of sensitive data.

1. In Microsoft Purview, navigate to **Solutions** > **Data Loss Prevention** > **Policies**.

1. On the **Policies** page, select the checkbox for the **DLP - Credit Card Protection** policy created in a previous exercise, then select the **Edit policy** (pencil) icon.

1. In the DLP configuration, select **Next** until you reach the **Customize advanced DLP rules** page.

1. Select the pencil icon next to **Credit card information** to edit the rule.

   > **Note: Required Adaptive Protection condition**<br>Microsoft documents this condition for Exchange, Teams, and Devices policies after Adaptive Protection is configured in Insider Risk Management. It might also be labeled **User's risk level for Adaptive Protection is**. If neither label appears in **Add condition**, cancel the rule and policy editors without saving changes, then skip the rest of this exercise. Don't change the blocking action without the required risk-level condition. Check the tenant's licensing, permissions, and configuration with your instructor or lab hosting provider. See [Adaptive Protection in data loss prevention](https://learn.microsoft.com/en-us/purview/dlp-adaptive-protection-learn).

1. On the **Edit rule** page:
   - In the **Description** field, enter: `Block sharing of credit card data when user has an elevated insider risk level.`
   - In the **Conditions** section, select **Add condition** > **Insider risk level for Adaptive Protection is**.
   - In the new section, select **Elevated Risk**.
   - Under **Actions**, set **Restrict access or encrypt the content in Microsoft 365** to **Block everyone**.
   - Select **Save** to update the rule.

1. Back on the **Customize advanced DLP rules** page, select **Next**.

1. On the **Policy mode** page, keep the policy in its existing mode, then select **Next**.

1. On the **Review and finish** page, select **Submit**, then select **Done** once your policy is updated.

You've updated your DLP policy to block sharing when insider risk is elevated, strengthening data protection based on user behavior.

## Task 3 – Configure Conditional Access with Adaptive Protection

To add another layer of enforcement, you can use insider risk levels to restrict access using Conditional Access. In this task, you'll create a policy that blocks access for users with an elevated insider risk level.

1. Open **Microsoft Edge** in an InPrivate window by right-clicking Microsoft Edge from the task bar and selecting **New InPrivate window**.

1. Navigate to the **Microsoft Entra admin center** at **`https://entra.microsoft.com`**, and sign in as **MOD Administrator**, `admin@WWLxZZZZZZ.onmicrosoft.com` (where ZZZZZZ is your unique tenant prefix provided by your lab hosting provider). Admin's password should be provided by your lab hosting provider.

    > **Note: Multi-factor authentication prompt**<br>If you're prompted for MFA while signing in, open the **Microsoft Authenticator** app on your mobile device and approve the sign-in request. After approval, you'll be redirected to the **Microsoft Entra admin center**.

1. In the Microsoft Entra admin center, navigate to **Entra ID** > **Conditional Access** > **Policies**.

1. On the **Policies** page, select **+ New policy**.

1. On the **New policy** page, name your policy: `Block all access for elevated risk`.

1. Under **Assignments**, select **0 users and groups selected**.

1. On the **Include** tab, select **All users**, then switch to the **Exclude** tab.

1. On the **Exclude** tab, select the **Users and groups** checkbox.

1. In the **Select users and groups** pane, select `Joni Sherman` and `MOD Administrator`, then select **Select**.

     ![Screenshot showing where to exclude users in Conditional Access.](../Media/ca-exclude-users.png)

1. Under **Target Resources**, select **No target resources selected**, then confirm the dropdown is set to **Resources (formerly cloud apps)**.

1. On the **Include** tab, select **All resources (formerly 'All cloud apps')**.

     ![Screenshot showing how to configure target resources in Conditional Access.](../Media/ca-target-resources.png)

1. Under **Conditions**, select **0 conditions selected**, then under **Insider risk** select **Not configured**.

1. On the **Insider risk** pane, set **Configure** to **Yes**, then set the risk level to **Elevated**.

1. Select **Done**.

     ![Screenshot showing insider risk configuration in Conditional Access.](../Media/ca-insider-risk-levels.png)

1. Under **Access controls**, in the **Grant** section, select **0 controls selected**.

1. On the **Grant** pane, select **Block access**, then select **Select** at the bottom of the flyout.

     ![Screenshot showing where to block access in Conditional Access.](../Media/ca-block-access.png)

1. At the bottom of the page, confirm **Enable policy** is set to **Report-only**, then select **Create**.

1. Back on the **Policies** page for Conditional Access, select **Refresh** to verify your newly created policy appears.

1. Close the InPrivate window.

You've created a Conditional Access policy that blocks access for elevated-risk users, without affecting access immediately, because the policy is in report-only mode.

## Task 4 – Enable Adaptive Protection

In this final task, you'll turn on Adaptive Protection and verify its policy integrations. Complete this task only if you successfully added and saved the Adaptive Protection condition in Task 2.

1. Return to the Microsoft Edge window where you're signed in as Joni Sherman.

1. Navigate to **Solutions** > **Insider Risk Management** > **Users** > **Adaptive Protection**.

1. On the **Insider risk levels** tab, confirm that **Data leaks policy** is selected.

1. Select the **Adaptive Protection settings** tab.

1. Toggle **Adaptive Protection** to **On**, then select **Save**.

1. Refresh the policy lists and verify your integrations:

   - On the **Conditional Access** tab, the **Block all access for elevated risk** policy is visible.
   - On the **Data Loss Prevention** tab, the **DLP - Credit Card Protection** policy is listed.

   > **Note: Empty DLP policy list**<br>This list shows policies that include the Adaptive Protection risk-level condition, not all DLP policies. If Task 2 couldn't be completed, **0 items** or **No data available** doesn't mean the original DLP policy is missing. Verify the policy and its saved condition under **Solutions** > **Data Loss Prevention** > **Policies**. If the integration still can't be verified after enablement and refreshing, report the issue to your instructor or lab hosting provider; don't mark this verification as complete.

You've enabled Adaptive Protection and verified its policy integrations. DLP enforcement depends on the policy's mode, and the Conditional Access policy remains in report-only mode.
