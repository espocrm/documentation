# API · Meeting / Call

*As of v11.0.*

Event-specific operations of the *Meeting* and *Call* entity types: sending invitations and cancellations to attendees, and setting the current user's acceptance status. The endpoints are the same for both entity types; replace `{entityType}` with `Meeting` or `Call`.

Attendees are records linked through the `users`, `contacts` and `leads` links.

* [Sending invitations](#sending-invitations)
* [Sending a cancellation](#sending-a-cancellation)
* [Setting the acceptance status](#setting-the-acceptance-status)

### Sending invitations

`POST {entityType}/{id}/sendInvitations`

Sends invitation emails to attendees.

Payload attributes:

* targets – attendees to send to (optional); an array of objects with *entityType* and *id*.

Without *targets*, invitations are sent to all attendees whose acceptance status is *None*, i.e. who haven't responded yet. With *targets*, they're sent only to the listed attendees.

Payload example:

```json
{
    "targets": [
        {"entityType": "Contact", "id": "{contact-id}"},
        {"entityType": "User", "id": "{user-id}"}
    ]
}
```

Returns IDs of attendees an invitation was sent to:

```json
{
    "ids": ["{contact-id}", "{user-id}"]
}
```

Notes:

* Attendees without an email address are skipped. An email address is used only once.
* The acceptance status of each recipient is reset to *None*.
* If sending to an attendee fails, the attendee is skipped and isn't included in *ids*.
* Emails are sent with the current user's SMTP settings, or with the system SMTP if the *eventInvitationForceSystemSmtp* config parameter is enabled.

Requirements:

* access to the entity type scope;
* *edit* access to the record;
* the event must not be held or not held (statuses from the *completedStatusList* and *canceledStatusList* scope parameters).

### Sending a cancellation

`POST {entityType}/{id}/sendCancellation`

Sends cancellation emails to attendees.

Payload attributes:

* targets – attendees to send to (optional); an array of objects with *entityType* and *id*.

Without *targets*, cancellations are sent to all attendees. With *targets*, they're sent only to the listed attendees.

Payload example:

```json
{
    "targets": [
        {"entityType": "Contact", "id": "{contact-id}"}
    ]
}
```

Returns IDs of attendees a cancellation was sent to:

```json
{
    "ids": ["{contact-id}"]
}
```

The notes for sending invitations apply here too.

Requirements:

* access to the entity type scope;
* *edit* access to the record;
* the event must be not held (a status from the *canceledStatusList* scope parameter).

### Setting the acceptance status

`PUT {entityType}/{id}/acceptanceStatus`

Sets the acceptance status of the current user.

Payload attributes:

* status – `Accepted`, `Tentative` or `Declined`.

Payload example:

```json
{
    "status": "Accepted"
}
```

Returns `true`.

If stream is enabled for the entity type, a stream note about the acceptance is created.

Requirements:

* access to the entity type scope;
* the current user must be an attendee (linked through *users*).

### Errors

* 400 – bad payload, or a not allowed acceptance status.
* 403 – no access, the event status doesn't allow sending, or the current user is not an attendee.
* 404 – the record does not exist.
