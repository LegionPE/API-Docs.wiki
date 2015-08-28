# User Accounts
Every unique user on LegionPE is assigned with a user ID (UID). If username changes ever occur, the UID will still be kept the same.

## Name2Uid

```http
GET /api/Name2Uid.php
```

##### Parameters
| Name | Type | Description |
| :-: | :-: | :-: |
| name | string | The username to query for; case-insensitive |

##### Response Data
| Name | Type | Description |
| :-: | :-: | :-: |
| uid | number | The result user ID |

##### Example Response
```json
{
  "status": true,
  "error": null,
  "data": {
    "uid": 3
  }
}
```

## Basic Authentication (BA)
There are two methods to authenticate as a user using BA: UID + hash _or_ username + hash.

Passwords REALLY SHOULD NOT be sent through 