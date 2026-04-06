Base URL: https://frhd.zengin.workers.dev/api

## Auth
#### `POST` [/auth/asr](POST-asr)
Get ASR (app-signed-request token) from login.

## Tracks
#### `DELETE` [/tracks/{track_id}](DELETE-tracks)
Hide a track.
> [!WARNING]
> This action can only be reversed by a moderator.

## Races
#### `DELETE` [/tracks/{track_id}/races](DELETE-races)
Remove a race.
> [!CAUTION]
> This action is irreversible and prevents the user from creating another race on the track.

## Users
#### `PATCH` [/user/email](PATCH-email)
Change user email.
> [!NOTE]
> Requires user password in body for authentication to prevent account theft.

#### ~~`DELETE` /user/oa~~
~~Opt out of OA (Official Author).~~