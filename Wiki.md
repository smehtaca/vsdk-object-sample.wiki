This wiki is meant to accompany the object sample code and to offer a high level overview of the code. This code sample demonstrates the use of triggers and actions in Veeva Java SDK.

## Prerequisites

Please follow the Veeva SDK Getting started guide to get setup. It can be found [here](https://developer.veevavault.com/sdk/#getting-started). 

## Getting Started

1. Clone or download the code sample from [here](https://github.com/veeva/vsdk-object-sample). This can be done using a git client such as Github Desktop or via the command line.

2. Open project in Intellij IDEA 

## Triggers

There are 6 different triggers found in this code sample. More information regarding triggers can in the [SDK documents](https://developer.veevavault.com/sdk/#triggers). The triggers in this example are all record triggers. More information about Record Triggers can be found at the [Record Triggers SDK document](https://developer.veevavault.com/sdk/#record-triggers).

### Request Context Value Trigger

This trigger's code is found in the `javasdk/src/main/java/com.veeva.vault.custom/triggers/ProductInitializeRequestContextValue.java` file. It is the first in the trigger order and is run before inserting and before updating a record. This trigger gets the Regions from all the Product records and adds them to the [Request Context](https://developer.veevavault.com/sdk/#request-context).

### Product Field Defaults Trigger

This trigger's code is found in the `javasdk/src/main/java/com.veeva.vault.custom/triggers/ProductFieldDefaults.java` file. It is the second in the trigger order and is run before inserting a record. This trigger changes the record's internal name to be lowercase and contain the `BIORAD:` prefix. Additionally, it defaults the expected date of the product to be 1 week ahead if it is null. Lastly, it sets the user creating the record to be the reviewer.

### Product Field Validations Trigger

This trigger's code is found in the `javasdk/src/main/java/com.veeva.vault.custom/triggers/ProductFieldValueValidations.java` file. It is the third in the trigger order and is run before inserting or updating a record. This trigger runs after the Product Field Defaults trigger and verifies that the Expected Date value is set to a default by that trigger. It first checks whether it is running in a request context or the local context. 

If in the local context, it retrieves all the regions from the record trigger context and uses the [Service Locator](https://repo.veevavault.com/javadoc/vault-sdk-api/19.3.0/docs/api/com/veeva/vault/sdk/api/core/ServiceLocator.html) class to fetch all countries for all product regions in the record. Then it validates if the `regionId` of the new input record is not null and has countries associated with it. If it does not it throws an `OPERATION_NOT_ALLOWED: The vSDK Region does not have any associated vSDK Countries.` error. Additionally, it validates if the expected date of the record to be today or before today when the product is in a pending or null state. 

If the trigger is running in the request context, it will use the vSDK Country records from the request context.

### Product Required Fields

This trigger's code is found in the `javasdk/src/main/java/com.veeva.vault.custom/triggers/ProductRequiredFields.java` file. It is the fourth in the trigger order and is run before inserting or updating a record. This trigger verifies that the compound id field is set. If not, it throws the `OPERATION_NOT_ALLOWED: Compound ID is required.` error.

### Product Create Related Country Brand Trigger

This trigger's code is found in the `javasdk/src/main/java/com.veeva.vault.custom/triggers/ProductCreateRelatedCountryBrand.java` file. It first checks whether it is running in a request context or the local context. 

If in the local context, it retrieves all the regions from the record trigger context and uses the [Service Locator](https://repo.veevavault.com/javadoc/vault-sdk-api/19.3.0/docs/api/com/veeva/vault/sdk/api/core/ServiceLocator.html) class to fetch all countries for all product regions in the record. It then creates a Country Brand record for each country in the product's regions.

If the trigger is running in the request context, it will use the vSDK Country records from the request context.

## Actions

The action found in this code sample is a user record action. The SDK documents provide in-depth information regarding [Actions](https://developer.veevavault.com/sdk/#actions) and [User Record Actions](https://developer.veevavault.com/sdk/#record-actions).

### Change Owner Action

This action's code is found in the `javasdk/src/main/java/com.veeva.vault.custom/actions/vSDKChangeOwnerUserAction.java` file. It sets the owner of the product to be the current user and sets the current user to be the owner of all the country brand records for all the countries in the product's regions.




