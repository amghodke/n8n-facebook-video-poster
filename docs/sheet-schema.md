# Queue sheet schema

Sheet name: `Post Queue`, tab: `queue`

| Column        | Description                          | Example                   |
|---------------|--------------------------------------|---------------------------|
| `no`          | Order number in the queue            | `1`                       |
| `video_link`  | Google Drive share link of the video | `https://drive.google...` |
| `caption`     | Post caption                         | `Happy Independence Day`  |
| `status`      | `pending`, `posted` or `failed`      | `pending`                 |
| `posted_date` | Date and time posted, in IST         | `2026-12-03 09:00`        |
| `fb_post_id`  | Post ID returned by the Graph API    | `123456789`               |
