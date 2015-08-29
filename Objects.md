This page lists the structures of the objects used in the API.

Note that some values would be set to `null` if the access to view it is blocked from the user authenticated with BA, or from public view if BA is absent.

Note: if the name of a field is in the format `a.b`, that means that the object has a field called `a`, which is an object that contains a field called `b`.

## Player
| Name | Type | Description |
| :-: | :-: | :-: |
| uid | number | user ID |
| name | string | username in lowercase |
| nicks | Array <string> | an array of case-sensitively-distinct names of the user |
| lastip | string | last IP address authenticated with |
| histip | Array <string> | an array of IP addresses authenticated with  |
| status | number | status of the user - 0 for offline, 1 for online, 2 for transferring |
| lastserver.ip | object ([Server](#Server)) or null | the server the user last went on or `null` |
| lastses | number | the game type of the server the user last went on |
| authuuid | string | the last UUID the user authenticated with |
| coins | number | the coins balance of the user. It can be negative and/or decimal. |
| registration | number | the Unix timestamp when the user was registered |
| laston | number | the Unix timestamp when the user was last online |
| ontime | number | the number of seconds the user has been online |
| config | number | a bitmask of the user's settings (TODO: explain) |
| lid | number | the custom label the user wants to use |
| skin | string | the hexadecimal representation of the user's face skin (an RGBA map) |
| lastgrind | number | the Unix timestamp when the user last used coin grinding |
| rank | number | a bitmask of the user's rank and permissions (TODO: explain) |
| warnpts | number | the number of warning points the user has received |
| lastwarn | number | the Unix timestamp when the user was last warned (default 0) |
| team | object ([Team](#Team)) | the team of the user |
| teamrank | number | the user's rank in the team |
| teamjoin | number | the Unix timestamp when the user joined the team |
| teampts | number | the number of team points the user has earned for the team |
| ignore | Array <number> | an array of user IDs the user is ignoring |
| email | string | the email the user claims to use |

## Relation
| Name | Type | Description |
| :-: | :-: | :-: |
| myUid | number | the user ID for the user considered as "me" |
| hisUid | number | the user ID for the user considered as "the target" |
| level | number | the current level between the two users |
| requested | number | the requested friend level between the two users |
| isOut | boolean | indicates if the `requested` level is requested by "me" or "the target"; value is not determined if there is no request |

## PvpGameData
| Name | Type | Description |
| :-: | :-: | :-: |
| kills | number | the number of kills |
| deaths | number | the number of deaths |
| maxStreak | number | the maximum number of kill streaks the user ever had |

## Server
| Name | Type | Description |
| :-: | :-: | :-: |
| ip | string | IPv4 address (e.g. `127.0.0.1` or `example.com`) |
| port | number | port number ranging from 0 to 65535 |