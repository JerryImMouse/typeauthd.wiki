<a name="top"></a>

Discord Developer Docs: https://discord.com/developers/docs/

# Table Of Contents
- [Api](#Api)
  - [UUID](#Uuid)
  - [Identify](#Identify)
  - [Roles](#Roles)
  - [Guilds](#Guilds)
  - [Extra](#Extra)
  - [Delete](#Delete)
  - [Link](#Link)

# <a href="Api"></a> Api

## <a href="Uuid"></a> UUID
[Back to top](#top)

Returns UserID by DiscordID

```
GET /api/uuid
```

### Request URL Parameters
| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| method | `String` | Method to search for record in database. `ss14` or `discord`, this one influences on what value `id` is waiting for. |
| id | `String` | ID to search record by in database. Set this according to `method` |

### Authorization
`Authorization: Bearer TOKEN`

### Response JSON
```json
{
    "uuid": "UUIDHERE"
}
```

## <a href="Identify"></a> Identify
[Back to top](#top)

Returns identify scope from discord as JSON

```
GET /api/identify
```

### Request URL Parameters
| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| method | `String` | Method to search for record in database. `ss14` or `discord`, this one influences on what value `id` is waiting for. |
| id | `String` | ID to search record by in database. Set this according to `method` |

### Authorization
`Authorization: Bearer TOKEN`

### Response JSON
```json
{
    read discord docs...
}
```

## <a href="Roles"></a> Roles
[Back to top](#top)

Returns roles of the user at certain guild.

```
GET /api/roles
```

### Request URL Parameters
| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| method | `String` | Method to search for record in database. `ss14` or `discord`, this one influences on what value `id` is waiting for. |
| id | `String` | ID to search record by in database. Set this according to `method` |
| guildId | `String` | Guild ID of the server to return roles from. |


### Authorization
`Authorization: Bearer TOKEN`

### Response JSON
```json
{
    read discord docs...
}
```

## <a href="Guilds"></a> Guilds
[Back to top](#top)

Returns guilds of the user.

```
GET /api/guilds
```

### Request URL Parameters
| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| method | `String` | Method to search for record in database. `ss14` or `discord`, this one influences on what value `id` is waiting for. |
| id | `String` | ID to search record by in database. Set this according to `method` |
| guildId | `String` | Guild ID of the server to return roles from. |


### Authorization
`Authorization: Bearer TOKEN`

### Response JSON
```json
{
    read discord docs...
}
```

## <a href="Extra"></a> Extra
[Back to top](#top)

Returns extra data of the user.

```
GET /api/extra
```

### Request URL Parameters
| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| method | `String` | Method to search for record in database. `ss14` or `discord`, this one influences on what value `id` is waiting for. |
| id | `String` | ID to search record by in database. Set this according to `method` |

### Authorization
`Authorization: Bearer TOKEN`

### Response JSON
```json
{
    read discord docs...
}
```

## <a href="Delete"></a> Delete
[Back to top](#top)

Deletes user record from database.

```
POST /api/delete
```

### Request URL Parameters
| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| method | `String` | Method to search for record in database. `ss14` or `discord`, this one influences on what value `id` is waiting for. |
| id | `String` | ID to search record by in database. Set this according to `method` |

### Authorization
`Authorization: Bearer TOKEN`

## <a href="Link"></a> Link
[Back to top](#top)

Generates link for authorization according to provided UUID.

```
GET /api/link
```

### Request URL Parameters
| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| uid | `String` | UserID from external app to generate link with |

### Authorization
`None`

### Reponse JSON
```json
{
    "link": "AUTHORIZATION_LINK"
}
```