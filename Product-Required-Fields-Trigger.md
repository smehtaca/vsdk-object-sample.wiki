## Summary

This trigger's code is found in the `javasdk/src/main/java/com.veeva.vault.custom/triggers/ProductRequiredFields.java` file. It is the fourth in the trigger order and is run before inserting or updating a record. This trigger verifies that the compound id field is set. If not, it throws the `OPERATION_NOT_ALLOWED: Compound ID is required.` error.
