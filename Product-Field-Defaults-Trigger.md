## Summary

This trigger's code is found in the `javasdk/src/main/java/com.veeva.vault.custom/triggers/ProductFieldDefaults.java` file. It is the second in the trigger order and is run before inserting a record. This trigger changes the record's internal name to be lowercase and contain the `BIORAD:` prefix. Additionally, it defaults the expected date of the product to be 1 week ahead if it is null. Lastly, it sets the user creating the record to be the reviewer.

## In-depth code walkthrough

This trigger's main business logic starts from line #19 onwards.

### Annotation

The class annotation (@RecordTriggerInfo) indicates that this class is a record trigger. This annotation specifics the name of the object that the trigger will run on as being that of `vsdk_product__c`. Additionally, it specifics that the trigger running on the `BEFORE_INSERT` event. Lastly it defines that this will be thesecond trigger run on this object.

### Execute Method

To implement the `RecordTrigger` interface, the trigger class must have an execute method. 

This trigger runs main logic runs in a loop over the records that have been just created:
```
for (RecordChange inputRecord : recordTriggerContext.getRecordChanges()) {
 ...
}
```
In this loop, it gets the name of the record and prepends the text `BIORAD:` to it and then sets it to be the internal name of the record:
```
String internalName = "BIORAD:" + inputRecord.getNew().getValue("name__v",ValueType.STRING).toLowerCase();
inputRecord.getNew().setValue("internal_name__c", internalName);
```
Then it checks if the expected date of the product is null and sets it to be a week in the future.
```
if (inputRecord.getNew().getValue("expected_date__c", ValueType.DATE) == null){
 inputRecord.getNew().setValue("expected_date__c", LocalDate.now().plusWeeks(1));
}
```
Lastly, it sets the reviewer of the record to be the user creating the record(The current user).
```
String currentUserId = RequestContext.get().getCurrentUserId();
inputRecord.getNew().setValue("reviewer__c", currentUserId);
```