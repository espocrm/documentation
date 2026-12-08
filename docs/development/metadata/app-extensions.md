# app > extensions

Path: metadata > app > extensions.

*As of v10.2.*

Built-in knowledge about extensions, used by the instance manager (`bin/instance`). An extension-name => defs map. Keys are canonical extension names: lowercase letters, digits and hyphens, starting with a letter.

Example:

```json
{
    "some-extension": {
        "conflict": "<2.3.1"
    }
}
```

## conflict

*string*

Versions of the extension incompatible with the current EspoCRM version. A version constraint in the [Composer syntax](https://getcomposer.org/doc/articles/versions.md), e.g. `<2.3.1` or `>=1.0 <1.4`.

Intended for cases when a new EspoCRM version breaks compatibility with already published extension versions.
