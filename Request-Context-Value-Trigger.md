## Summary

This trigger's code is found in the `javasdk/src/main/java/com.veeva.vault.custom/triggers/ProductInitializeRequestContextValue.java` file. It is the first in the trigger order and is run before inserting and before updating a record. This trigger gets the Regions from all the Product records and adds them to the [Request Context](https://developer.veevavault.com/sdk/#request-context).

## Relevant SDK Documents

This trigger implements the `RecordTrigger` interface. More information about Record Triggers can be found at the [Record Trigger](https://developer.veevavault.com/sdk/#record-triggers) SDK document. A in-depth walk through of a sample record trigger can be found at the [Anatomy of a Record Trigger](https://developer.veevavault.com/sdk/#anatomy-of-a-record-trigger) SDK document.

## In-depth code walkthrough

This trigger's main business logic starts from line #25 onwards.

### Annotation

The class annotation (@RecordTriggerInfo) indicates that this class is a record trigger. This annotation specifics the name of the object that the trigger will run on as being that of `vsdk_product__c`. Additionally, it specifics that the trigger events as being `BEFORE_INSERT` and, `BEFORE_UPDATE` events. Lastly it defines that this will be the first trigger run on this object.

### Execute Method

To implement the `RecordTrigger` interface, the trigger class must have an execute method. 

For this trigger, the execute method first creates a string `example_type` which will be used later when setting values on the [Request Context Object](https://developer.veevavault.com/sdk/#request-context). 

Next, the trigger creates a hash map to store all the regions for all the product records: `Set<String> regions = VaultCollections.newSet();`.

Looping over the record changes for the current Record Context `recordTriggerContext` allows the trigger to fetch all the product records that have been created or updated for this object. This is done in line #36: `recordTriggerContext.getRecordChanges().stream().forEach`. While in the loop, the trigger fetches the region for the product(line #36) and adds it to the map created before: 

```
String regionId = recordChange.getNew().getValue("region__c", ValueType.STRING);
regions.add("'" + regionId + "'");
```

Lastly the trigger converts the regions hashmap to a string and creates a new [Request Context](https://developer.veevavault.com/sdk/#request-context) using it. 

```
String regionsToQuery = String.join (",",regions);
RequestContextObject requestContextObject = new RequestContextObject(regionsToQuery);
```

It then stamps the current time and example type on it and adds the newly created [Request Context](https://developer.veevavault.com/sdk/#request-context) object to the [Request context](https://developer.veevavault.com/sdk/#request-context).

```
requestContextObject.startTimestamp = String.valueOf(Instant.now().toEpochMilli());
requestContextObject.example_type = example_type;
RequestContext.get().setValue("requestContextObject", requestContextObject);
```

