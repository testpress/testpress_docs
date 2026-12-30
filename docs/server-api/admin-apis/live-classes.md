---
sidebar_position: 12
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Live Classes

:::important

Admin APIs require authorization token with admin privileges. You can check the following link to generate an authorization token. You need to provide an admin username and password to generate token with admin privileges.

:::

[Authentication](https://testpress.github.io/testpress_docs/docs/intro)

Live Classes API lets you create, retrieve, and update live classes for your institute. When creating a live class, you choose the provider and, optionally, the course chapter the live class belongs to.

- To create a live class on its own, call the endpoint without `course_id` and `chapter_id`.
- To attach a live class to a course chapter, also send `course_id` and `chapter_id`.
- To retrieve or update a live class, use the `id` returned when it was created. Live classes attached to a course and live classes without a course have separate URLs.

## Providers

Every live class uses one of the following providers. Choose the provider based on how the class is delivered:

| Provider | When to use | Notes |
|---|---|---|
| Fermion | Interactive live classes that need two-way communication, where the instructor and students can talk to and see each other. | Fully managed by Testpress; no external streaming software is required. |
| TpStreams | One-way broadcasts, where students only watch the instructor's stream. | Depends on external streaming software such as OBS to broadcast the class. |

Both providers must be enabled and configured for your institute in the LMS portal before they can be used in a live class.

## Permissions

- The `instructor` must be an owner, moderator, or mentor of the institute.
- For a live class attached to a course, the user must be an owner, staff member, or a user with edit-contents permission on the course.
- For a live class without a course, the user must be an owner, moderator, or staff member of the institute.
- To retrieve or update a live class without a course, a moderator also needs the permission to view or change live classes respectively.
- To change the instructor of a live class without a course, the user needs the permission to add live classes for other instructors.

## Rate Limit

Requests are throttled per institute and user:

- Creating live classes: **10 requests per minute**.
- Updating live classes: **30 requests per minute**.

## Create A Live Class

This endpoint creates a live class, optionally attached to a course chapter.

### HTTP Request

`POST /api/v3/admin/live-classes/`

### Fields

| Name | Type | Description |
|---|---|---|
| title | string | Title of the live class. Required, maximum 255 characters. |
| start | string | Start time in ISO 8601 format. Required. |
| duration | integer | Duration in minutes. Required, minimum 1. |
| provider | string | `fermion` or `tpstreams`. Required. TpStreams is only supported when a course is provided. |
| instructor | integer | User ID of the staff member acting as instructor. Required. |
| course_id | integer | Course ID. Optional. Provide together with `chapter_id`. |
| chapter_id | integer | Chapter ID belonging to `course_id`. Optional. Provide together with `course_id`. |
| description | string | Description of the live class. |
| send_reminder_email | boolean | Send reminder emails to participants. Default: `false`. |
| instructions | string | Instructions for the live class. Used only without a course; falls back to `description` when omitted. |
| session_type | string | Used only without a course. `one_on_one`, `group_class`, `public`, or `guest_only`. Default: `group_class`. |
| audience_users | array | Used only without a course. Student User IDs. |
| audience_batches | array | Used only without a course. Batch IDs. |
| allow_guest_access | boolean | Used only without a course. Allow guests to join. Default: `false`. |
| is_instant | boolean | Used only without a course. Start the live class instantly. Default: `false`. |
| session_settings | json | Used only without a course. Allowed keys: `add_everyone_on_stage`, `should_skip_join_screen_for_students`. |
| guest_settings | json | Used only without a course. Allowed keys: `name`, `email`, `phone_number`. |
| enable_chat | boolean | Used only with a course. Enable the chat room. Defaults to `true` for TpStreams, and is always `false` for Fermion. |
| show_recorded_video | boolean | Used only with a course. Allow viewing the recording after the stream ends. Default: `true`. |
| latency | integer | Used only with a course. `0` for Normal Latency (default) or `1` for Low Latency. |
| free_preview | boolean | Used only with a course. Allow the content as a free preview. Default: `false`. |
| add_everyone_on_stage | boolean | Used only with a course and the Fermion provider. Defaults to the cached institute preference when omitted. |
| should_skip_join_screen_for_students | boolean | Used only with a course and the Fermion provider. Defaults to the cached institute preference when omitted. |

### Live Class Without A Course

<Tabs>
<TabItem value="bash" label="cURL">

```bash
curl --request POST \
  --url https://your-institute.testpress.in/api/v3/admin/live-classes/ \
  --header 'authorization: JWT <your-token>' \
  --header 'content-type: application/json' \
  --data '{
    "title": "Weekly Doubt Clearing",
    "start": "2023-10-15T10:00:00Z",
    "duration": 60,
    "provider": "fermion",
    "instructor": 12,
    "session_type": "group_class",
    "audience_batches": [3]
}'
```

</TabItem>
<TabItem value="py" label="Python">

```py
import requests

url = "https://your-institute.testpress.in/api/v3/admin/live-classes/"
headers = {
    'authorization': "JWT <your-token>",
    'content-type': "application/json"
}
payload = {
    "title": "Weekly Doubt Clearing",
    "start": "2023-10-15T10:00:00Z",
    "duration": 60,
    "provider": "fermion",
    "instructor": 12,
    "session_type": "group_class",
    "audience_batches": [3]
}

response = requests.request("POST", url, headers=headers, json=payload)
print(response.text)
```

</TabItem>
</Tabs>

### Live Class Attached To A Course

<Tabs>
<TabItem value="bash" label="cURL">

```bash
curl --request POST \
  --url https://your-institute.testpress.in/api/v3/admin/live-classes/ \
  --header 'authorization: JWT <your-token>' \
  --header 'content-type: application/json' \
  --data '{
    "title": "Chapter 1 Live Class",
    "start": "2023-10-15T10:00:00Z",
    "duration": 45,
    "provider": "tpstreams",
    "instructor": 12,
    "course_id": 10,
    "chapter_id": 20
}'
```

</TabItem>
<TabItem value="py" label="Python">

```py
import requests

url = "https://your-institute.testpress.in/api/v3/admin/live-classes/"
headers = {
    'authorization': "JWT <your-token>",
    'content-type': "application/json"
}
payload = {
    "title": "Chapter 1 Live Class",
    "start": "2023-10-15T10:00:00Z",
    "duration": 45,
    "provider": "tpstreams",
    "instructor": 12,
    "course_id": 10,
    "chapter_id": 20
}

response = requests.request("POST", url, headers=headers, json=payload)
print(response.text)
```

</TabItem>
</Tabs>

### Responses

<details>
<summary><b>201</b> Live class created without a course</summary>

```json
{
  "id": 1,
  "title": "Weekly Doubt Clearing",
  "start": "2023-10-15T10:00:00Z",
  "end": "2023-10-15T11:00:00Z",
  "duration": 60,
  "provider": "Fermion",
  "is_course_live_class": false,
  "course_id": null,
  "chapter_id": null,
  "meeting_id": "fermion-123",
  "status": "Not Started",
  "instructor": {
    "id": 12,
    "display_name": "John Doe"
  },
  "public_join_url": "",
  "created": "2023-10-10T09:00:00Z"
}
```

</details>

<details>
<summary><b>201</b> Live class created with a course</summary>

```json
{
  "id": 100,
  "title": "Chapter 1 Live Class",
  "start": "2023-10-15T10:00:00Z",
  "end": null,
  "duration": 45,
  "provider": "TpStreams",
  "is_course_live_class": true,
  "course_id": 10,
  "chapter_id": 20,
  "meeting_id": "channel-123",
  "status": "Not Started",
  "instructor": {
    "id": 12,
    "display_name": "John Doe"
  },
  "public_join_url": null,
  "created": "2023-10-10T09:00:00Z"
}
```

</details>

<details>
<summary><b>400</b> Validation error</summary>

```json
{
  "non_field_errors": [
    "course_id and chapter_id must be provided together."
  ]
}
```

</details>

<details>
<summary><b>403</b> Forbidden</summary>

```json
{
  "detail": "You do not have permission to create this live class."
}
```

</details>

### Response Fields

| Name | Type | Description |
|---|---|---|
| id | integer | Unique ID of the live class. |
| title | string | Title of the live class. |
| start | string | Start time in ISO 8601 format. |
| end | string | End time. `null` for a live class created with a course. |
| duration | integer | Duration in minutes. |
| provider | string | `Fermion` or `TpStreams`. |
| is_course_live_class | boolean | Whether the live class is attached to a course. |
| course_id | integer | Course ID when attached to a course, otherwise `null`. |
| chapter_id | integer | Chapter ID when attached to a course, otherwise `null`. |
| meeting_id | string | Provider meeting/channel identifier. |
| status | string | Live class status, for example `Not Started`. |
| instructor | object | Instructor with `id` and `display_name`. |
| public_join_url | string | Public join URL for a live class with guest access; otherwise `null` or an empty string. |
| created | string | Creation time in ISO 8601 format. |

## Get A Live Class

This endpoint returns the details of a live class. Use the URL that matches how the live class was created. In the create response, `is_course_live_class` is `true` for a live class attached to a course.

### HTTP Request

- Live class without a course: `GET /api/v3/admin/live-classes/learning-sessions/<id>/`
- Live class attached to a course: `GET /api/v3/admin/live-classes/contents/<id>/`

### URL Parameters

| Name | Type | Description |
|---|---|---|
| id | integer | The `id` returned when the live class was created. |

### Get A Live Class Without A Course

<Tabs>
<TabItem value="bash" label="cURL">

```bash
curl --request GET \
  --url https://your-institute.testpress.in/api/v3/admin/live-classes/learning-sessions/1/ \
  --header 'authorization: JWT <your-token>'
```

</TabItem>
<TabItem value="py" label="Python">

```py
import requests

url = "https://your-institute.testpress.in/api/v3/admin/live-classes/learning-sessions/1/"
headers = {
    'authorization': "JWT <your-token>"
}

response = requests.request("GET", url, headers=headers)
print(response.text)
```

</TabItem>
</Tabs>

### Get A Live Class Attached To A Course

<Tabs>
<TabItem value="bash" label="cURL">

```bash
curl --request GET \
  --url https://your-institute.testpress.in/api/v3/admin/live-classes/contents/100/ \
  --header 'authorization: JWT <your-token>'
```

</TabItem>
<TabItem value="py" label="Python">

```py
import requests

url = "https://your-institute.testpress.in/api/v3/admin/live-classes/contents/100/"
headers = {
    'authorization': "JWT <your-token>"
}

response = requests.request("GET", url, headers=headers)
print(response.text)
```

</TabItem>
</Tabs>

### Responses

<details>
<summary><b>200</b> Live class without a course</summary>

```json
{
  "id": 1,
  "title": "Weekly Doubt Clearing",
  "start": "2023-10-15T10:00:00Z",
  "end": "2023-10-15T11:00:00Z",
  "duration": 60,
  "provider": "Fermion",
  "is_course_live_class": false,
  "course_id": null,
  "chapter_id": null,
  "meeting_id": "fermion-123",
  "status": "Not Started",
  "instructor": {
    "id": 12,
    "display_name": "John Doe"
  },
  "public_join_url": "",
  "created": "2023-10-10T09:00:00Z",
  "session_type": "group_class",
  "instructions": "Keep your questions ready.",
  "audience_users": [],
  "audience_batches": [3],
  "allow_guest_access": false,
  "guest_settings": {},
  "send_reminder_email": false
}
```

</details>

<details>
<summary><b>200</b> Live class attached to a course</summary>

```json
{
  "id": 100,
  "title": "Chapter 1 Live Class",
  "start": "2023-10-15T10:00:00Z",
  "end": null,
  "duration": 45,
  "provider": "TpStreams",
  "is_course_live_class": true,
  "course_id": 10,
  "chapter_id": 20,
  "meeting_id": "channel-123",
  "status": "Not Started",
  "instructor": null,
  "public_join_url": null,
  "created": "2023-10-10T09:00:00Z",
  "description": "Introduction to the chapter.",
  "free_preview": false,
  "show_recorded_video": true,
  "latency": 0,
  "enable_chat": true,
  "send_reminder_email": false
}
```

</details>

<details>
<summary><b>403</b> Forbidden</summary>

```json
{
  "detail": "You do not have permission to manage this live class."
}
```

</details>

<details>
<summary><b>404</b> Live class not found</summary>

```json
{
  "detail": "Not found."
}
```

</details>

### Response Fields

The response contains the [fields returned when creating a live class](#response-fields), along with the fields below. `instructor` is always `null` for a live class attached to a course.

| Name | Type | Description |
|---|---|---|
| send_reminder_email | boolean | Whether a reminder email is scheduled. |
| session_type | string | Only without a course. `one_on_one`, `group_class`, `public`, or `guest_only`. |
| instructions | string | Only without a course. Instructions for the live class. |
| audience_users | array | Only without a course. Student User IDs. |
| audience_batches | array | Only without a course. Batch IDs. |
| allow_guest_access | boolean | Only without a course. Whether guests can join. |
| guest_settings | json | Only without a course. Guest settings of the live class. |
| description | string | Only with a course. Description of the live class. |
| free_preview | boolean | Only with a course. Whether the content is available as a free preview. |
| show_recorded_video | boolean | Only with a course. Whether the recording can be viewed after the stream ends. |
| latency | integer | Only with a course. `0` for Normal Latency or `1` for Low Latency. |
| enable_chat | boolean | Only with a course. Whether the chat room is enabled. |

## Update A Live Class

This endpoint updates a live class that has not started. Send only the fields you want to change; the other fields keep their current values.

When `title`, `start`, or `duration` changes, participants receive an updated calendar invite if live class notifications are enabled for your institute.

### HTTP Request

- Live class without a course: `PATCH /api/v3/admin/live-classes/learning-sessions/<id>/`
- Live class attached to a course: `PATCH /api/v3/admin/live-classes/contents/<id>/`

### URL Parameters

| Name | Type | Description |
|---|---|---|
| id | integer | The `id` returned when the live class was created. |

### Fields

All fields are optional.

| Name | Type | Description |
|---|---|---|
| title | string | Title of the live class. Maximum 255 characters. |
| start | string | Start time in ISO 8601 format. A new start time must be in the future. |
| duration | integer | Duration in minutes. Minimum 1. Maximum 360 for Fermion. |
| send_reminder_email | boolean | Send a reminder email 24 hours before the live class. Applies only when the live class starts at least 24 hours from now and live class notifications are enabled for your institute. |
| instructor | integer | Used only without a course. User ID of the staff member acting as instructor. |
| instructions | string | Used only without a course. Instructions for the live class. |
| audience_users | array | Used only without a course. Student User IDs. Replaces the current list. |
| audience_batches | array | Used only without a course. Batch IDs. Replaces the current list. |
| allow_guest_access | boolean | Used only without a course. Allow guests to join. Always `true` for `guest_only` live classes. |
| guest_settings | json | Used only without a course. Replaces the current settings. Allowed keys: `name`, `email`, `phone_number`. |
| description | string | Used only with a course. Description of the live class. |
| free_preview | boolean | Used only with a course. Allow the content as a free preview. |
| show_recorded_video | boolean | Used only with a course. Allow viewing the recording after the stream ends. |
| latency | integer | Used only with a course. `0` for Normal Latency or `1` for Low Latency. |
| enable_chat | boolean | Used only with a course. Enable the chat room. Cannot be enabled for Fermion. |

Any other field, such as `provider`, `course_id`, `chapter_id`, `session_type`, or `session_settings`, cannot be updated and is rejected.

### Update A Live Class Without A Course

<Tabs>
<TabItem value="bash" label="cURL">

```bash
curl --request PATCH \
  --url https://your-institute.testpress.in/api/v3/admin/live-classes/learning-sessions/1/ \
  --header 'authorization: JWT <your-token>' \
  --header 'content-type: application/json' \
  --data '{
    "start": "2023-10-16T15:30:00+05:30",
    "duration": 90
}'
```

</TabItem>
<TabItem value="py" label="Python">

```py
import requests

url = "https://your-institute.testpress.in/api/v3/admin/live-classes/learning-sessions/1/"
headers = {
    'authorization': "JWT <your-token>",
    'content-type': "application/json"
}
payload = {
    "start": "2023-10-16T15:30:00+05:30",
    "duration": 90
}

response = requests.request("PATCH", url, headers=headers, json=payload)
print(response.text)
```

</TabItem>
</Tabs>

### Update A Live Class Attached To A Course

<Tabs>
<TabItem value="bash" label="cURL">

```bash
curl --request PATCH \
  --url https://your-institute.testpress.in/api/v3/admin/live-classes/contents/100/ \
  --header 'authorization: JWT <your-token>' \
  --header 'content-type: application/json' \
  --data '{
    "description": "Bring your chapter 1 notes.",
    "duration": 60
}'
```

</TabItem>
<TabItem value="py" label="Python">

```py
import requests

url = "https://your-institute.testpress.in/api/v3/admin/live-classes/contents/100/"
headers = {
    'authorization': "JWT <your-token>",
    'content-type': "application/json"
}
payload = {
    "description": "Bring your chapter 1 notes.",
    "duration": 60
}

response = requests.request("PATCH", url, headers=headers, json=payload)
print(response.text)
```

</TabItem>
</Tabs>

### Responses

The response contains the same fields as [Get A Live Class](#get-a-live-class). When you send `start`, the times in the response can use your institute's time zone offset instead of UTC.

<details>
<summary><b>200</b> Live class without a course updated</summary>

```json
{
  "id": 1,
  "title": "Weekly Doubt Clearing",
  "start": "2023-10-16T15:30:00+05:30",
  "end": "2023-10-16T17:00:00+05:30",
  "duration": 90,
  "provider": "Fermion",
  "is_course_live_class": false,
  "course_id": null,
  "chapter_id": null,
  "meeting_id": "fermion-123",
  "status": "Not Started",
  "instructor": {
    "id": 12,
    "display_name": "John Doe"
  },
  "public_join_url": "",
  "created": "2023-10-10T09:00:00Z",
  "session_type": "group_class",
  "instructions": "Keep your questions ready.",
  "audience_users": [],
  "audience_batches": [3],
  "allow_guest_access": false,
  "guest_settings": {},
  "send_reminder_email": false
}
```

</details>

<details>
<summary><b>200</b> Live class attached to a course updated</summary>

```json
{
  "id": 100,
  "title": "Chapter 1 Live Class",
  "start": "2023-10-15T10:00:00Z",
  "end": null,
  "duration": 60,
  "provider": "TpStreams",
  "is_course_live_class": true,
  "course_id": 10,
  "chapter_id": 20,
  "meeting_id": "channel-123",
  "status": "Not Started",
  "instructor": null,
  "public_join_url": null,
  "created": "2023-10-10T09:00:00Z",
  "description": "Bring your chapter 1 notes.",
  "free_preview": false,
  "show_recorded_video": true,
  "latency": 0,
  "enable_chat": true,
  "send_reminder_email": false
}
```

</details>

<details>
<summary><b>400</b> Field cannot be updated</summary>

```json
{
  "provider": [
    "This field cannot be updated."
  ]
}
```

</details>

<details>
<summary><b>400</b> Live class attached to a course has already started</summary>

```json
[
  "Only live classes that have not started can be updated."
]
```

</details>

<details>
<summary><b>400</b> Live class without a course has started, ended, or been cancelled</summary>

```json
[
  "Only scheduled sessions can be edited."
]
```

</details>

<details>
<summary><b>403</b> Forbidden</summary>

```json
{
  "detail": "You do not have permission to manage this live class."
}
```

</details>

<details>
<summary><b>404</b> Live class not found</summary>

```json
{
  "detail": "Not found."
}
```

</details>

## Validation Rules

- `course_id` and `chapter_id` must be provided together.
- TpStreams requires `course_id` and `chapter_id`; without a course only Fermion is supported.
- The provider must be configured for the institute. Fermion must be configured, and live streaming (TpStreams) must be enabled.
- `enable_chat: true` is rejected for Fermion live classes attached to a course.
- `one_on_one` live classes require exactly one `audience_users` entry, and the instructor must be a different user.
- `group_class` live classes require at least one audience user or batch, and the instructor cannot be part of the audience.
- `session_settings` and `guest_settings` only accept the keys listed above.
- The `instructor` must be an owner, moderator, or mentor of the institute.
- When updating, the audience rules are checked against the values you send combined with the current ones. `audience_batches` is supported only for `group_class`, and `audience_users` only for `group_class` and `one_on_one`.
- If the provider rejects a change to the title, start time, or duration, none of the changes in the request are saved.
