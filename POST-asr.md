### `POST` /auth/asr
Get ASR (app-signed-request token) from login.

#### Headers
- `Content-Type: application/json`

#### Body
```json
{
    "login": "string",
    "password": "string"
}
```

#### Request Example
```http
POST /auth/asr
Content-Type: application/json

{
    "login": "username",
    "password": "notapassword"
}
```

#### Response Example
```json
{
    "status": 200,
    "token": "<token>"
}
```

#### Errors
- `400 Bad Request` Invalid username or password
- `401 Unauthorized` Authentication failed
- `500 Internal Server Error` Something went wrong on the server