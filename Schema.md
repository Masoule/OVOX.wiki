## Users

| key  | type  | note  |
|---|---|---|
|  `id` | integer  | pk, not null, indexed  |
| `username` |  string  |  not null |
| `first_name` | string  | not null  |
| `last_name` | string |  |
| `user_img` | attachment | not null |
| `country` | string |  |
| `bio` | string | |
| `website` | string |  |
| `password_digest`  |  integer | not null  |
| `session_token` | integer  |  not null, unique, indexed  |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null | |
  

## Tracks

| key  | type  | note  |
|---|---|---|
|  `id` | integer  | pk, not null, indexed  |
| `track` | attachment | not null |
| `owner_id` |  integer  |  not null |
| `title` | string  | not null  |
| `artist` | string | defaults to owner id |
| `track_img` | attachment | defaults to owner's imageUrl |
| `description` | text |  |
| `genre` | string | |
|  `likes` | integer  | not null, defaults to 0  |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null | |

## Comments

| key  | type  | note  |
|---|---|---|
|  `id` | integer  | pk, not null, indexed  |
| `user_id` |  integer  |  not null |
| `track_id` |  integer  |  not null |
| `body` | text |  |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null | |

## Follows

| key  | type  | note  |
|---|---|---|
|  `id` | integer  | pk, not null, indexed  |
| `follower_id` |  integer  |  not null, foreign key |
| `followed_id` |  integer  |  not null, foreign key |

## likes

| key  | type  | note  |
|---|---|---|
|  `id` | integer  | pk, not null, indexed  |
| `liker_id` |  integer  |  not null, foreign key |
| `liked_id` |  integer  |  not null, foreign key |

