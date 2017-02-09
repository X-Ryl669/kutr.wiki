# Valid routes

The base path for all route is `/api` and is not included in the tables below

## GET routes:
| Route | Meaning       | Return type      |
|-------|---------------|------------------|
| /     | Ping function | 200 OK (no data) |
| /data | The complete data set for the application (see below)              | 200 OK (JSON object, see below)                 |
| /hierarchy      | The folder hierarchy (see below)               | 200 OK (Recursive JSON object, see below)                 | 
| {song}/play/{transcode?}/{bitrate?}?jwt-token={Token}      | Get a media stream for the given `song` with optional transcoding and bitrate              | media stream (depends on song)                 | 
| {song}/info      | Get the information about the given `song`              | 200 OK (JSON object, see below)                 | 
| ... | <other function not described yet> |  |

## POST routes:
| Route | Meaning       | Body | Return type      |
|-------|---------------|------|------------------|
| /me   | Get an authentication token | JSON object like `{"email": "you@you.com", "password": "yourpw" }` | 200 OK (JSON object like: `{ "token" : "some token here"}`) |
| /settings   | Set the settings for the application | JSON object like `[{"key" : "value" }]` | 200 OK |
| /syncLibrary/{force?}| Trigger library re-syncing (Kutr only) with complete re-syncing if forcing | None | JSON object containing the last sync'd item after the permitted time |
| ... | <other function not described yet> |  |

## DELETE routes:
| Route | Meaning       | Return type      |
|-------|---------------|------------------|
| /me   | Log-out | 200 OK (JSON empty object) |
| ... | <other function not described yet> |  |



# Authentication
All route except `/api/me` require an `Authorization: Bearer <TOKEN>` header in the request. The `<TOKEN>` is create upon authentication of the user via the `/api/me` `POST` request.

You need to `POST` to `/api/me` with a JSON serialized object with key `email` and `password`.

If the email and password is found in the user's database, then the application generate a JWT token sent as JSON `{"token": "the token here"}`.
From there, you'll replace the `<TOKEN>` part in the `Authorization: Bearer <TOKEN>` with the one returned.

Logout happens when calling `/api/me` with `DELETE` verb.