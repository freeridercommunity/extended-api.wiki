### `DELETE` /tracks/{track_id}
Hide a track.
> [!WARNING]
> This action can only be reversed by a moderator.

#### Headers
- `Authorization: Bearer <token>`

#### URL Parameters
- `{track_id}`
The ID of the track to be deleted.

#### Request Example
```http
DELETE /tracks/1001
Authorization: Bearer <token>
```

#### Response Example
```json
{
    "message": "Track deleted successfully.",
    "status": 200
}
```

#### Errors
- `400 Bad Request` Invalid track ID
- `401 Unauthorized` Authentication failed
- `403 Forbidden` User is not the author
- `404 Not Found` Track does not exist
- `500 Internal Server Error` Something went wrong on the server