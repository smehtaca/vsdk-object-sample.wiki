## Summary

This trigger's code is found in the `javasdk/src/main/java/com.veeva.vault.custom/triggers/ProductCreateRelatedCountryBrand.java` file. It first checks whether it is running in a request context or the local context. 

If in the local context, it retrieves all the regions from the record trigger context and uses the [Service Locator](https://repo.veevavault.com/javadoc/vault-sdk-api/19.3.0/docs/api/com/veeva/vault/sdk/api/core/ServiceLocator.html) class to fetch all countries for all product regions in the record. It then creates a Country Brand record for each country in the product's regions.

If the trigger is running in the request context, it will use the vSDK Country records from the request context.