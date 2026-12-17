# API · Admin/MessageTemplate

*As of v11.0.*

Managing message templates – templates of notifications and system emails. The same operations are available in the administration UI under *Administration > Message Templates*.

All endpoints require an *admin* user.

A template is identified by a name, e.g. `assignment`, `mention`, `notePost`, `noteStatus`, `passwordChangeLink`, `twoFactorCode`. Available names are defined in the *app > templates* metadata.

Some templates (e.g. `assignment`) can be customized per entity type. Such a template is addressed with an additional `{scope}` path parameter – an entity type, e.g. `assignment/Task`.

### Reading a template

`GET Admin/MessageTemplate/{name}`

`GET Admin/MessageTemplate/{name}/{scope}`

Returns the template subject and body. The subject is omitted for templates that don't have one.

```json
{
    "subject": "Assigned to you: [{{entityType}}] {{name}}",
    "body": "<p>{{assignerUserName}} has assigned {{entityTypeLowerFirst}} to you.</p>\n<p><strong>{{name}}</strong></p>\n<p><a href=\"{{recordUrl}}\">View</a></p>"
}
```

### Saving a template

`PUT Admin/MessageTemplate/{name}`

`PUT Admin/MessageTemplate/{name}/{scope}`

Payload attributes:

* subject – a subject;
* body – a body.

Both are optional. Only passed parts are saved.

Payload example:

```json
{
    "subject": "Task assigned to you: {{name}}",
    "body": "<p>{{assignerUserName}} has assigned the task to you.</p>\n<p><a href=\"{{recordUrl}}\">{{name}}</a></p>"
}
```

Returns `true`.

!!! note

    In restricted mode, only a super admin can save the `passwordChangeLink` template.

### Resetting a template to default

`POST Admin/MessageTemplate/{name}/resetToDefault`

`POST Admin/MessageTemplate/{name}/{scope}/resetToDefault`

Returns the default template, in the same format as when reading.

### Errors

* 400 – bad payload.
* 403 – the user is not an admin, or not allowed to save the template.
* 404 – the template name or the entity type does not exist.
