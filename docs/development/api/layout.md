# API · Layout

*As of v11.0.*

Reading and managing layouts. Layouts can also be managed in the administration UI under *Administration > Layout Manager*.

A layout is identified by an entity type and a layout name, e.g. `list`, `listSmall`, `detail`, `detailSmall`, `filters`, `massUpdate`, `kanban`, `relationships`, `sidePanelsDetail`, `bottomPanelsDetail`.

Layout sets (assigned to teams and portals) are addressed with an additional `{setId}` path parameter – the ID of a *LayoutSet* record.

* [Reading](#reading-a-layout)
* [Reading original](#reading-an-original-layout)
* [Updating](#updating-a-layout)
* [Resetting to default](#resetting-a-layout-to-default)
* [Creating a custom layout](#creating-a-custom-layout)
* [Removing a custom layout](#removing-a-custom-layout)

### Reading a layout

`GET Layout/{entityType}/{name}`

Returns the layout applied for the current user, taking layout sets into account.

Requires access to the entity type scope.

Response example (*list* layout):

```json
[
    {"name": "name", "link": true},
    {"name": "website", "notSortable": true, "width": 25},
    {"name": "type", "width": 16}
]
```

### Reading an original layout

`GET Layout/{entityType}/{name}/original`

`GET Layout/{entityType}/{name}/{setId}/original`

Returns the layout as stored: the default or customized one, or the one from a layout set. Not affected by the current user.

Requires an *admin* user.

### Updating a layout

`PUT Layout/{entityType}/{name}`

`PUT Layout/{entityType}/{name}/{setId}`

The payload is the layout. Its format depends on the layout type: an array for list layouts, an array of panels for detail layouts, an object for side and bottom panels.

Requires an *admin* user. The entity type must be customizable.

Payload example (*list* layout):

```json
[
    {"name": "name", "link": true},
    {"name": "website", "notSortable": true, "width": 25},
    {"name": "emailAddress", "notSortable": true, "width": 20, "hidden": true},
    {"name": "type", "width": 16},
    {"name": "billingAddressCountry", "width": 18}
]
```

Returns the saved layout.

### Resetting a layout to default

`POST Layout/{entityType}/{name}/resetToDefault`

`POST Layout/{entityType}/{name}/{setId}/resetToDefault`

Requires an *admin* user.

Returns the default layout.

### Creating a custom layout

`POST Layout/{entityType}`

Creates an additional layout, which can then be used, e.g., in relationship panels.

Payload attributes:

* name – a layout name;
* type – a layout type; only `list` is supported;
* label – a label.

Requires an *admin* user.

Payload example:

```json
{
    "name": "listForProjects",
    "type": "list",
    "label": "List (for Projects)"
}
```

Returns `true`.

### Removing a custom layout

`DELETE Layout/{entityType}/{name}`

Only layouts created with *POST Layout/{entityType}* can be removed.

Requires an *admin* user.

Returns `true`.

### Errors

* 400 – bad payload.
* 403 – no access to the entity type, the user is not an admin, or the entity type is not customizable.
* 404 – the layout does not exist.
* 409 – when creating, a layout with the same name already exists.
