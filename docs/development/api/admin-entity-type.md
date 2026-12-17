# API · Admin/EntityType

*As of v11.0.*

Managing entity types, their fields, links and formula scripts. The same operations are available in the administration UI under *Administration > Entity Manager*.

All endpoints require an *admin* user.

* [Entity types](#entity-types)
  * [Creating](#creating-an-entity-type)
  * [Updating](#updating-an-entity-type)
  * [Removing](#removing-an-entity-type)
  * [Resetting to default](#resetting-an-entity-type-to-default)
  * [Exporting customizations](#exporting-customizations)
* [Formula](#formula)
* [Fields](#fields)
* [Links](#links)

## Entity types

### Creating an entity type

`POST Admin/EntityType`

Payload attributes:

* name – an entity type name, in *PascalCase*;
* type – a template: `Base`, `BasePlus`, `Event`, `Person`, `Company` or `CategoryTree`;
* labelSingular – a singular label;
* labelPlural – a plural label;
* stream – whether the stream is enabled (boolean);
* disabled – whether the entity type is disabled (boolean);
* sortBy – a default order field;
* sortDirection – `asc` or `desc`;
* textFilterFields – fields used by the text filter (array);
* fullTextSearch – whether full-text search is enabled (boolean);
* countDisabled – whether the total count is disabled in the list view (boolean);
* optimisticConcurrencyControl – whether optimistic concurrency control is enabled (boolean);
* kanbanViewMode – whether the Kanban view is enabled (boolean);
* kanbanStatusIgnoreList – statuses not shown in the Kanban view (array);
* color – a color, e.g. `#6FA8D6`;
* iconClass – an icon class, e.g. `fas fa-cube`.

Only *name* and *type* are required.

Payload example:

```json
{
    "name": "Project",
    "type": "Base",
    "labelSingular": "Project",
    "labelPlural": "Projects",
    "stream": true
}
```

Returns the actual name of the created entity type:

```json
{
    "name": "CProject"
}
```

!!! note

    The actual name is prefixed with *C* unless the *customPrefixDisabled* config parameter is enabled.

### Updating an entity type

`PUT Admin/EntityType/{entityType}`

Payload attributes are the same as for creating (except *name* and *type*), plus:

* statusField – a field used as the status (for Kanban and the progress bar);
* progressBar – whether the progress bar is shown (boolean).

Only passed attributes are updated.

Payload example:

```json
{
    "labelPlural": "All Projects",
    "kanbanViewMode": true,
    "statusField": "status"
}
```

Returns `true`.

### Removing an entity type

`DELETE Admin/EntityType/{entityType}`

Only custom entity types can be removed.

Returns `true`.

### Resetting an entity type to default

`POST Admin/EntityType/{entityType}/resetToDefault`

Reverts customizations of a non-custom entity type, e.g. labels and parameters changed in the Entity Manager.

Returns `true`.

### Exporting customizations

`POST Admin/EntityType/exportCustom`

Exports all customizations as an extension package.

Payload attributes:

* name – a package name;
* module – a module name;
* version – a version, e.g. `1.0.0`;
* author – an author;
* description – a description (optional).

Payload example:

```json
{
    "name": "My Customizations",
    "module": "MyCustomizations",
    "version": "1.0.0",
    "author": "Me",
    "description": null
}
```

Returns the ID of the attachment containing the package:

```json
{
    "id": "{attachment-id}"
}
```

The package can be downloaded with `?entryPoint=download&id={attachment-id}`.

## Formula

Formula scripts of an entity type. Supported types:

* `beforeSaveCustomScript` – runs before a record is saved;
* `beforeSaveApiScript` – runs before a record is saved via the API.

### Reading formula scripts

`GET Admin/EntityType/{entityType}/formula`

Returns scripts by type. A type without a script is omitted.

```json
{
    "beforeSaveCustomScript": "$name = string\\trim($name);"
}
```

### Updating formula scripts

`PUT Admin/EntityType/{entityType}/formula`

The payload is an object of scripts by type.

Payload example:

```json
{
    "beforeSaveCustomScript": "$name = string\\trim($name);",
    "beforeSaveApiScript": null
}
```

Returns `true`.

### Resetting a formula script to default

`POST Admin/EntityType/{entityType}/formula/{type}/resetToDefault`

Returns `true`.

## Fields

### Reading a field

`GET Admin/EntityType/{entityType}/fields/{field}`

Returns field parameters and the label.

```json
{
    "type": "varchar",
    "maxLength": 100,
    "required": true,
    "label": "Code"
}
```

### Creating a field

`POST Admin/EntityType/{entityType}/fields`

Payload attributes:

* name – a field name, in *camelCase*;
* type – a field type, e.g. `varchar`, `int`, `enum`, `link`;
* label – a label;
* other field parameters, depending on the type (e.g. *required*, *maxLength*, *options*).

Payload example:

```json
{
    "name": "code",
    "type": "varchar",
    "label": "Code",
    "maxLength": 100,
    "required": true
}
```

Returns field parameters and the label, as when reading.

!!! note

    The actual field name is prefixed with *c* (e.g. *cCode*) unless the *customPrefixDisabled* config parameter is enabled.

### Updating a field

`PUT Admin/EntityType/{entityType}/fields/{field}`

`PATCH Admin/EntityType/{entityType}/fields/{field}`

The payload contains field parameters to change, and optionally *label*.

Payload example:

```json
{
    "label": "Project Code",
    "maxLength": 150
}
```

Returns field parameters and the label, as when reading.

### Removing a field

`DELETE Admin/EntityType/{entityType}/fields/{field}`

Only custom fields can be removed.

Returns `true`.

### Resetting a field to default

`POST Admin/EntityType/{entityType}/fields/{field}/resetToDefault`

Reverts customizations of a non-custom field.

Returns `true`.

## Links

### Creating a link

`POST Admin/EntityType/{entityType}/links`

Creates a relationship between the entity type and a foreign entity type. Both sides are created.

Payload attributes:

* linkType – `oneToMany`, `manyToOne`, `manyToMany`, `oneToOneLeft`, `oneToOneRight` or `childrenToParent`;
* link – a link name;
* linkForeign – a link name on the foreign side;
* label – a label;
* labelForeign – a label on the foreign side (defaults to *linkForeign*);
* entityForeign – a foreign entity type (not applicable for `childrenToParent`);
* relationName – a middle table name (only for `manyToMany`);
* linkMultipleField – whether to create a link-multiple field (boolean);
* linkMultipleFieldForeign – the same on the foreign side;
* audited – whether related/unrelated events are logged in the stream (boolean);
* auditedForeign – the same on the foreign side;
* parentEntityTypeList – entity types available as a parent (only for `childrenToParent`);
* foreignLinkEntityTypeList – entity types for which the foreign link is created (only for `childrenToParent`);
* layout – a layout for the relationship panel;
* layoutForeign – the same on the foreign side;
* selectFilter – a primary filter applied when selecting records;
* selectFilterForeign – the same on the foreign side.

Payload example:

```json
{
    "linkType": "oneToMany",
    "entityForeign": "Task",
    "link": "tasks",
    "linkForeign": "project",
    "label": "Tasks",
    "labelForeign": "Project"
}
```

Returns `true`.

### Updating a link

`PUT Admin/EntityType/{entityType}/links/{link}`

Payload attributes are the same as for creating, except *linkType* and *relationName*. Only passed attributes are updated.

Payload example:

```json
{
    "label": "Project Tasks",
    "audited": true
}
```

Returns `true`.

### Removing a link

`DELETE Admin/EntityType/{entityType}/links/{link}`

Only custom links can be removed. The foreign side is removed too.

Returns `true`.

### Updating link parameters

`PUT Admin/EntityType/{entityType}/links/{link}/params`

Payload attributes:

* readOnly – whether the link is read-only (boolean);
* cascadeRemoval – whether related records are removed together with the record (boolean).

Payload example:

```json
{
    "readOnly": true
}
```

Returns `true`.

### Resetting link parameters to default

`POST Admin/EntityType/{entityType}/links/{link}/params/resetToDefault`

Returns `true`.

