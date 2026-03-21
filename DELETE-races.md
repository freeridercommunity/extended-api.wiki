### `DELETE` /tracks/{track_id}/races
Remove a race.
> [!CAUTION]
> This action is irreversible and prevents the user from creating another race on the track.

#### Headers
- `Authorization: Bearer <token>`

#### URL Parameters
- `{track_id}`
The ID of the track of the race to be deleted.

#### Request Example
```http
DELETE /tracks/1001/races
Authorization: Bearer <token>
```

#### Response Example
```json
{
    "message": "Race deleted successfully.",
    "status": 200
}
```

#### Errors
- `401 Unauthorized` Authentication failed
- `404 Not Found` Race does not exist
- `500 Internal Server Error` Something went wrong on the server