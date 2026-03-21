### `PATCH` /user/email
Change user email.
> [!NOTE]
> Requires user password in body for authentication to prevent account theft.

#### Headers
- `Authorization: Bearer <token>`
- `Content-Type: application/json`

#### Body
```json
{
    "email": "string",
    "password": "string"
}
```

#### Request Example
```http
PATCH /user/email
Authorization: Bearer <asr_token>
Content-Type: application/json

{
    "email": "new@email.ca",
    "password": "notapassword"
}
```

#### Response Example
```json
{
    "message": "Email changed successfully.",
    "status": 200
}
```

#### Errors
- `400 Bad Request` Invalid email or password
- `401 Unauthorized` Authentication failed
- `500 Internal Server Error` Something went wrong on the server