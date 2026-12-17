# API · DataPrivacy

*As of v11.0.*

### Erasing personal data

`POST DataPrivacy/{entityType}/{id}/erase`

Erases values of personal data fields of a record, e.g. to fulfill a GDPR erasure request. The same operation is available in the UI via the *View Personal Data* action of a record.

Erased values are set to empty. Email addresses and phone numbers are replaced with *ERASED:{id}* and marked as opted out. Erased values are also removed from the record's stream history.

Payload attributes:

* fieldList – fields to erase (array).

Payload example:

```json
{
    "fieldList": [
        "emailAddress",
        "phoneNumber",
        "addressStreet"
    ]
}
```

Returns `true`.

Requirements:

* the *Data Privacy* permission must not be set to *no*;
* edit access to the record;
* edit access to each of the fields;
* personal data must be enabled for the entity type (the *hasPersonalData* scope parameter), and each field must be marked as personal data (the *isPersonalData* field parameter).

### Errors

* 400 – no or bad *fieldList*.
* 403 – any of the requirements is not met.
* 404 – the record does not exist.
