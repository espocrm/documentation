# API · TargetList

*As of v11.0.*

Target-list-specific operations. Target lists are otherwise managed with [CRUD](crud.md) and [related records](relationships.md) endpoints.

Targets are records linked to a target list through the target links: `accounts`, `contacts`, `leads`, `users`, plus many-to-many links to custom entity types of the *Person* and *Company* templates.

* [Listing opted-out targets](#listing-opted-out-targets)
* [Opting out a target](#opting-out-a-target)
* [Cancelling an opt-out](#cancelling-an-opt-out)
* [Unlinking all targets](#unlinking-all-targets)

### Listing opted-out targets

`GET TargetList/{id}/optedOut`

Returns targets opted out of the target list, of all target types, newest first.

Requires *read* access to the target list.

Supports the `offset` and `maxSize` query parameters.

Response example:

```json
{
    "total": 2,
    "list": [
        {
            "id": "{contact-id}",
            "name": "John Smith",
            "createdAt": "2026-11-20 10:15:00",
            "entityType": "Contact"
        },
        {
            "id": "{lead-id}",
            "name": "Jane Doe",
            "createdAt": "2026-10-02 08:40:00",
            "entityType": "Lead"
        }
    ]
}
```

### Opting out a target

`PUT TargetList/{id}/optedOut/{targetType}/{targetId}`

Opts out a target, e.g. `PUT TargetList/{id}/optedOut/Contact/{contact-id}`. Opted-out targets don't receive mass emails sent to the target list.

Requires *edit* access to the target list and *read* access to the target.

Returns `true`.

### Cancelling an opt-out

`DELETE TargetList/{id}/optedOut/{targetType}/{targetId}`

Requires *edit* access to the target list and *read* access to the target.

Returns `true`.

### Unlinking all targets

`POST TargetList/{id}/{link}/unlinkAll`

Unlinks all records of a target link from the target list, e.g. `POST TargetList/{id}/contacts/unlinkAll`.

Requires *edit* access to the target list.

Returns `true`.

### Errors

* 400 – the link is not a target link.
* 403 – no access, or the target type is not supported.
* 404 – the target list or the target does not exist.
