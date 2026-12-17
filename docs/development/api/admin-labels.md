# API · Admin/Labels

*As of v11.0.*

Managing translation labels. The same operations are available in the administration UI under *Administration > Label Manager*.

Labels are grouped by language and scope. A scope is a translation file, e.g. `Global`, `Admin` or an entity type name.

All endpoints require an *admin* user.

### Getting scopes and languages

`GET Admin/Labels`

Returns the list of scopes that have labels, and the list of available languages.

```json
{
    "scopeList": ["Global", "Admin", "Account", "Contact"],
    "languageList": ["en_US", "de_DE", "es_ES"]
}
```

### Reading labels

`GET Admin/Labels/{language}/{scope}`

Returns labels of a scope in a language, grouped by category. Each label is keyed by its path, with parts separated by `[.]`.

```json
{
    "fields": {
        "fields[.]name": "Name",
        "fields[.]website": "Website"
    },
    "links": {
        "links[.]contacts": "Contacts"
    },
    "options": {
        "options[.]type[.]Customer": "Customer",
        "options[.]type[.]Partner": "Partner"
    }
}
```

### Saving labels

`PUT Admin/Labels/{language}/{scope}`

The payload contains labels to change, keyed by path. Only passed labels are changed. An empty string removes the customization, restoring the default label.

Payload example:

```json
{
    "fields[.]website": "Web Site",
    "options[.]type[.]Partner": "Business Partner"
}
```

Returns all labels of the scope, in the same format as when reading.

### Errors

* 400 – the language is not available, or the scope is not valid.
* 403 – the user is not an admin.

