---
lab:
  title: Validate sensitivity, DLP, and retention policies
  module: Policy validation - Validate sensitivity, DLP, and retention policies
  description: Validate sensitivity labels, DLP policies, and retention labels by testing their behavior across Microsoft 365 apps.
  duration: 30 minutes
  level: 100
  islab: true
  primarytopics:
    - Microsoft 365
    - Microsoft 365 Apps
---

## WWL Tenants - Terms of use

If you are being provided with a tenant as part of an instructor-led training delivery, please note that the tenant is made available for the purpose of supporting the hands-on labs in the instructor-led training.

Tenants should not be shared or used for purposes outside of hands-on labs. The tenant used in this course is a trial tenant and cannot be used or accessed after the class is over and is not eligible for extension.

Tenants must not be converted to a paid subscription. Tenants obtained as part of this course remain the property of Microsoft Corporation and we reserve the right to obtain access and repossess at any time.

# Validation lab - Validate sensitivity, DLP, and retention policies

You are Joni Sherman, the Information Security Administrator at Contoso Ltd. Now that you've configured sensitivity labels, data loss prevention (DLP), and retention policies, you've been asked to validate that those configurations are working as expected. In this lab, you'll test the behavior of each policy in Microsoft 365 apps and verify that content is protected and retained according to your policy settings.

**Tasks**:

1. Apply a sensitivity label in Word
1. Trigger a DLP policy in Outlook
1. Apply retention and sensitivity labels in SharePoint

**Estimated time:** 20-30 minutes

## Task 1 – Apply a sensitivity label in Word

In this task, you'll verify that published sensitivity labels are available to users and can be applied directly from Microsoft Word.

1. You should still be logged into Client 1 VM (SC-401-CL1) as the **SC-401-CL1\admin** account, and you should be logged into Microsoft 365 as **Joni Sherman** `JoniS@WWLxZZZZZZ.onmicrosoft.com` (where ZZZZZZ is your unique tenant prefix provided by your lab hosting provider). User account passwords are provided by your lab hosting provider.

1. In Microsoft Edge, navigate to **`https://word.office.com`**.

1. Select **+ Create blank document**.

1. If prompted, close the **Your privacy options** dialog.

1. Enter the following text into the document:

   `Important HR employee document.`

1. Select **Sensitivity** from the navigation ribbon and select **Internal** > **Employee data (HR)** to apply the newly created sensitivity label to this document.

    ![Screenshot showing the sensitivity label button in Word.](../Media/word_label.png)

    > **Note: Label propagation delay**<br>It can take 24-48 hours for newly published sensitivity labels and policy settings to become available. If the HR label or its justification setting isn't available yet, continue with Task 2 and return to this task after the policy has propagated.

1. Use **Sensitivity** to remove the label and verify that the business justification dialog appears. The HR label publishing policy requires justification when removing a label or lowering its classification.

1. Select **Cancel** to keep the sensitivity label.

1. In the upper-left corner of the document, select the document name (**Important HR employee document**) and rename the file to **HR Document**. Press Enter to save the new name.

    ![Screenshot showing where to rename a file in Word on the web.](../Media/rename-web-word-file.png)

You've verified that the HR sensitivity label is available and applies the appropriate protections to a Word document.

## Task 2 – Trigger a DLP policy in Outlook

Next, you'll send sensitive employee information in an email to verify that your DLP policy correctly detects and blocks the activity.

1. You should still be logged into Client 1 VM (SC-401-CL1) as the **SC-401-CL1\admin** account and logged into Microsoft 365 as Joni Sherman.

1. In Microsoft Edge, select the app launcher in the top left and choose **Outlook**.

1. Select the **New mail** button on the top left to compose a new email message.

1. In the **To** field, enter `Megan` and select **Megan Bowen**'s email address.

1. In the subject field, enter `Help with employee information`.

1. In the body of the email, enter:

    ```text
    Please help me with the start dates for the following employees:
    Employee IDs:
    ABC123456
    DEF678901
    GHI234567

    Thank you,
    Joni Sherman
    ```

1. Select the **Send** button in the upper right of the message window to send the email.

1. You should receive a message that the email was undeliverable and blocked by a DLP policy.

   ![Screenshot of an email blocked by a DLP policy.](../Media/dlp-email-blocked.png)

You've confirmed that your DLP policy blocked the transmission of sensitive employee IDs through email.

## Task 3 – Apply retention and sensitivity labels in SharePoint

To test your retention configuration, you'll apply a retention label to a document stored in SharePoint and verify that sensitivity labels are also available.

1. You should still be logged into Client 1 VM (SC-401-CL1) as the **SC-401-CL1\admin** account and logged into Microsoft 365 as Joni Sherman.

1. In Microsoft Edge, select the app launcher in the top left and choose **SharePoint**.

1. On the SharePoint landing page, search for `Benefits`, then select **Benefits @ Contoso** from the search results.

1. Select **Documents** from the left pane.

1. On the **Documents** page, select the ellipsis next to **Profit-sharing Plan.docx**, then select **Details**.

   ![Screenshot showing where to select document details in SharePoint.](../Media/sharepoint-details.png)

1. In the **Details** pane, under **Sensitivity**, select **Internal** > **Financial Data** from the drop-down list.

   > **Note: Financial Data label availability**<br>The **Internal/Financial Data** sensitivity label must be published to Joni Sherman as described in Lab 1, Exercise 3, Task 6. If it isn't available yet, allow the publishing policy to propagate, then return to this step.

1. Under **Apply label**, select **Sensitive Financial Records**.

     ![Screenshot showing sensitivity label and retention label applied in SharePoint.](../Media/sharepoint-choose-labels.png)

You've confirmed that retention and sensitivity labels are available and can be applied to SharePoint documents.
