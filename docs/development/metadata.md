---
search:
  boost: 2
---

# Metadata

Metadata is intended for storing application data such as fields, relationships, front-end controllers, views, panels, dashlets etc.

[JSON Schema](https://github.com/espocrm/espocrm/tree/master/schema/metadata) provides autocompletion for IDEs. It works in PhpStorm and VSCode with no setup required.

In this article:

* [Reference](#reference)
* [Accessing](#accessing)
* [How it's stored](#how-its-stored)
* [Extending](#extending)

## Reference

* [scopes](metadata/scopes.md) – general parameters for scopes and entity types
* [entityDefs](metadata/entity-defs.md) – entity defs (fields, links, indexes)
* [aclDefs](metadata/acl-defs.md) – access control for scopes and entity types
* [selectDefs](metadata/select-defs.md) – Select-framework defs for entity types
* [recordDefs](metadata/record-defs.md) – CRUD-specific defs for entity types
* [clientDefs](metadata/client-defs.md) – front-end defs for entity types
* [entityAcl](metadata/entity-acl.md) – access restriction for specific fields and links for entity types
* [pdfDefs](metadata/pdf-defs.md) – PDF generation defs for entity types
* [logicDefs](metadata/logic-defs.md) – dynamic logic for entity types
* [notificationDefs](metadata/notification-defs.md) – notification defs for entity types
* [streamDefs](metadata/stream-defs.md) – stream defs for entity types
* [fields](metadata/fields.md) – field types
* [dashlets](metadata/dashlets.md)
* [authenticationMethods](metadata/authentication-methods.md) – authentication methods
* [integrations](metadata/integrations.md)
* app – application definitions
  * [acl](metadata/app-acl.md) – access control
  * [aclPortal](metadata/app-acl-portal.md) – access control for portals
  * [actions](metadata/app-actions.md) – Action framework
  * [addressFormats](metadata/app-address-formats.md)
  * [adminPanel](metadata/app-admin-panel.md) – Administration panel
  * [api](metadata/app-api.md)
  * [appParams](metadata/app-app-params.md) – AppParams framework
  * [authentication](metadata/app-authentication.md)
  * [authentication2FAMethods](metadata/app-authentication-2fa-methods.md) – 2-factor authentication methods
  * [cleanup](metadata/app-cleanup.md)
  * [client](metadata/app-client.md) – front-end client
  * [clientNavbar](metadata/app-client-navbar.md) – front-end navbar
  * [clientIcons](metadata/app-client-icons.md)
  * [clientRecord](metadata/app-client-record.md)
  * [clientRoutes](metadata/app-client-routes.md) – front-end routes
  * [complexExpression](metadata/app-complex-expression.md)
  * [config](metadata/app-config.md)
  * [consoleCommands](metadata/app-console-commands.md)
  * [containerServices](metadata/app-container-services.md)
  * [currency](metadata/app-currency.md)
  * [currencyConversion](metadata/app-currency-conversion.md)
  * [databasePlatforms](metadata/app-database-platforms.md)
  * [dateTime](metadata/app-date-time.md)
  * [defaultDashboardLayouts](metadata/app-default-dashboard-layouts.md)
  * [defaultDashboardOptions](metadata/app-default-dashboard-options.md)
  * [emailTemplate](metadata/app-email-template.md)
  * [entityManager](metadata/app-entity-manager.md)
  * [entityManagerParams](metadata/app-entity-manager-params.md)
  * [entityTemplateList](metadata/app-entity-template-list.md)
  * [entityTemplates](metadata/app-entity-templates.md)
  * [entryPoints](metadata/app-entry-points.md)
  * [export](metadata/app-export.md)
  * [extensions](metadata/app-extensions.md)
  * [fieldProcessing](metadata/app-field-processing.md)
  * [file](metadata/app-file.md)
  * [fileStorage](metadata/app-file-storage.md)
  * [formula](metadata/app-formula.md)
  * [hook](metadata/app-hook.md) – Hook framework
  * [image](metadata/app-image.md)
  * [jsLibs](metadata/app-js-libs.md) – JS libs
  * [language](metadata/app-language.md)
  * [layouts](metadata/app-layouts.md)
  * [linkManager](metadata/app-link-manager.md)
  * [mapProviders](metadata/app-map-providers.md)
  * [massActions](metadata/app-mass-actions.md)
  * [metadata](metadata/app-metadata.md)
  * [orm](metadata/app-orm.md)
  * [pdfEngines](metadata/app-pdf-engines.md)
  * [popupNotifications](metadata/app-popup-notifications.md)
  * [portalContainerServices](metadata/app-portal-container-services.md)
  * [reactions](metadata/app-reactions.md)
  * [rebuild](metadata/app-rebuild.md)
  * [record](metadata/app-record.md)
  * [recordId](metadata/app-record-id.md)
  * [regExpPatterns](metadata/app-reg-exp-patterns.md)
  * [relationships](metadata/app-relationships.md)
  * [scheduledJobs](metadata/app-scheduled-jobs.md)
  * [select](metadata/app-select.md)
  * [smsProviders](metadata/app-sms-providers.md)
  * [templateHelpers](metadata/app-template-helpers.md)
  * [templates](metadata/app-templates.md)
  * [webSocket](metadata/app-web-socket.md)


## Accessing

### Backend

The Metadata instance (of `Espo\Core\Utils\Metadata` class) is available as a [container service](di.md).

Path to a needed parameter is specified with an array or string.

```php
<?php
// entityDefs > Account > fields > type
$value = $metadata->get(['entityDefs', 'Account', 'fields', 'name', 'type']);
```
will return the string value `"varchar"`.

```php
<?php
$fields = $metadata->get(['entityDefs', 'Account', 'fields']);
```
will return an associative array with definitions of all fields.

Path defined as string:

```php
<?php
$metadata->get("entityDefs.Account.fields");
```

### Frontend

Metadata object (module ID: `metadata`) is accessible from all view objects by method `#getMetadata`. It's also available via [DI](frontend/dependency-injection.md). It works the same way as the backend's one.

```js
const fields = this.getMetadata().get(`entityDefs.Account.fields`);
```


## How it's stored

Metadata is stored in JSON files that can be located in different places:

* `application/Espo/Resources/metadata` – core;
* `application/Espo/Modules/{ModuleName}/Resources/metadata` – internal modules;
* `custom/Espo/Modules/{ModuleName}/Resources/metadata` – custom modules;
* `custom/Espo/Custom/Resources/metadata` – instance specific customizations, customizations made via the admin UI are stored here.

When you access data by a path `clientDefs.Account.views.edit` the first lexeme `clientDefs` corresponds to a dir name, the second `Account` – to a file name `Account.json`. All the following lexemes correspond to a path in the JSON object.

```json
{
    "views": {
        "edit": "crm:views/account/views/edit" 
    }
}
```

All JSON files from these directories **get merged** recursively into a single file and stored in an application cache. 

## Extending

The primary method of customization in EspoCRM is defining custom metadata. A developer creates custom JSON files in the *custom* directory. These files then merged with core metadata. Since metadata is merged recursively, you can extend JSON objects and arrays.

You can **append** values to existing arrays by using the `__APPEND__` reserved string value as the first element of the array. This will preserve array values rather than override them.

Example, `custom/Espo/Custom/Resources/metadata/entityDefs/Account.json`:

```json
{
    "fields": {
        "employeeCount": {
          "type": "int"
        },
        "type": {
            "options": [
                "__APPEND__",
                "Dealer",
                "Lawyer"
            ]
        }
    }
}
```
