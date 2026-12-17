---
lab:
  title: Exercise 2 - Create and manage sensitive information types
  module: Module 1 - Implement Information Protection
  description: Create and test custom sensitive information types using pattern matching, keyword dictionaries, and exact data match classifiers.
  duration: 90 minutes
  level: 200
  islab: true
---

# Lab 1 - Exercise 2 - Create and manage sensitive information types

Joni Sherman, the Information Security Administrator at Contoso Ltd., is updating the organization's information protection strategy after previous incidents involving the unintentional sharing of personal data in support tickets. She needs to create and test custom sensitive information types that help detect employee IDs and references to personal health information in documents and emails.

**Tasks**:

1. Create custom sensitive information types
1. Modify a pattern's confidence level
1. Create a security group and assign roles to create an EDM classifier
1. Create EDM-based classification information type
1. Create EDM-based classification data source
1. Create keyword dictionary
1. Test custom sensitive information types

**Estimated time:** 60-90 minutes

## Task 1 – Create custom sensitive information types

In this task, you'll create a new custom sensitive information type that recognizes the pattern of employee IDs near the keywords "Employee" and "ID".

1. You should still be logged into Client 1 VM (SC-401-CL1) as the **SC-401-CL1\admin** account.

1. In **Microsoft Edge**, navigate to **`https://purview.microsoft.com`** and log into the Microsoft Purview portal as `JoniS@WWLxZZZZZZ.onmicrosoft.com` (where ZZZZZZ is your unique tenant prefix provided by your lab hosting provider). User account passwords are provided by your lab hosting provider.

1. On the left sidebar, select **Solutions**, then select **Information Protection**.

1. On the left sidebar, expand **Classifiers**, then select **Sensitive info types (classic)**.

1. On the **Sensitive info types** page, select **+ Create sensitive info type** to start the sensitive information type configuration.

1. On the **Name your sensitive info type** page, enter:

    - **Name**: `Contoso Employee IDs`
    - **Description**: `Pattern for Contoso employee IDs.`

1. Select **Next**.

1. On the **Define patterns for this sensitive info type** page, select **+ Create pattern**.

1. On the **New pattern** flyout panel on the right, select **+ Add primary element** > **Regular expression**.

1. On the **Add a regular expression​** flyout on the right, enter:

   - **ID**: `Contoso IDs`
   - **Regular expression**: `[A-Z]{3}[0-9]{6}`
   - Select the radio button for _String match_.

1. Select **Done** at the bottom of the flyout panel.

1. Back on the **New pattern** flyout, under **Supporting elements**, select **+ Add supporting elements or group of elements** drop-down menu and select **Keyword list**.

1. On the **Add a keyword list** flyout panel on the right, enter:

   - **ID**: `Employee ID keywords`
   - **Case insensitive**:

    ```text
    Employee
    ID
    ```

   - Select the radio button for _Word match_

1. Select **Done** at the bottom of the flyout.

1. Back on the **New pattern** flyout, under **Character proximity**, decrease the **Detect primary AND supporting elements** value to `100` characters.

1. Select the **Create** button at the bottom of the flyout panel.

1. Back on the **Define patterns for this sensitive info type** page, select **Next**.

1. On the **Choose the recommended confidence level to show in compliance policies** page, use the default value and select **Next**.

1. On the **Review settings and finish** page, review the settings and select **Create**. When successfully created, select **Done**.

You have successfully created a new sensitive information type to identify employee IDs in the pattern of three uppercase characters, six numbers, and the keywords "Employee" or "ID" within a range of 100 characters.

## Task 2 – Modify a pattern's confidence level

In this task, you'll assign Medium confidence to the existing pattern in the Contoso Employee IDs sensitive information type (SIT) and set its recommended confidence level to match. Changing a pattern's confidence level doesn't change its required regular expression, supporting keywords, or proximity. Policies must accept Medium confidence matches to use this pattern.

1. You should still be logged into Client 1 VM (SC-401-CL1) as the **SC-401-CL1\admin** account, and logged into Microsoft Purview as Joni Sherman.

1. In Microsoft Edge, navigate to `https://purview.microsoft.com`.

1. In the left navigation, select **Solutions** > **Information Protection** > **Classifiers** > **Sensitive info types (classic)**.

1. Search for `Contoso Employee IDs` in the list and select the SIT name to open the details page.

    > **Note: Refresh the list of sensitive info types**<br>If you're unable to find the Contoso Employee IDs on the sensitive info type page, try refreshing the list of sensitive info types from the top menu.<br>![Screenshot showing the Sensitive info types page with the Refresh button highlighted.](../Media/refresh-sensitive-info-type.png)

1. Select **Edit** at the top of the flyout to modify the SIT.

1. On the **Name your sensitive info type** page, select **Next**.

1. On the **Define patterns for this sensitive info type** page, expand **Pattern #1** and review the settings.

1. Select the pencil icon on the right to edit the pattern.

1. In the **Edit pattern** flyout, set the **Confidence level** dropdown to **Medium confidence**. Leave the primary element, supporting elements, and proximity unchanged.

1. Select **Update** at the bottom of the flyout.

1. Select **Next**.

1. On the **Choose the recommended confidence level to show in compliance policies** page, select **Medium confidence**, then select **Next**.

1. Select **Save**, then select **Done** to update your sensitive info type.

You've assigned Medium confidence to the pattern and updated the SIT's recommended confidence level. A match still requires the employee ID pattern and a supporting keyword within 100 characters.

## Task 3 – Create a security group and assign roles to create an EDM classifier

In this task, you'll create the role group to create an EDM classifier and add Joni to the new role group.

1. You should still be logged into Client 1 VM (SC-401-CL1) as the **SC-401-CL1\admin** account.

1. Open **Microsoft Edge** in an InPrivate window by right-clicking Microsoft Edge from the task bar and selecting **New InPrivate window**.

1. Navigate to **`https://admin.microsoft.com`**, and sign in as **MOD Administrator**, `admin@WWLxZZZZZZ.onmicrosoft.com` (where ZZZZZZ is your unique tenant prefix provided by your lab hosting provider). Admin's password should be provided by your lab hosting provider.

1. From the left pane, expand **Teams & groups**, then select **Active teams & groups**.

1. On the top of the **Active teams and groups** page, select **Security groups**, then select **+ Add a security group**.

    ![Screenshot of the Add a group button.](../Media/add-security-group.png)

1. On the **Set up the basics** screen, enter:

    - **Name**: `EDM_DataUploaders`
    - **Description**: `People who upload data for EDM.`

1. Select **Next**.

1. On the **Edit settings** page, leave the default, then select **Next**.

1. On the **Review and finish adding group** page, review your settings and select **Create group**.

1. On the **EDM_DataUploaders group created** page, select **Close**.

1. Back on the **Active teams and groups** page, ensure the **Security groups** tab is selected from the top navigation ribbon, then select the **Refresh** button to display the newly created security group. Select the **EDM_DataUploaders** group from the list to open the **EDM_DataUploaders** flyout panel on the right.

1. Select the **Members** tab then select **View all and manage members**.

1. On the **Members** page, select **+ Add members**.

1. On the **Add members** page, select the checkbox to the left of **Joni Sherman**, then select the **Add (1)** button at the bottom of the flyout panel.

1. Verify **Joni Sherman** is listed below **Members**, then close the flyout panel by selecting the **X** on the top right of the flyout panel.

1. Close the InPrivate window.

You have successfully created the **EDM_DataUploaders group** and assigned Joni access to create an EDM classifier.

## Task 4 – Create EDM-based classification information type

In this task, you'll create an Exact Data Match (EDM) based classification with a database schema of employee data.

1. Return to the Microsoft Edge window where you're signed in as Joni Sherman. Refresh the tab to ensure the new permissions are active.

1. In **Microsoft Edge**, you should still be logged into Microsoft Purview as Joni Sherman.

1. Navigate to **Information Protection** by selecting **Solutions** > **Information Protection** from the left sidebar.

1. On the **Information Protection** page, expand **Classifiers**, then select **EDM classifiers (classic)**.

1. On the **EDM classifiers** page, select **+ Create EDM classifier**.

1. On the **Name and describe your EDM classifier** page, enter:

    - **Name**: `employeedb`
    - **Description**: `Employee Database schema`

1. Select **Next**.

1. On the **Choose a method for defining your schema** page, select **Manually define your data structure**, then select **Next**.

1. On the **Define columns that contain the data you want to detect** page, enter these columns:

   - `Name`
   - `BirthDate`
   - `StreetAddress`
   - `EmployeeID`

   Select **+ Add column** to add the remaining fields until you have four columns total.

      ![Screenshot showing the EDM columns in the EDM configuration walkthrough.](../Media/edm-columns.png)

1. Select **Next**.

1. On the **Select primary elements** page, find the **EmployeeID** column. Expand the **Match mode** dropdown where **Single-token** is displayed. Select the **+** (plus sign) for **Choose a SIT**.

      ![Screenshot showing the click path to add a SIT for a primary element in an EDM classifier.](../Media/match-mode-sensitive-info-type.png)

1. On the **Choose a sensitive info type for "EmployeeID"** flyout panel on the right, in the search bar, search for `Contoso`.

1. The **Contoso Employee IDs** sensitive info type created in a previous task should be displayed. Select the checkbox to the left of this sensitive info type, then select **Save**.

1. Back on the **Select primary elements** page, select the checkbox to the right of **EmployeeID** to identify this field as a **Primary element**.

      ![Screenshot showing EmployeeID selected as a primary element.](../Media/employee-id-primary-element.png)

1. Select **Next**.

1. On the **Configure settings for data in selected columns**, ensure the toggle is set to **Yes** for **Use the same settings for all columns**.

1. Select the checkbox for **Ignore delimiters and punctuation for data in all columns**.

1. Select the dropdown for **Choose delimiters and punctuation to ignore** and select:

   - _Hyphen ('-')_
   - _Open parenthesis ('(')_
   - _Close parenthesis (')')_

1. Click anywhere outside of the dropdown, then select **Next**.

1. On the **Configure detection rules for primary elements**, leave the default configuration, then select **Next**.

1. On the **Review settings and finish** page, select **Submit**.

1. On the **You successfully created an EDM classifier** page, be sure to capture the **Schema name** to use in the next task.

      ![Screenshot showing the schema name after creating an EDM classifier.](../Media/edm-copy-schema-name.png)

1. Once you've captured the schema name, select **Done**.

1. Leave the browser open with the Microsoft Purview portal.

You have successfully created a new EDM-based classification sensitive information type for identifying employee data from a database file source.

## Task 5 – Create EDM-based classification data source

In this task, you'll hash and upload the actual data for the EDM-based classification sensitive information type via the EDM Upload Agent tool.

1. You should still be logged into Client 1 VM (SC-401-CL1) as the **SC-401-CL1\admin** account, and you should be logged into Microsoft 365 as **Joni Sherman**.

1. In **Microsoft Edge**, navigate to **`https://go.microsoft.com/fwlink/?linkid=2088639`** to download the EDM upload agent.

1. Once the download is complete, select **Open file** in the Microsoft Edge browser window to open the **Microsoft Exact Data Match Upload Agent Setup** wizard.

1. On the **Welcome to the Microsoft Exact Data Match Upload Agent Setup Wizard** page, select **Next**.

1. On the **End-User License Agreement** page, select the **I accept the terms in the License Agreement** checkbox, then select **Next**.

1. On the **Destination Folder** page, don't change the default destination path, then select **Next**.

1. On the **Ready to install Microsoft Exact Data Match Upload Agent** page, select **Install**.

1. If the **User Account Control** window pops up, select **Yes** to allow this application to make changes to your device.

1. When the installation finishes, select **Finish** on the **Completed the Microsoft Exact Data Match Upload Agent Setup Wizard** page.

1. In your task bar, search for `Notepad` in the search field. Select the **Notepad** app from the **Best match** section of the search.

1. In Notepad, enter:

    ``` text
    Name,BirthDate,StreetAddress,EmployeeID
    Joni Sherman,01.06.1980,1 Main Street,CSO123456
    Lynne Robbins,31.01.1985,2 Secondary Street,CSO654321
    ```

1. In Notepad, select **File** and **Save As** to save the file.

1. Select **Documents** from the left side pane, set **Save as type** to **All files**, and enter `EmployeeData.csv` as the **File name**, then select **Save**.

1. Close the Notepad window.

1. Right-click the Windows symbol in the task bar and select **Terminal (Admin)**.

1. If the **User Account Control** window pops up, select **Yes** to allow this application to make changes to your device.

1. In the terminal window, navigate to the EDM Upload Agent directory:

    ``` powershell
    cd "C:\Program Files\Microsoft\EdmUploadAgent"
    ```

1. Authorize with your account to upload the database to your tenant by running this cmdlet:

    ``` powershell
    .\EdmUploadAgent.exe /Authorize
    ```

1. When the **Pick an account** window is displayed, sign in as `JoniS@WWLxZZZZZZ.onmicrosoft.com` (where ZZZZZZ is your unique tenant prefix provided by your lab hosting provider). User account passwords are provided by your lab hosting provider.

1. Back in the terminal window, download the database schema definition of the EDM-based classification sensitive information type by running this script in PowerShell. For the **DataStoreName**, this is where you'll use the schema name saved from the previous task.

    > **Note: Use your captured schema name**<br>The commands below use `employeedbSchema`. If your captured schema name is different, replace every occurrence of `employeedbSchema` in the commands, including the XML file name, with your schema name.

    ``` powershell
    .\EdmUploadAgent.exe /SaveSchema /DataStoreName employeedbSchema /OutputDir "C:\Users\Admin\Documents\"
    ```

    You should get a message that the command completed successfully.

    > **Note: EDM group membership propagation**<br>If the last command fails, it possibly takes more time until the **EDM_DataUploaders** group membership is applied. It can take up to one hour until it is possible to download the schema file. If it fails, proceed to the next task and return to this step later.

1. Hash the database file and upload it to the EDM-based classification sensitive information type by running the following script in PowerShell:

    ``` powershell
    .\EdmUploadAgent.exe /UploadData /DataStoreName employeedbSchema /DataFile "C:\Users\Admin\Documents\EmployeeData.csv" /HashLocation "C:\Users\Admin\Documents\" /Schema "C:\Users\Admin\Documents\employeedbSchema.xml"
    ```

    You should get a message that the command completed successfully.

1. Check the upload progress with this command:

    ``` powershell
    .\EdmUploadAgent.exe /GetSession /DataStoreName employeedbSchema
    ```

1. In the terminal window, once the status is **Completed**, your EDM data is ready for use.

    Alternatively, you can also refresh the **EDM classifiers** window in the Microsoft Purview portal to check the status of the hash. Once the status is set to **Index complete** the hash is complete.

    > **Note: EDM hash processing time**<br>This process might take some time. You might need to run the GetSession script or refresh the EDM classifiers page several times before the status indicates that the hash is complete.

    ![Screenshot showing the EDM hash status set to Completed in PowerShell.](../Media/edm-hash-completed.png)

    ![Screenshot showing the EDM hash status set to Index complete in Microsoft Purview portal.](../Media/edm-hash-completed-ui.png)

1. Close the terminal window.

You have successfully hashed and uploaded a database file for an EDM-based classification sensitive information type.

## Task 6 – Create keyword dictionary

Several violations of personal information leakage happened when users sent out emails after colleagues reported on sick leave. In those cases, the reason for illness or disease was disclosed. We don't want that to happen. In this task, you'll create a keyword dictionary to prevent personal information leakage in emails.

1. You should still be logged into Client 1 VM (SC-401-CL1) as the **SC-401-CL1\admin** account, and you should be logged into Microsoft 365 as **Joni Sherman**.

1. The Microsoft Purview portal should still be open to the EDM classifiers page in Microsoft Edge. If not, in Microsoft Edge, navigate to `https://purview.microsoft.com` > **Solutions** > **Information Protection**.

1. In the left sidebar, expand **Classifiers**, then select **Sensitive info types (classic)**.

1. Select **+ Create sensitive info type** to open the configuration for a new sensitive information type.

1. On the **Name your sensitive info type** page, enter:

    - **Name**: `Contoso Diseases List`
    - **Description**: `List of possible diseases of employees.`

1. Select **Next**.

1. On the **Define patterns for this sensitive info type** page, select **+ Create pattern**.

1. On the **New pattern** flyout panel on the right, under **Primary element** select **+ Add primary element**, then select **Keyword dictionary**.

1. On the **Add a keyword dictionary** page, enter:

   - **Name**: `Diseases Dictionary`
   - **Keywords**:

    ```text
    flu
    influenza
    cold
    bronchitis
    otitis
    ```

1. Select **Done** at the bottom of the flyout.

1. Back on the **New pattern** page, under **Supporting elements**, select **+ Add supporting elements or group of elements**, then select **Keyword list** to add additional support for the keyword dictionary.

1. On the **Add a keyword list** page enter:

   - **Name**: `Absence reason terms`
   - **Case insensitive**:

    ``` text
    employee
    absence
    reason
    ```

1. Select **Done** at the bottom of the flyout panel.

1. Back on the **New pattern** page, review the configuration and select **Create**.

1. Back on the **Define patterns for this sensitive info type**, select **Next**.

1. On the **Choose the recommended confidence level to show in compliance policies**, leave the default value, then select **Next**.

1. On the **Review settings and finish** page, review your settings and select **Create**. Once your sensitive info type is created, select **Done** on the **Your sensitive info type is created** page.

1. Leave the browser window in the Microsoft Purview portal open.

You have successfully created a new sensitive information type based on a keyword dictionary and added more keywords to decrease the false positive rate.

## Task 7 – Test custom sensitive information types

Always test custom sensitive information types before using them in policies. Otherwise, data loss or leakage may occur if the pattern is misconfigured.

1. You should still be logged into Client 1 VM (SC-401-CL1) as the **SC-401-CL1\admin** account, and you should be logged into Microsoft 365 as **Joni Sherman**.

1. In your task bar, search for `Notepad` in the search field. Select the **Notepad** app from the **Best match** section of the search.

1. In Notepad, enter:

    ``` text
    Employee ID: EMP123456 - Joni Sherman is absent because of the flu/influenza.
    ```

1. Select **File** > **Save As**.

1. Select **Documents** on the left side pane and enter `SickTestData.txt` as the **File name**, then select **Save**.

1. Close the Notepad window.

1. Back in **Microsoft Edge**, Microsoft Purview portal should still be open on the **Sensitive info types** page.

1. In the **Search** bar on the upper right, enter `Contoso` and press Enter.

1. Select **Contoso Employee IDs**.

1. Select **Test**.

1. On the **Upload file to test "Contoso Employee IDs"** flyout panel on the right, select **Upload file**.

1. Select **Documents** from the left pane, select the **SickTestData.txt** file, then select **Open**.

1. Select **Test** to start the analysis.

1. On the **Match results** page, review the matches, then select **Finish** to end the test.

1. Navigate back to **Sensitive info types** and search for `Contoso` again.

1. This time select the **Contoso Diseases List** sensitive info type, then select **Test**.

1. On the **Upload file to test "Contoso Diseases List"** flyout panel on the right, select **Upload file**.

1. Select **Documents** from the left pane, select the **SickTestData.txt** file, then select **Open**.

1. Select **Test** to start the analysis.

1. On the **Match results** page, review the matches, then select **Finish** to end the test.

You've successfully tested the two custom sensitive information types and validated that the search patterns work as expected.
