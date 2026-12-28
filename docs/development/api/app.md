# API · App

### Getting current user data

`GET App/user`

Returns data specific to the current user: the user record, access levels, preferences, and application parameters. The EspoCRM front-end makes this request upon login.

Available for any authenticated user, including API users.

Response attributes:

- `user` – user record attributes;
- `acl` – access data of the user:
  - `table` – access levels by scope; scopes the user does not have access to are omitted;
  - `fieldTable` – restricted fields by scope;
  - `{name}Permission` – permission levels, e.g. `assignmentPermission`;
- `preferences` – user preferences;
- `token` – an access token; *null* if the request is not authenticated with the `Espo-Authorization` header;
- `settings` – application settings available to the user;
- `language` – a language applied for the user, e.g. `en_US`;
- `appParams` – additional application parameters, usually needed for the frontend.

Response example (shortened):

```json
{
    "user": {
        "id": "55643ca033f7ab4c5",
        "userName": "john",
        "name": "John Smith",
        "type": "regular",
        "teamsIds": []
    },
    "acl": {
        "table": {
            "Account": {
                "create": "yes",
                "read": "all",
                "edit": "team",
                "delete": "no",
                "stream": "all"
            },
            "Calendar": true
        },
        "fieldTable": {
            "Account": {
                "industry": {
                    "read": "yes",
                    "edit": "no"
                }
            }
        },
        "assignmentPermission": "team"
    },
    "preferences": {
        "timeZone": "Europe/London"
    },
    "token": "{token}",
    "settings": {},
    "language": "en_US",
    "appParams": {
        "maxUploadSize": 50
    }
}
```
