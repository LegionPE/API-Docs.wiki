## Player
```http
GET /api/Player.php
```

##### Parameters
| Name | Type | Description |
| :-: | :-: | :-: |
| player | number | user ID of the target player |

##### Response Data
| Name | Type | Description |
| :-: | :-: | :-: |
| player | object ([Player](Objects#Player)) | the target player |
| relation | object ([Relation](Objects#Relation)) **OR** null | friend relationship with the target player, or `null` if BA is absent |