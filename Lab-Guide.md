Hi! Welcome to this lab. 

This hands-on lab focuses on the integration between Microsoft Entra ID Entitlement Management and Azure Logic Apps, designed to enhance the extensibility of entitlement management workflows. Participants will gain practical experience in configuring and utilizing this integration to automate and streamline identity governance processes for more complex customer scenarios.

# Overview
## Lab Objectives

- Configure Microsoft Entra ID Entitlement Management:
<br> Learn how to set up entitlement management to manage access requests, approvals, and assignments effectively.<br><br>
- Set Up Azure Logic Apps: <br>
Understand how to create and configure Logic Apps that are connected to Entitlement Management to automate custom workflows, including approval chains & notifications.
<br>
<br>
- Integrate Custom Extensions: <br> Explore how to integrate custom extensions within Entra ID Entitlement Management using Logic Apps to trigger specific actions based on entitlement management events.

## Key Learning Points

- Learn how to enhance governance by integrating Logic Apps with entitlement management, providing seamless automation and tailored solutions for unique access management challenges that cannot be covered by standard workflows in the product.

- Examine two real-world scenarions that the instructors have faced in customer situations:
    1. **Advanced approval workflows**, which go beyond the three step approval available in the product based on pre-selected approvers. In this example approvers will be calculated automatically based on the organizational hierarchy.
    2. **Custom mail templates** as part of request workflows for access packages

## Who Should Try This
This lab is ideal for identity administrators, IT governance professionals, and security architects responsible for managing access workflows and maintaining compliance. Participants looking for practical experience in automating identity management tasks within Microsoft Entra ID Entitlement Management will gain significant value from this session.

## Why This Matters
Microsoft Entra ID Entitlement Management is a great product, however the built-in workflows sometimes offer to few capabilities to serve complex approval workflows or allow customers to send non-Microsoft branded mails out-of-the-box. Therefore, this lab examines how these requirements can be met by the product due to its great extensibility.


## Next Steps:

This lab is separated into three parts:

1. Lab Context & Preparation
2. Implementation of use case 1: Complex Approval Workflows
3. Implementation of use case 2: Custom mail templates


# Lab Context & Preparation

This section will outline the requirements to implement the use cases.


## Lab Architecture

In order to complete this lab the following components are required:

1. An Entra ID tenant with Global Admin permissions in the tenant
2. Office 365 E3 licenses as well as Entra Suite licenses (trial will also work) in the tenant
3. An Azure Subscription attached to the tenant with Owner permissions for the subscription 


## Preparation  - Add a resource group to the subscription

A resource group is necessary to create the logic apps later on. This can be achieved with the following steps.

1. Navigate to [https://portal.azure.com/#view/Microsoft_Azure_Billing/SubscriptionsBladeV2](https://portal.azure.com/#view/Microsoft_Azure_Billing/SubscriptionsBladeV2) in the browser
2. Select the available subscription
![AzurePass-VerifySub.jpg](img/AzurePass-VerifySub.jpg)
4. Navigate to "**Settings/Resource Groups**" and select "**Create**"
![CreateRG.jpg](img/CreateRG.jpg)
5. In the "**Create**" dialog, provide a speaking name like _**CustomExtensions**_ and select a region as location
![Sub-CreateRG.jpg](img/Sub-CreateRG.jpg)
6. Select "**Review & Create**" and finalize the deployment of the resource group


## Preparation - Register resource providers

The use cases require two resource providers - **Microsoft.Logic** and **Microsoft.Web**.

1. Navigate to [https://portal.azure.com/#view/Microsoft_Azure_Billing/SubscriptionsBladeV2](https://portal.azure.com/#view/Microsoft_Azure_Billing/SubscriptionsBladeV2) in the browser
3. Select the available subscription
![AzurePass-VerifySub.jpg](img/AzurePass-VerifySub.jpg)
4. Navigate to "**Settings/Resource Providers**" and search for "**Microsoft.Logic**" and select "**Register**"
![AzureSubRegisterResourceProvider.jpg](img/AzureSubRegisterResourceProvider.jpg)
5. Navigate to "**Settings/Resource Providers**" and search for "**Microsoft.Web**" and select "**Register**"
![RegisterMicrosoftWeb.jpg](img/RegisterMicrosoftWeb.jpg)


## Preparation - Add the Entra Suite license via trial (optional if you have the license already in your tenant)

1. Open [https://www.microsoft.com/en-us/security/business/identity-access/microsoft-entra-id-governance](https://www.microsoft.com/en-us/security/business/identity-access/microsoft-entra-id-governance) in the browser
2. Select "**Try for free**"
![IdentityGovernanceSignUp.jpg](img/IdentityGovernanceSignUp.jpg)
3. If required, sign in with the credentials for your Entra ID tenant
4. Ensure you are signed in with the correct account and continue the sign-up
![IGLic-EnsureAccount.jpg](img/IGLic-EnsureAccount.jpg)
5. Confirm the trial by selecting "**Try now**"
![IGA-TryNow.jpg](img/IGA-TryNow.jpg)
6. Select "**Continue**" to finish the sign-up
![IGA-ConfirmSignUp.jpg](img/IGA-ConfirmSignUp.jpg)
7. Navigate to the billing section of the **M365 Admin center** ([https://admin.microsoft.com/AdminPortal/Home#/licenses](https://admin.microsoft.com/AdminPortal/Home#/licenses)) and confirm there are Entra Suite licenses provisioned to the tenant
![IGA-CheckLicenses.jpg](img/IGA-CheckLicenses.jpg)


## Preparation finalized

Thanks for finalizing the lab setup. Now your lab is ready for the actual use case implementation. 

Let's start the implementation.


# Use Case 1 - Complex Approval Workflow

In Entitlement Management access package assignment request can only have 3 approval stages at max and approvers, except for the manager and a sponsor, cannot be calculated dynamically. In larger organizations, complex approval workflows that dynamically calculate approvers play an important role. Example given, approval based on a cost center ownership, or business unit ownership which the user is coming from, or even an approval from the manager and its skip-level manager.

All of this is achievable with custom extensions. In this lab a complex approval workflow will be examined that will ensure the manager of the assignment target as well as the skip-level manager of the assignment target need to approve the request. The approval needs to take place outside of entitlement management, since the engine can only work with static approvers itself. Logic Apps have some built-in connectors for approvals as well that will be leveraged here.

Let's start the configuration.


## Create a custom extension Logic App

A custom extension needs to be created in an Entitlement Management catalog, so that it can be used in an access package at differrent stages of the request workflow. Therefore, the following needs to be configured:

1. Visit [https://entra.microsoft.com](https://entra.microsoft.com) in the browser
2. If required, sign in with the credentials for your Entra ID tenant
3. Navigate to the "**Identity Governance/Entitlement Management**" section:
![MailNotifier-StartConfig.jpg](img/MailNotifier-StartConfig.jpg)
4. Since custom extensions live in an _access package catalog_, navigate to "**Catalogs**" and select the pre-existing "**General**" catalog
![MailNotifier-Catalog.jpg](img/MailNotifier-Catalog.jpg)
5. In the catalog, select "**Custom Extensions**"
![MailNotifier-Extensions1.jpg](img/MailNotifier-Extensions1.jpg)
6. Select "**Add a custom extension**"
7. In the custom extension wizard, provide a name and description for the extension and continue the wizard. Examples texts would be:
    - Name: _**Complex Approval Extension**_
    - Description: _**This extension will be used to server a complex approval flow.**_
![ComplexApproval-Extension-Basics.jpg](img/ComplexApproval-Extension-Basics.jpg)
8. As the extension type, select "**Request Workflow**" and continue
![MailNotifier-ExtensionType.jpg](img/MailNotifier-ExtensionType.jpg)
9. Select "**Launch and wait**" in the **extension configuration** section - this ensures the access package assignment request is not continued up until the point when a "**resume**" request is triggered by the extension. Additionally, switch "**Access package assignments expire**" to "**Number of days**" and "**Wait time (days)**" to "**14**" days
![ComplexApproval-Extension-LaunchAndWait.jpg](img/ComplexApproval-Extension-LaunchAndWait.jpg)
10. Create the logic app in the "**Details**" section, by selecting 
    - "**Yes**" in the "**Create logic app**" toggle
    - The subscription in the "**Subscription**" dropdown
    - The resource group created as part of the Azure Pass benefit preparation in the "**Resource Group**" dropdown
    - A speaking name like _**ComplexApprovalLogicApp**_ in the "**Logic App Name**" textbox
![ComplexApproval-Extension-Create.jpg](img/ComplexApproval-Extension-Create.jpg)
11. Press the "**Create logic app**" button and wait for the deployment to be finished
12. Once the logic app is created, confirm the deployment of the custom extension on the "**Review + create**" section by hitting the "**Create**" button
![ComplexApproval-Extension-Confirm.jpg](img/ComplexApproval-Extension-Confirm.jpg)


## Create an access package & connect it with the extension

The configuration of the extension was the foundation to connect it to an access package. Therefore, now the access package and its request workflow will be configured.

1. Navigate to the "**Access Package**" section of the "**General**" access package catalog and select "**New access package**"
![MailNotifier-CreateAP.jpg](img/MailNotifier-CreateAP.jpg)
2. Provide a "**Name**" and a "**Description**" for the new access package and continue the wizard
![ComplexApproval-AP-Basics.jpg](img/ComplexApproval-AP-Basics.jpg)
3. No resources are required for this lab, continue the wizard via **Next: Requests>**
4. In the "**Users who can request access**" section select "**For users in your directory**" and "**All users (including guests)**"
![MailNotifier-AP-Requestors.jpg](img/MailNotifier-AP-Requestors.jpg)
5. In the approval section set "**Require approval**" to "**No**" - the approval should happen outside of Entitlement Management.

    ![ComplexApproval-AP-Approval.jpg](img/ComplexApproval-AP-Approval.jpg)
6. In the "**Email Notifications**" section set "**Disable assignment emails**" to "**No**" - we only want to perform approval outside of Entitlement Management

    ![ComplexApproval-AP-MailNotifications.jpg](img/ComplexApproval-AP-MailNotifications.jpg)
7. In the "**Enable**" section set "**Enable new requests**" to "**Yes**" <br>
![MailNotifier-AP-EnableRequest.jpg](img/MailNotifier-AP-EnableRequest.jpg)
8. Continue the wizard by selecting "**Next: Requestor Information>**"
9. Continue the wizard by selecting "**Next: Lifecycle**". As part of the demo we do not need requestor information.
10. In the Lifecycle section
    - Set "**Access package assignments expire**" to "**Never**"
    - Set "**Require access reviews**" to "**No**"

    ![MailNotifier-AP-Lifecycle.jpg](img/MailNotifier-AP-Lifecycle.jpg)
11. Select "**Next: Rules>**" on the bottom to continue the wizard
12. In the "**Rules**" section - this is the most important section for custom extensions - select the stage "**Request is created**" and add the "**Complex Approval Extension**"
![ComplexApproval-AP-Rules.jpg](img/ComplexApproval-AP-Rules.jpg)
13. Continue the wizard by clicking on "**Next: Review + create>**"
14. On the "**Review + create**" section confirm the creation by clicking "**Create**"
![ComplexApproval-AP-Create.jpg](img/ComplexApproval-AP-Create.jpg)


## Prepare logic app identity

The approval flow in the logic app needs access to Microsoft Graph for two reasons:

1. It needs to fetch the organizational hierarchy of the requestor
2. It needs to resume the entitlement management request flow

Both of these actions will be triggered via a System-Assigned Managed Identity that requires permissions on Microsoft Graph.

1. Navigate to [https://portal.azure.com](https://portal.azure.com) in the browser
2. If required, sign in with the credentials for your Entra ID tenant
3. Search for "**Logic Apps**" in the top search bar and choose the previously created logic app "**ComplexApprovalLogicApp**"
4. Navigate to "**Settings/Identity**", turn on the system-assigned managed identity and click "**Save**" on the top of the screen.
![ComplexApproval-LogicApp-EnableMSI.jpg](img/ComplexApproval-LogicApp-EnableMSI.jpg)
5. Copy the object id of the managed identity, which is depicted after the creation since we will need it in the next step during the PowerShell script execution
![ComplexApproval-LogicApp-CopyMSIOID.jpg](img/ComplexApproval-LogicApp-CopyMSIOID.jpg)
6. Open PowerShell ISE as admin on the client and run the following script; confirm the download of the module as well as consent to the permissions. 
 
    ```powershell     
    Set-ExecutionPolicy -ExecutionPolicy Unrestricted
    Install-Module Microsoft.Graph.Authentication
    Install-Module Microsoft.Graph.Applications
    Install-Module Microsoft.Graph.Users
    Import-Module Microsoft.Graph.Authentication
    Import-Module Microsoft.Graph.Applications
    Import-Module Microsoft.Graph.Users
    
    Connect-MgGraph -scopes "Directory.Read.All,AppRoleAssignment.ReadWrite.All"
    
    $graphSP = Get-MgServicePrincipal -filter "appId eq '00000003-0000-0000-c000-000000000000'"
    $msiId = Read-host -Prompt "Past the previously copied object id of the managed identity"
    $params = @{
        principalId = $msiId
        resourceId = $graphSP.Id
        appRoleId = ($graphSP.appRoles | Where-Object {$_.Value -eq "Directory.Read.All"}).Id
    }

    $params1 = @{
        principalId = $msiId
        resourceId = $graphSP.Id
        appRoleId = ($graphSP.appRoles | Where-Object {$_.Value -eq "EntitlementManagement.ReadWrite.All"}).Id
    }
    
    New-MgServicePrincipalAppRoleAssignment -ServicePrincipalId $msiId -BodyParameter $params
    New-MgServicePrincipalAppRoleAssignment -ServicePrincipalId $msiId -BodyParameter $params1
    ```

7. Inject the object id of the managed identity when asked for by the script


## Configure logic app

Now we will configure the logic app for the two-step approval

>**IMPORTANT:** <br>
>Please also change the names of the action >steps as outlined below. Otherwise the app >cannot be saved.

1. Navigate to [https://portal.azure.com](https://portal.azure.com) in the browser
2. If required, sign in with the credentials for your Entra ID tenant 
3. Search for "**Logic Apps**" in the top search bar and choose the previously created logic app "**ComplexApprovalLogicApp**"
4. Start to "**Edit**" the logic app
![ComplexApproval-LogicApp-Edit.jpg](img/ComplexApproval-LogicApp-Edit.jpg)
5. "**Add an action**" under the "**false**" case under "**Condition 2**" and search for the "**HTTP action**"
![ComplexApproval-LogicApp-FetchFirstManager.jpg](img/ComplexApproval-LogicApp-FetchFirstManager.jpg)
6. Configure the "**HTTP action**" in the following way
    - **Name**: _Fetch first manager_
    - **URI**: <br> 
    
    ``` 
    https://graph.microsoft.com/v1.0/users/@{triggerBody()?['Assignment']?['Target']?['ObjectId']}?$expand=manager&$select=id,userPrincipalName,mail,manager
    ```
    - **Method**: Get
    - In the advanced parameters:
        - **Authentication Type**: Managed identity
        - **Managed Identity**: System-assigned managed identity
        - **Audience**: _https://graph.microsoft.com_
![FetchFirstManager.jpg](img/FetchFirstManager.jpg)
7. Below the action created in the step before, add another action of type "**Parse Json**"
![addParseJson.jpg](img/addParseJson.jpg)
8. Configure the "**Parse Json**" action in the following way
    - **Name**: _Parse first manager_
    - **Content**:<br> 
    
    ```
    @body('Fetch_first_manager')
    ```

    - **Schema**:<br> 

    ```javascript
    {
        "type": "object",
        "properties": {
            "id": {
                "type": "string"
            },
            "userPrincipalName": {
                "type": "string"
            },
            "mail": {
                "type": "string"
            },
            "manager": {
                "type": "object",
                "properties": {
                    "id": {
                        "type": "string"
                    },
                    "displayName": {
                        "type": "string"
                    },
                    "mail": {
                        "type": "string"
                    },
                    "userPrincipalName": {
                        "type": "string"
                    }
                }
            }
        }
    }

    ```


    ![ParseFirstManager.jpg](img/ParseFirstManager.jpg)
9.  Below the action created in the step before, add another action of type "**HTTP**"
![HttpSecond.jpg](img/HttpSecond.jpg)
10. Configure the "**HTTP action**" in the following way
    - **Name**: _Fetch skip-level manager_
    - **URI**:<br> 
    ```
    https://graph.microsoft.com/v1.0/users/@{body('Parse_first_manager')?['manager']?['id']}?$expand=manager&$select=id,userPrincipalName,mail,manager
    ```

    - **Method**: Get
    - In the advanced parameters:
        - **Authentication Type**: Managed identity
        - **Managed Identity**: System-assigned managed identity
        - **Audience**: _https://graph.microsoft.com_
![FetchSkipLevelManager.jpg](img/FetchSkipLevelManager.jpg)
11. Below the action created in the step before, add another action of type "**Parse Json**"
![ParseJsonSecondManager.jpg](img/ParseJsonSecondManager.jpg)
12. Configure the "**Parse Json**" action in the following way
    - **Name**: _Parse second manager_
    - **Content**: <br> 
    ``` 
    @body('Fetch_skip-level_manager')
    ```
    - **Schema**:<br>
    ```javascript
    {
        "type": "object",
        "properties": {
            "id": {
                "type": "string"
            },
            "userPrincipalName": {
                "type": "string"
            },
            "mail": {
                "type": "string"
            },
            "manager": {
                "type": "object",
                "properties": {
                    "id": {
                        "type": "string"
                    },
                    "displayName": {
                        "type": "string"
                    },
                    "mail": {
                        "type": "string"
                    },
                    "userPrincipalName": {
                        "type": "string"
                    }
                }
            }
        }
    }
    ```
    ![ParseSecondManager.jpg](img/ParseSecondManager.jpg)
13. Below the action created in the step before, add another action of type "**Condition**"
![ConditionToCheckForManagers.jpg](img/ConditionToCheckForManagers.jpg)
14. Configure the "**Condition**" actions in the following way
    - **Name**: _Check whether managers exist_
    - Add two conditions, both via an expression (fx symbol next to text field) and check whether they are "**equal**" to "**false**"
        - First "**Condition**" expression: <br> 
        ```
        empty(body('Parse_first_manager')?['manager']?['id'])
        ```
        - Second "**Condition**" expression:<br>
        ```
        empty(body('Parse_second_manager')?['manager']?['id'])
        ```
    ![ManagerCondition.jpg](img/ManagerCondition.jpg)
15. Add an action under the "**Check whether managers exist**" condition in the "**false**" branch of type "**HTTP**"
![HttpFalseManagerExistence.jpg](img/HttpFalseManagerExistence.jpg)
16. Configure the "**HTTP**" action in the following way
    - **Name**: _Cancel request if one of the requestors managers is empty_
    - **URI**:<br> 
    ```
    https://graph.microsoft.com/beta/identityGovernance/entitlementManagement/assignmentRequests/@{triggerBody()?['AccessPackageAssignmentRequestId']}/resume
    ```
    - **Method**: Post
    - **Body**: <br> 
    ```javascript 
    {
        "source": "TechConnect.MissingManager",
        "type": "microsoft.graph.accessPackageCustomExtensionStage.assignmentRequestCreated",
        "data": {
            "@@odata.type": "#microsoft.graph.accessPackageAssignmentRequestCallbackData",
            "stage": "assignmentRequestCreated",
            "customExtensionStageInstanceId": @{triggerBody()?['CustomExtensionStageInstanceId']},
            "customExtensionStageInstanceDetail": "Multi-stage approval is not possible since no manager was found on the requestors object. Please correct the HR data set.",
            "state": "canceled"
        }
    }
    ```

    - In the advanced parameters:
        - **Authentication Type**: Managed identity
        - **Managed Identity**: System-assigned managed identity
        - **Audience**: _https://graph.microsoft.com_
![CancelWithNoManagerBasic.jpg](img/CancelWithNoManagerBasic.jpg)
17. In the "**Settings**" tab of the "**HTTP**" action, disable the "**Asynchronous pattern**"
![DisableAsynchronousPattern.jpg](img/DisableAsynchronousPattern.jpg)
18. In the "**True**" branch of the "**Check whether managers exist**" condition, add an action of type "**Send approval email**"
![SendFirstApprovalMail.jpg](img/SendFirstApprovalMail.jpg)
19. Configure the "**Send approval email**" the following way:
    - **Name**: _Send approval mail to first manager_
    - **To**: <br> 
    ```
    @body('Parse_first_manager')?['manager']?['mail']
    ```
    - **Header Text**:<br> 
    ```
    Approval required for access package "@{triggerBody()?['AccessPackage']?['DisplayName']}"
    ```
    - **Selection Text**: <br> 
    ```
    Choose to approve the request
    ```
    - **Body**: <br>
    ```
    User "@{triggerBody()?['Assignment']?['Target']?['DisplayName']}" is requesting access to "@{triggerBody()?['AccessPackage']?['DisplayName']}"
    ```
    - **Use Only HTML Message**: Yes
    - **Show HTML Confirmation Dialog**: Yes
    - **Subject**: Approval Request
    - **User Options**: Approve, Reject

    ![FirstApprovalMail]("img/FirstApprovalMail.jpg")

20. Below the approval mail add an action of type "**Condition**"
![ConditionBelowApprovalMail.jpg](img/ConditionBelowApprovalMail.jpg)
21. Configure the "**Condition**" the following way:
    - **Name**: _Check first approval result_
    - Configure the condition as depicted
![ConfigurationOfConditionFirstManager.jpg](img/ConfigurationOfConditionFirstManager.jpg)
22. In the "**false**" branch of the "**Check first approval result**" add a new "**HTTP**" action and configure it in the following way
    - **Name**: _Deny request based on first manager denial_
    - **URI**: <br> 
    ``` 
    https://graph.microsoft.com/beta/identityGovernance/entitlementManagement/assignmentRequests/@{triggerBody()?['AccessPackageAssignmentRequestId']}/resume
    ```
    - **Method**: Post
    - **Body**: <br>
    ```javascript
    {
        "source": "TechConnect.DeniedByFirstManager",
        "type": "microsoft.graph.accessPackageCustomExtensionStage.assignmentRequestCreated",
        "data": {
            "@@odata.type": "#microsoft.graph.accessPackageAssignmentRequestCallbackData",
            "stage": "assignmentRequestCreated",
            "customExtensionStageInstanceId": @{triggerBody()?['CustomExtensionStageInstanceId']},
            "customExtensionStageInstanceDetail": "User '@{body('Parse_first_manager')?['manager']?['displayName']}' denied the request for approval during first manager approval.",
            "state": "denied"
        }
    }
    ```

    - In the advanced parameters:
        - **Authentication Type**: Managed identity
        - **Managed Identity**: System-assigned managed identity
        - **Audience**: _https://graph.microsoft.com_
![FirstManagerDenialCancellation.jpg](img/FirstManagerDenialCancellation.jpg)
23. In the "**Settings**" tab of the "**Deny request based on first manager denial**" HTTP action, disable the "**Asynchronous pattern**"

    ![disableAsynchronousPatternFirstManagerDenial.jpg](img/disableAsynchronousPatternFirstManagerDenial.jpg)

24. In the "**true**" branch of the "**Check first approval result**" action add a new action of type "**Send approval email**" and configure it the following way
    - **Name**: _Send approval email to second manager_
    - **To**: <br>
    ```
    @{body('Parse_second_manager')?['manager']?['mail']}
    ```
    - **Header Text**: <br>
    ```
    Skip-level manager approval required for access package "@{triggerBody()?['AccessPackage']?['DisplayName']}"
    ```
    - **Selection Text**: <br>
    ```
    Choose to approve the request
    ```
    - **Body**: <br>
    ```
    User "@{triggerBody()?['Assignment']?['Target']?['DisplayName']}" is requesting access to "@{triggerBody()?['AccessPackage']?['DisplayName']}". Manager '@{body('Parse_first_manager')?['manager']?['mail']}' already approved the request in the first instance.
    ```
    - **Use Only HTML Message**: Yes
    - **Show HTML Confirmation Dialog**: Yes
    - **Subject**: Approval Request
    - **User Options**: Approve, Reject
![SecondLevelApprovalMail.jpg](img/SecondLevelApprovalMail.jpg)
25. Below the "**Send approval email to second manager**" action, add a new "**Condition**" action and configure it the following way
    - **Name**: _Check second approval result_
    - Configure the condition as depicted (selectedOption needs to be the one from the second approval mail)
![CheckSecondApprovalResultCondition.jpg](img/CheckSecondApprovalResultCondition.jpg)
26. In the "**false**" branch of the "**Send approval email to second manager**" condition, add a new HTTP action and configure it the following way
    - **Name**: _Deny request based on second manager denial_
    - **URI**: <br>
    ```
    https://graph.microsoft.com/beta/identityGovernance/entitlementManagement/assignmentRequests/@{triggerBody()?['AccessPackageAssignmentRequestId']}/resume
    ```
    - **Method**: Post
    - **Body**: <br>
    ```javascript
    {
        "source": "TechConnect.DeniedBySecondManager",
        "type": "microsoft.graph.accessPackageCustomExtensionStage.assignmentRequestCreated",
        "data": {
            "@@odata.type": "#microsoft.graph.accessPackageAssignmentRequestCallbackData",
            "stage": "assignmentRequestCreated",
            "customExtensionStageInstanceId": @{triggerBody()?['CustomExtensionStageInstanceId']},
            "customExtensionStageInstanceDetail": "User '@{body('Parse_second_manager')?['manager']?['displayName']}' denied the request for approval during second manager approval.",
            "state": "denied"
        }
    }
    ```
    - In the advanced parameters:
        - **Authentication Type**: Managed identity
        - **Managed Identity**: System-assigned managed identity
        - **Audience**: _https://graph.microsoft.com_
![CancelRequestDeniedBySecondManager.jpg](img/CancelRequestDeniedBySecondManager.jpg)
27. In the "**Settings**" tab of the "**Deny request based on second manager denial**" action, disable the "**Asynchronous pattern**"

    ![AsynchronousPatternSecondManagerDenial.jpg](img/AsynchronousPatternSecondManagerDenial.jpg)

28. In the "**true**" branch of the "**Send approval email to second manager**" condition, add a new HTTP action and configure it the following way
    - **Name**: _Resume workflow based on second level approval_
    - **URI**": <br>
    ```
    https://graph.microsoft.com/beta/identityGovernance/entitlementManagement/assignmentRequests/@{triggerBody()?['AccessPackageAssignmentRequestId']}/resume
    ```
    - **Method**: Post
    - **Body**: <br>
    ```javascript
    {
        "source": "TechConnect.ApprovedByManagers",
        "type": "microsoft.graph.accessPackageCustomExtensionStage.assignmentRequestCreated",
        "data": {
            "@@odata.type": "#microsoft.graph.accessPackageAssignmentRequestCallbackData",
            "stage": "assignmentRequestCreated",
            "customExtensionStageInstanceId": @{triggerBody()?['CustomExtensionStageInstanceId']},
            "customExtensionStageInstanceDetail": "Approved by both managers. First level: @{body('Parse_First_manager')?['manager']?['displayName']}; Second level: @{body('Parse_Second_manager')?['manager']?['displayName']}"
        }
    }
    ```
    - In the advanced parameters:
        - **Authentication Type**: Managed identity
        - **Managed Identity**: System-assigned managed identity
        - **Audience**: _https://graph.microsoft.com_
![ResumeAfterAllApprovals.jpg](img/ResumeAfterAllApprovals.jpg)
29. In the "**Settings**" tab of the "**Resume workflow based on second level approval**" action, disable the "**Asynchronous pattern**"
![ResumeAfterAllApprovalsAsynchronousPattern.jpg](img/ResumeAfterAllApprovalsAsynchronousPattern.jpg)
30. "**Save**" the logic app on the top of the editor


## Prepare test users

For the test of our logic app we need three users in the tenant. The following script relies on a Microsoft generated tenant that contains pre-provisioned user data.

> **Important:** <br>
> If your tenant is your on one, just create three users (User A, B, C), assign them a license and make User B manager of User A and User C manager of user B.

1. Open PowerShell as an administrator
2. Execute the following script and provide a strong password in the password prompt.

```powershell
Import-module Microsoft.Graph.Authentication
Import-Module Microsoft.Graph.Applications
Import-Module Microsoft.Graph.Users
  
Connect-MgGraph -Scopes User-PasswordProfile.ReadWrite.All 
  
$u = Get-Mguser -Filter "mailNickName eq 'ChristieC'" -Property "Id,DisplayName,UserPrincipalName" -ExpandProperty manager
$m1 = Get-Mguser -UserId $u.Manager.Id -Property "Id,DisplayName,UserPrincipalName" -ExpandProperty manager
$m2 = Get-Mguser -UserId $m1.Manager.Id -Property "Id,DisplayName,UserPrincipalName" -ExpandProperty manager
  
Write-Host "User: '$($u.UserPrincipalName)'; DisplayName: $($u.DisplayName)"
Write-Host "Manager 1: '$($m1.UserPrincipalName)'; DisplayName: $($m1.DisplayName)"
Write-Host "Manager 2: '$($m2.UserPrincipalName)'; DisplayName: $($m2.DisplayName)"
  
$pwd = Read-host "User Password:"
$params = @{
	passwordProfile = @{
		forceChangePasswordNextSignIn = $false
		password = $pwd
	}
}
  
update-mguser -userId $u.Id -body $params
update-mguser -userId $m1.Id -body $params
update-mguser -userId $m2.Id -body $params 

```

![PowerShellTestUsers.jpg](img/PowerShellTestUsers.jpg)

> **IMPORTANT**: The script outputs the username to be used for the test, please copy them and save them somewhere.


## Test the solution

To test this implementation there will be three test cases.

### Test Case 1 - first manager denies

1. Sign-in to [https://myaccess.microsoft.com](https://myaccess.microsoft.com) as the user (from the PowerShell output)
2. Request the access package "**Complex Approval Flow**" created in the very beginning of this use case
![ComplexApproval-TestDenial1.jpg](img/ComplexApproval-TestDenial1.jpg)
3. Sign-in to [https://outlook.office.com](https://outlook.office.com) as **Manager 1** (from the PowerShell output) and "**Reject**" the request in the mail that should be in the inbox
![ComplexApproval-Denied2.jpg](img/ComplexApproval-Denied2.jpg)
4. Visit the [https://myaccess.microsoft.com](https://myaccess.microsoft.com) page as the user again and check the request history, in there will be a "**Denied**" request and you will see as reason the reason provided in the condition action "**Check first approval result**"
![ComplexApproval-Denied3.jpg](img/ComplexApproval-Denied3.jpg)
        
### Test Case 2 - all managers approve

1. Sign-in to [https://myaccess.microsoft.com](https://myaccess.microsoft.com) as the user (from the PowerShell output)
2. Request the access package "**Complex Approval Flow**" created in the very beginning of this use case
![ComplexApproval-TestDenial1.jpg](img/ComplexApproval-TestDenial1.jpg)
3. Sign-in to [https://outlook.office.com](https://outlook.office.com) as **Manager 1** (from the PowerShell output) and "**Approve**" the request in the mail that should be in the inbox
![ComplexApproval-DenySecondManager1.jpg](img/ComplexApproval-DenySecondManager1.jpg)
4. Sign-in to [https://outlook.office.com](https://outlook.office.com) as **Manager 2** (from the PowerShell output) and "**Approve**" the request in the mail that should be in the inbox
![SecondManagerApproved.jpg](img/SecondManagerApproved.jpg)
5. Visit the [https://myaccess.microsoft.com](https://myaccess.microsoft.com) page as the user again and check the request history, in there will be a "**Delivered**" request and you will see as reason the reason that both managers approved
![ApprovedRequestHistory.jpg](img/ApprovedRequestHistory.jpg)

>**Important**: <br>
> The history entry contains a stage that outlines the request is auto-approved. This is the case because the native request engine of Entitlement Management runs without an approval in this scenario - we delegated the approval to the extension.


## Verification as an admin

The above test cases were validated based on output the user sees. But there is also the chance as an admin to see the stages of the request flow and also the extensions

### Check requests in Entitlement Management

1. Sign-in to [https://entra.microsoft.com](https://entra.microsoft.com) as administrator
2. Visit "**Entitlement Management/Access packages**" and select the access package created for the complex approval use case
![RequestHistoryinELM1.jpg](img/RequestHistoryinELM1.jpg)
3. In the access package navigate to "**Requests**" and select one of the requests and click on "**Custom extension instances**"
![RequestHistoryinELM2.jpg](img/RequestHistoryinELM2.jpg)
4. The details of the instance will provide insights how the logic app answered the extension call
![RequestHistoryinELM3.jpg](img/RequestHistoryinELM3.jpg)


### Verification of extension calls in logic apps

So far we have only verified that the custom mail templates are send out. In terms of troubleshooting we can also look at the logic app itself to see the runs of the logic app and with which input parameters the extension was called by the Entitlement Management Service.

1. Navigate to [https://portal.azure.com](https://portal.azure.com) as Global admin
2. Search for "**Logic Apps**" in the search bar and select the "**ComplexApprovalLogicApp**"
![VerifyLogicAppRunsApproval.jpg](img/VerifyLogicAppRunsApproval.jpg)
3. In the logic app, navigate to one of the executions
![LogicAppApprovalExecution.jpg](img/LogicAppApprovalExecution.jpg)
4. In the execution we can see details on how each step was evaluated by selecting the actions
![LogicAppApprovalExecutionDetails.jpg](img/LogicAppApprovalExecutionDetails.jpg)


### Use Case 1 - Summary
Congratulations & thanks for completing use case 1. This use case gave you insights how to achieve custom approval workflows outside of Entitlement Management to cover for more complex customer scenarios for approvals.

Let's move on to Use Case 2 ...


# Use Case 2: Custom mail templates within request workflows 

This use case focuses on the requirement for **mail templates** which are non-Microsoft branded within the varios stages of request workflows in Entitlement Management. This section will target the following aspects:

1. Create a "**Custom Extension**" in Entitlement Management, including the connected "**Logic App**"
2. Create an "**Access Package**" in which the custom extension will be leveraged at various stages
3. Implement the "**Logic App**" to send custom mail templates from a shared mailbox
4. Test the configuration
5. Verify test results


## Create a shared mailbox to send notifications from

In order to send custom mail notifications not from a personal, but a shared mailbox we have to create one upfront.

1. Navigate to the Exchange admin center via [https://admin.cloud.microsoft/exchange#/mailboxes](https://admin.cloud.microsoft/exchange#/mailboxes) in the browser
2. If required, sign in with the credentials for your Entra ID tenant
3. Select "**Add a shared mailbox**"
![MailNotifier-SharedMBX-Add.jpg](img/MailNotifier-SharedMBX-Add.jpg)
4. On the fly-out fill all relevant attributes
![MailNotifier-SharedMBX-FlyOut.jpg](img/MailNotifier-SharedMBX-FlyOut.jpg)
5. Search for the shared mailbox and select it
![MailNotifier-SharedMBX-Search.jpg](img/MailNotifier-SharedMBX-Search.jpg)
6. Navigate to the "**Delegation**" section on the fly-out and add your administrative account to the "**Read and manage**" and "**Send as**" permissions
![MailNotifier-SharedMbx-Delegated.jpg](img/MailNotifier-SharedMbx-Delegated.jpg)


## Create a Custom Extension & Logic App

A **Custom Extension** needs to be created in an Entitlement Management **Catalog**, so that it can be used in an **Access Package** at differrent stages of the request workflow. Therefore, the following needs to be configured:

1. Visit [https://entra.microsoft.com](https://entra.microsoft.com) in the browser
2. If required, sign in with the credentials for your Entra ID tenant
3. Navigate to the "**Identity Governance/Entitlement Management**" section:
![MailNotifier-StartConfig.jpg](img/MailNotifier-StartConfig.jpg)
4. **Custom Extensions** live in an **Access Package Catalog**, navigate to "**Catalogs**" and select the pre-existing "**General**" catalog
![MailNotifier-Catalog.jpg](img/MailNotifier-Catalog.jpg)
5. In the catalog, select "**Custom Extensions**"
![MailNotifier-Extensions1.jpg](img/MailNotifier-Extensions1.jpg)
6. Select "**Add a custom extension**"
7. In the custom extension wizard, provide a name and description for the extension and continue the wizard. Example texts would be:
    - Name: _Mail Notifier Extension_
    - Description: _This custom extension will be used to trigger custom mail templates_
8. In the **Extension Type** section, select "**Request Workflow**" and continue
![MailNotifier-ExtensionType.jpg](img/MailNotifier-ExtensionType.jpg)
9. Select "**Launch and continue**" in the **extension configuration** section
![MailNotifier-Config.jpg](img/MailNotifier-Config.jpg)
10. Create the logic app in the **details** section, by selecting 
    - "**Yes**" in the "**Create logic app**" toggle
    - Select your subscription in the "**Subscription**" dropdown
    - The resource group created as part of the  preparation in the "**Resource Group**" dropdown
    - A speaking name like _MailNotififerLogicApp_ in the "**Logic App Name**" textbox
    ![MailNotifier-LogicAppCreate.jpg](img/MailNotifier-LogicAppCreate.jpg)
11. Press the "**Create logic app**" button and wait for the deployment to be finished
12. Once the logic app is created, confirm the deployment of the custom extension on the "**Review + create**" section
![MailNotifier-ConfirmExtension.jpg](img/MailNotifier-ConfirmExtension.jpg)


## Create an access package & connect it with the extension

The configuration of the extension was the foundation to connect it to an access package. Therefore, now the access package and its request workflow will be configured.

1. Navigate to the "**Access Package**" section of the "**General**" access package catalog and select "**New access package**"
![MailNotifier-CreateAP.jpg](img/MailNotifier-CreateAP.jpg)
2. Provide a **Name** and a **Description** for the new access package and continue the wizard
![MailNotifier-AP-General.jpg](img/MailNotifier-AP-General.jpg)
3. No resources are required for this lab, continue the wizard via "**Next: Requests>**"
4. In the "**Users who can request access**" section, select "**For users in your directory**" and "**All users (including guests)**"
![MailNotifier-AP-Requestors.jpg](img/MailNotifier-AP-Requestors.jpg)
5. In the approval section
    - Set "**Require approval**" to "**Yes**"
    - Set "**Require requestor justification**" to "**Yes**"
    - Set "**How many stages**" to "**1**"
    - Select "**Choose specific approvers**" as "**First Approver**" and select your admin account as the approver
    - Set "**Decision must be made in how many days?**" to "**14**"
    - Set "**Require approver justification**" to "**Yes**"
![MailNotifier-AP-ApprovalSettings.jpg](img/MailNotifier-AP-ApprovalSettings.jpg)
6. In the "**Email Notifications**" section set "**Disable assignment emails**" to "**Yes**"
![MailNotifier-AP-DisableMails.jpg](img/MailNotifier-AP-DisableMails.jpg)
7. In the "**Enable**" section set "**Enable new requests**" to "**Yes**"
![MailNotifier-AP-EnableRequest.jpg](img/MailNotifier-AP-EnableRequest.jpg)
8. Continue the wizard by selecting "**Next: Requestor Information>**"
9. Continue the wizard by selecting "**Next: Lifecycle**". As part of the demo we do not need requestor information.
10. In the Lifecycle section
    - Set "**Access package assignments expire**" to "**Never**"
    - Set "**Require access reviews**" to "**No**"
![MailNotifier-AP-Lifecycle.jpg](img/MailNotifier-AP-Lifecycle.jpg)
11. Select "**Next: Rules>**" on the bottom to continue the wizard
12. In the "**Rules**" section - this is the most important section for custom extensions - select the depicted stages and choose as extension the previously created "**Mail Notifier Extension**"
![MailNotifier-Extensions22.jpg](img/MailNotifier-Extensions22.jpg)
13. Continue the wizard by clicking on "**Next: Review + create>**"
14. On the "**Review + create**" section confirm the creation by clicking "**Create**"
![MailNotifier-AP-Create.jpg](img/MailNotifier-AP-Create.jpg)


## Configure logic app

As of now we have configured the extension to be connected to an access package, but we have not yet configured the logic app that is responsible for sending the custom mail notifications. This is part of the following tasks.

1. Navigate to [https://portal.azure.com](https://portal.azure.com) in the browser
2. If required, sign in with the credentials for your Entra ID tenant
3. Search for "**Logic Apps**" in the top search bar and choose the previously created logic app "**MailNotifierLogicApp**"
4. Start to "**Edit**" the logic app
![MailNotifier-LogicApp-Edit.jpg](img/MailNotifier-LogicApp-Edit.jpg)
5. Click on the "**+**" icon under the "**false**" part in "**Condition 2**" and select "**Add a action**"
![MailNotifier-LogicApp-Switch1.jpg](img/MailNotifier-LogicApp-Switch1.jpg)
6. Search for "**switch**" and select the in-app "**Switch**" action and select it
![MailNotifier-LogicApp-Switch2.jpg](img/MailNotifier-LogicApp-Switch2.jpg)
7. Once the switch action is integrated, add a case for each potential stage in the request flow:

 This can be achieved by selecting "**Add a case**" multiple times 
 ![MailNotifier-LogicApp-AddCase.jpg](img/MailNotifier-LogicApp-AddCase.jpg)
 
 and configuring it in the following way with the appropriate values as outlined above - please also adjust the names on the top of each case.

| Switch value | Name |
| --------- | --------- |
|assignmentRequestGranted|Request Granted|
|assignmentRequestCreated|Request Created|
|AssignmentRemoved|Assignment removed|
|assignmentRequestApproved|Request approved|

 ![MailNotifier-LogicApp-CaseExample1.jpg](img/MailNotifier-LogicApp-CaseExample1.jpg)
 After adding a case for each of the status above, the logic app should look like this:
![LogicApp-MailNotifier-AllCases.jpg](img/LogicApp-MailNotifier-AllCases.jpg)
8. Configure the attribute to be checked as part of the switch condition by configuring the "**Switch**" action
![MailNotifier-LogicApp-ConfigureSwitchCondition.jpg](img/MailNotifier-LogicApp-ConfigureSwitchCondition.jpg)
In this action change the name to _Check workflow stage_ and select insert data from a previous step via the highlighted button:
![MailNotifier-LogicApp-SwitchStage.jpg](img/MailNotifier-LogicApp-SwitchStage.jpg)
9. The data to be chosen is "**Stage**" from the "**manual**" step
![MailNotifier-LogicApp-StageSwitch.jpg](img/MailNotifier-LogicApp-StageSwitch.jpg)
10. In each **case**, add the following action via the "**Add action**" menu in the switch option
    - Search for _Send an email from_ and select the "**Send an email from a shared mailbox (v2)**" action from the Office 365 Outlook connector
    - Once prompted, sign-in as Global Admin
    ![MailNotifier-LogicApp-CredentialPrompt.jpg](img/MailNotifier-LogicApp-CredentialPrompt.jpg)
    - In case you receive an error message
        ![MailNotifier-LogicApp-ErrorMessageSignIn.jpg](img/MailNotifier-LogicApp-ErrorMessageSignIn.jpg)
        - Navigate in a separate tab to [https://portal.azure.com/#view/Microsoft_Azure_Billing/SubscriptionsBladeV2](https://portal.azure.com/#view/Microsoft_Azure_Billing/SubscriptionsBladeV2)
        - Open the subscription and navigate to "**Settings/Resource Provider**" and search for "**Microsoft.Web**", select it and click "**Register**" and wait for the registration to finish and try the sign-in in the other tab again
        ![MailNotifier-LogicApp-ResourceProviderRegistration.jpg](img/MailNotifier-LogicApp-ResourceProviderRegistration.jpg)
    - Sign in with the admin account (++++@lab.CloudCredential(TCLAB405CredPool).AdministrativeUsername++++)
    ![MailNotifier-LogicApp-SignInAdmin.jpg](img/MailNotifier-LogicApp-SignInAdmin.jpg)
    - In the parameters section of the action set the following values:
        - "**Name**" of the action is dependent on the switch case

| Switch value | Name |
|:---------|:---------|
| assignmentRequestGranted   |Request granted notification|
| assignmentRequestCreated   |Request created notification|
| AssignmentRemoved   |Assignment removed notification|
| assignmentRequestApproved  |Request approved notification|

<br>

- "**Original Mailbox Address**" must be the mail address of the shared mailbox created before
- "**To**" should be set to your personal  mail address
- "**Subject**" should be set to <br> 

```
Custom Template - @{triggerBody()?['Stage']}
```
- "**Body**" should be set based on the switch value (please toggle the **code view** first so that the HTML bar is greyed out before copying the below values)

![MailNotifierToggleCodeView.jpg](img/MailNotifierToggleCodeView.jpg)

| Switch value | Mail body |
|:---------|:---------|
| assignmentRequestGranted   |  `<p class=\"editor-paragraph\">Hello,</p><br><p class=\"editor-paragraph\">this is a custom mail template. The request for access package '@{triggerBody()?['AccessPackage']?['DisplayName']}' for user '@{triggerBody()?['Assignment']?['Target']?['DisplayName']}' was granted. Request status is now: @{triggerBody()?['Stage']}</p><br><p class=\"editor-paragraph\">This is a custom mail template, non Microsoft branded.</p>`   |
| assignmentRequestCreated   |  `<p class=\"editor-paragraph\">Hello,</p><br><p class=\"editor-paragraph\">this is a custom mail template. The request for access package '@{triggerBody()?['AccessPackage']?['DisplayName']}' for user '@{triggerBody()?['Assignment']?['Target']?['DisplayName']}' was created. Request status is now: @{triggerBody()?['Stage']}</p><br><p class=\"editor-paragraph\">This is a custom mail template, non Microsoft branded.</p>`   |
| assignmentRemoved   |  `<p class=\"editor-paragraph\">Hello,</p><br><p class=\"editor-paragraph\">this is a custom mail template. The request for access package '@{triggerBody()?['AccessPackage']?['DisplayName']}' for user '@{triggerBody()?['Assignment']?['Target']?['DisplayName']}' was removed. Request status is now: @{triggerBody()?['Stage']}</p><br><p class=\"editor-paragraph\">This is a custom mail template, non Microsoft branded.</p>`   |
| assignmentRequestApproved  |  `<p class=\"editor-paragraph\">Hello,</p><br><p class=\"editor-paragraph\">this is a custom mail template. The request for access package '@{triggerBody()?['AccessPackage']?['DisplayName']}' for user '@{triggerBody()?['Assignment']?['Target']?['DisplayName']}' was approved. Request status is now: @{triggerBody()?['Stage']}</p><br><p class=\"editor-paragraph\">This is a custom mail template, non Microsoft branded.</p>`   |

<br>

This results in the following configuration for **one** of the actions:
        
![MailNotifier-LogicApp-SendSharedMail.jpg](img/MailNotifier-LogicApp-SendSharedMail.jpg)
        
Overall, the logic app will look like this once each **Switch** case is configured

![MailNotifier-LogicApp-FinalConfig.jpg](img/MailNotifier-LogicApp-FinalConfig.jpg)
11. "**Save**" the logic app


## Test the setup

The setup for the custom mail templates in Entitlement Management Request Flows has now been finished. Testing can now start.

1. Navigate to [https://entra.microsoft.com](https://entra.microsoft.com) in the browser
2. Navigate to the "**Users**" blade and select one of the users
![MailNotifier-UserPrep.jpg](img/MailNotifier-UserPrep.jpg)
3. In the user blade, reset the password of the user and take note of the password as well as the UPN of the user.
![MailNotifier-UserPrep-ResetPwd.jpg](img/MailNotifier-UserPrep-ResetPwd.jpg)
4. Open an in-private browser window and visit [https://myaccess.microsoft.com](https://myaccess.microsoft.com) with the credentials of the account for which the password has been resetin step 3
![MailNotifier-SignInAsUser.jpg](img/MailNotifier-SignInAsUser.jpg)
5. Navigate to the "**Access Packages**" blade and "**Request**" the access package that was previously created
![MailNotifier-ELM-Request.jpg](img/MailNotifier-ELM-Request.jpg)
6. Once the request is submitted, the *first* mail should be in your personal Microsoft inbox that informs that an assignment request was *created*
![MailNotifier-Test-RequestCreated.jpg](img/MailNotifier-Test-RequestCreated.jpg)
7. Since the request requires approval, visit [https://myaccess.microsoft.com](https://myaccess.microsoft.com) and sign-in as the admin account (which was set as approver of the access package) and approve the request
<br><br>
>**IMPORTANT**: Since we disabled all Microsoft mail notifications in the access package, no approval mail was send to the approver of the access package. This is intentionally - we covered custom approval flows in the other use case.

![MailNotifier-Test-ApproveRequest.jpg](img/MailNotifier-Test-ApproveRequest.jpg)

![MailNotifier-Test-Approve1.jpg](img/MailNotifier-Test-Approve1.jpg)
8. Once approval was performed, there will be *two* additional custom mails in your inbox, since the request is now "**approved**" and "**granted**"
![MailNotifier-Test-Approved.jpg](img/MailNotifier-Test-Approved.jpg)
![MailNotifier-Test-Granted.jpg](img/MailNotifier-Test-Granted.jpg)
9. Sign-in again to [https://myaccess.microsoft.com](https://myaccess.microsoft.com) as the user from step 3 and remove the access package.
![MailNotifier-Test-RemoveAccess.jpg](img/MailNotifier-Test-RemoveAccess.jpg)
10. Removal of the access package will trigger another custom mail as part of the request flow to the mail address named in the Logic App
![MailNotifier-Test-Removal.jpg](img/MailNotifier-Test-Removal.jpg)



### Verification of extension calls in logic apps

So far we have only verified that custom mails are received. In terms of troubleshooting, from an administrative perspective, we can also look at the Logic App itself to see the runs of the Logic App and with which input parameters the extension was called by the Entitlement Management Service.

1. Navigate to [https://portal.azure.com](https://portal.azure.com) with the administrative account of your tenant
2. Search for "**Logic Apps**" in the search bar and select the "**MailNotifierLogicApp**"
![MailNotifier-Verification-LogicApp.jpg](img/MailNotifier-Verification-LogicApp.jpg)
3. In the Logic App navigate to one of the executions
![MailNotifier-LogicApp-Runs.jpg](img/MailNotifier-LogicApp-Runs.jpg)
4. In the execution details we can see details on how each step was evaluated by selecting one of the actions
![MailNotifier-Test-LogicAppEvaluations.jpg](img/MailNotifier-Test-LogicAppEvaluations.jpg)


## Use Case 2 - Summary
Congratulations & thanks for completing use case 2. This use case gave you insights how to achieve customer branded mails as part of access package assignment requests and attach them to different stages of the request flow.


# Congratulations

Congrats you made it. Thank you for participating in this lab.


