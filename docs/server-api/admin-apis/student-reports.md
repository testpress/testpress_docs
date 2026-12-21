---
sidebar_position: 5
---

# Student Reports

Use these APIs to retrieve a student's learning activity, exam performance and class attendance.

All endpoints require an authenticated Admin API request. Send the admin token in the `Authorization` header:

```text
Authorization: JWT <admin_token>
```

| Parameter | Type | Description |
| --- | --- | --- |
| `id` | Integer | Unique identifier of the student in Testpress. |

Responses use the standard paginated format. The default page size is 20; use `page` and `page_size` to request another page or page size. The response contains `count`, `next`, `previous`, `per_page`, and `results`.

## Endpoints

| Endpoint | Description |
| --- | --- |
| [Get Student Exam Attempts](#get-student-exam-attempts) | Exam attempts and performance statistics for a student. |
| [Get Student Watched Videos](#get-student-watched-videos) | Video watch progress for a student. |
| [Get Student Video Conference Attempts](#get-student-video-conference-attempts) | Recorded video conference attempts for a student. |
| [Get Student Live Stream Attempts](#get-student-live-stream-attempts) | Live stream attempts recorded for a student. |
| [Get Student Standalone Classes](#get-student-standalone-classes) | Standalone live classes made available to a student and the student's participation. |

## Get Student Exam Attempts

```text
GET /api/v2.5/admin/users/{id}/attempts/
```

Returns the exam attempts for the user identified by `id`. This endpoint supports pagination only.

```bash
curl --request GET \
  --url 'https://your-domain.testpress.in/api/v2.5/admin/users/123/attempts/?page=1&page_size=20' \
  --header 'Authorization: JWT <admin_token>'
```

<Tabs>
<TabItem value="ruby" label="Ruby">

```ruby
require 'uri'
require 'net/http'

url = URI('https://your-domain.testpress.in/api/v2.5/admin/users/123/attempts/?page=1&page_size=20')
request = Net::HTTP::Get.new(url)
request['Authorization'] = 'JWT <admin_token>'

response = Net::HTTP.start(url.hostname, url.port, use_ssl: true) do |http|
  http.request(request)
end
puts response.body
```

</TabItem>
<TabItem value="python" label="Python">

```python
import requests

response = requests.get(
    "https://your-domain.testpress.in/api/v2.5/admin/users/123/attempts/",
    params={"page": 1, "page_size": 20},
    headers={"Authorization": "JWT <admin_token>"},
)
print(response.json())
```

</TabItem>
</Tabs>

Each result includes the attempt `id`, attempt `date`, exam `title`, and the following performance fields:

| Field | Description |
| --- | --- |
| `result` | The result label: `Not taken`, `Pass`, or `Fail`. |
| `total_questions` | Number of questions in the exam. |
| `correct_answers_count` | Number of correct answers. |
| `incorrect_answers_count` | Number of incorrect answers. |
| `unanswered_count` | Number of unanswered questions. |
| `score` | The attempt score, returned as a number, `NA` while the attempt is pending evaluation, or `null` when a configured scaled score is not available. |
| `percentage` | The attempt percentage, returned as an integer. |
| `rank` | The student's rank for the exam, or `NA` before ranks are published. |
| `toppers_score` | The top score when ranking is enabled; otherwise `null`. |
| `time_taken` | The time spent on the attempt, formatted as a duration such as `2:47:53`. |
| `remaining_time` | The remaining exam time, formatted as a duration, or `null` when unavailable. |
| `course_title`, `chapter_name` | The course and chapter containing the exam, when the attempt is linked to course content. |
| `content_created_date` | The course-content date, or the exam start date when no course-content date is available. |
| `uuid` | Public identifier for the attempt. |
| `has_scaled_score` | Whether a scaled score is available for the exam. |
| `review_url` | URL for reviewing the attempt. |

The `exam` object contains exam metadata returned by the API, including its ID, title, duration, question count, marks, dates, and ranking configuration. `attempt_sections` contains section-level attempt statistics. `stats` contains scaled-score summary data when available, and `difficulty_level_stats` contains the stored difficulty-level statistics. The `user` object identifies the student associated with the attempt.

Example response:

```json
{
  "count": 1,
  "next": null,
  "previous": null,
  "per_page": 20,
  "results": [
    {
      "id": 9081,
      "date": "2026-02-14T09:30:00Z",
      "title": "Algebra Basics",
      "result": "Pass",
      "total_questions": 40,
      "correct_answers_count": 34,
      "incorrect_answers_count": 4,
      "unanswered_count": 2,
      "score": 78,
      "percentage": 85,
      "rank": 12,
      "time_taken": "0:42:18",
      "remaining_time": "0:17:42",
      "toppers_score": 96,
      "course_title": "Mathematics Foundation",
      "chapter_name": "Algebra",
      "content_created_date": "2026-02-01T00:00:00Z"
    }
  ]
}
```

## Get Student Watched Videos

```text
GET /api/v2.5/admin/users/{id}/videos_watched/
```

Returns the video watch records for the user identified by `id`. Use the following query parameters to narrow the results:

| Parameter | Description |
| --- | --- |
| `start_date` | Date in `YYYY-MM-DD` format. Includes records whose watch-record creation timestamp is on or after the start of this date. |
| `end_date` | Date in `YYYY-MM-DD` format. Includes records whose watch-record creation timestamp is on or before the end of this date. |
| `course` | Filter by course ID. |
| `chapter` | Filter by chapter ID. |
| `page` | Page number. |
| `page_size` | Number of results per page. |

`start_date` and `end_date` filter the watch record's `created` timestamp, not `last_watched_date`. Both boundaries are inclusive; `start_date` begins at `00:00:00` on the specified date and `end_date` includes the full specified day. `course` and `chapter` filter by the course or chapter containing the watched video content.

```bash
curl --request GET \
  --url 'https://your-domain.testpress.in/api/v2.5/admin/users/123/videos_watched/?start_date=2026-01-01&end_date=2026-01-31&course=42&chapter=7&page=1&page_size=20' \
  --header 'Authorization: JWT <admin_token>'
```

<Tabs>
<TabItem value="ruby" label="Ruby">

```ruby
require 'uri'
require 'net/http'

url = URI('https://your-domain.testpress.in/api/v2.5/admin/users/123/videos_watched/?course=42&chapter=7')
request = Net::HTTP::Get.new(url)
request['Authorization'] = 'JWT <admin_token>'

response = Net::HTTP.start(url.hostname, url.port, use_ssl: true) do |http|
  http.request(request)
end
puts response.body
```

</TabItem>
<TabItem value="python" label="Python">

```python
import requests

response = requests.get(
    "https://your-domain.testpress.in/api/v2.5/admin/users/123/videos_watched/",
    params={"course": 42, "chapter": 7, "page": 1, "page_size": 20},
    headers={"Authorization": "JWT <admin_token>"},
)
print(response.json())
```

</TabItem>
</Tabs>

The response includes the following video progress fields:

| Field | Description |
| --- | --- |
| `id` | ID of the student's video watch record. |
| `title` | Video title. |
| `watched_duration` | Watched duration, formatted as a human-readable duration string. |
| `total_duration` | Video duration, formatted as a human-readable duration string. |
| `remaining_duration` | Remaining duration calculated from the video duration and watched progress. |
| `watched_percentage` | Watched percentage from 0 to 100. |
| `created` | Creation timestamp of the watch record. |
| `last_watched_date` | Date and time when the video watch record was last updated. |
| `course_title` | Title of the course containing the video. |
| `chapter_name` | Name of the chapter containing the video. |
| `content_created_date` | Date and time of the video content. |

Durations are represented as strings such as `12 mins 30 seconds`; a duration can be `null` when the corresponding video duration or progress is unavailable. `watched_percentage` is based on consolidated watched time and the video duration.

Example response:

```json
{
  "count": 1,
  "next": null,
  "previous": null,
  "per_page": 20,
  "results": [
    {
      "id": 3651,
      "title": "Introduction to Algebra",
      "watched_duration": "12 mins 30 seconds",
      "total_duration": "30 mins 0 seconds",
      "created": "2026-02-10T08:00:00Z",
      "watched_percentage": 41,
      "remaining_duration": "17 mins 30 seconds",
      "course_title": "Mathematics Foundation",
      "chapter_name": "Algebra",
      "content_created_date": "2026-02-01T00:00:00Z",
      "last_watched_date": "2026-02-14T09:20:00Z"
    }
  ]
}
```

## Get Student Video Conference Attempts

```text
GET /api/v2.5/admin/users/{id}/video_conference_attempts/
```

Returns the student's video conference attempts. This endpoint does not return every scheduled conference class.

```bash
curl --request GET \
  --url 'https://your-domain.testpress.in/api/v2.5/admin/users/123/video_conference_attempts/?page=1&page_size=20' \
  --header 'Authorization: JWT <admin_token>'
```

<Tabs>
<TabItem value="ruby" label="Ruby">

```ruby
require 'uri'
require 'net/http'

url = URI('https://your-domain.testpress.in/api/v2.5/admin/users/123/video_conference_attempts/?page=1&page_size=20')
request = Net::HTTP::Get.new(url)
request['Authorization'] = 'JWT <admin_token>'

response = Net::HTTP.start(url.hostname, url.port, use_ssl: true) do |http|
  http.request(request)
end
puts response.body
```

</TabItem>
<TabItem value="python" label="Python">

```python
import requests

response = requests.get(
    "https://your-domain.testpress.in/api/v2.5/admin/users/123/video_conference_attempts/",
    params={"page": 1, "page_size": 20},
    headers={"Authorization": "JWT <admin_token>"},
)
print(response.json())
```

</TabItem>
</Tabs>

| Field | Description |
| --- | --- |
| `id` | ID of the student's conference attempt record. |
| `title` | Video conference title. |
| `join_time` | Timestamp recorded when the student joined; it can be `null`. |
| `leave_time` | Timestamp recorded when the student left; it can be `null`. |
| `duration` | Recorded attendance duration, formatted as a duration string; it can be `null`. |
| `created` | Creation timestamp of the attempt record. |
| `course_title` | Title of the course containing the conference. |
| `chapter_name` | Name of the chapter containing the conference. |
| `content_created_date` | Date and time of the conference content. |

`join_time`, `leave_time`, and `created` are datetime values in the API's normal ISO 8601 response format. A record with a missing join or leave timestamp is returned with the corresponding field as `null`; these records should not be treated as a complete schedule or as proof of full-class attendance.

Example response:

```json
{
  "count": 1,
  "next": null,
  "previous": null,
  "per_page": 20,
  "results": [
    {
      "id": 7712,
      "title": "Live Algebra Class",
      "join_time": "2026-02-14T10:00:00Z",
      "leave_time": "2026-02-14T10:45:00Z",
      "duration": "45 mins",
      "created": "2026-02-14T10:00:02Z",
      "course_title": "Mathematics Foundation",
      "chapter_name": "Algebra",
      "content_created_date": "2026-02-10T00:00:00Z"
    }
  ]
}
```

## Get Student Live Stream Attempts

```text
GET /api/v2.5/admin/users/{id}/live_stream_attempts/
```

Returns the student's live stream attempts. An attempt is recorded when the student opens the live stream content.

```bash
curl --request GET \
  --url 'https://your-domain.testpress.in/api/v2.5/admin/users/123/live_stream_attempts/?page=1&page_size=20' \
  --header 'Authorization: JWT <admin_token>'
```

<Tabs>
<TabItem value="ruby" label="Ruby">

```ruby
require 'uri'
require 'net/http'

url = URI('https://your-domain.testpress.in/api/v2.5/admin/users/123/live_stream_attempts/?page=1&page_size=20')
request = Net::HTTP::Get.new(url)
request['Authorization'] = 'JWT <admin_token>'

response = Net::HTTP.start(url.hostname, url.port, use_ssl: true) do |http|
  http.request(request)
end
puts response.body
```

</TabItem>
<TabItem value="python" label="Python">

```python
import requests

response = requests.get(
    "https://your-domain.testpress.in/api/v2.5/admin/users/123/live_stream_attempts/",
    params={"page": 1, "page_size": 20},
    headers={"Authorization": "JWT <admin_token>"},
)
print(response.json())
```

</TabItem>
</Tabs>

| Field | Description |
| --- | --- |
| `id` | ID of the live stream attempt record. |
| `title` | Live stream title. |
| `duration` | Live stream duration, formatted as a duration string. This is not the student's actual viewing duration. |
| `created` | Creation timestamp of the attempt record. |
| `course_title` | Title of the course containing the live stream. |
| `chapter_name` | Name of the chapter containing the live stream. |
| `content_created_date` | Date and time of the live stream content. |

This response does not include a separate student viewing-duration field. The existence of an attempt record does not establish full attendance or completion of the live stream.

Example response:

```json
{
  "count": 1,
  "next": null,
  "previous": null,
  "per_page": 20,
  "results": [
    {
      "id": 8820,
      "title": "Live Physics Revision",
      "duration": "1 hour",
      "created": "2026-02-15T14:00:00Z",
      "course_title": "Physics Foundation",
      "chapter_name": "Mechanics",
      "content_created_date": "2026-02-12T00:00:00Z"
    }
  ]
}
```

## Get Student Standalone Classes

```text
GET /api/v2.5/admin/users/{id}/standalone_classes/
```

Returns ended standalone live classes made available to the user identified by `id`, excluding guest-only classes. A class is included when it is available to the student through its audience rules; public classes are included for students who joined them.

```bash
curl --request GET \
  --url 'https://your-domain.testpress.in/api/v2.5/admin/users/123/standalone_classes/?page=1&page_size=20' \
  --header 'Authorization: JWT <admin_token>'
```

<Tabs>
<TabItem value="ruby" label="Ruby">

```ruby
require 'uri'
require 'net/http'

url = URI('https://your-domain.testpress.in/api/v2.5/admin/users/123/standalone_classes/?page=1&page_size=20')
request = Net::HTTP::Get.new(url)
request['Authorization'] = 'JWT <admin_token>'

response = Net::HTTP.start(url.hostname, url.port, use_ssl: true) do |http|
  http.request(request)
end
puts response.body
```

</TabItem>
<TabItem value="python" label="Python">

```python
import requests

response = requests.get(
    "https://your-domain.testpress.in/api/v2.5/admin/users/123/standalone_classes/",
    params={"page": 1, "page_size": 20},
    headers={"Authorization": "JWT <admin_token>"},
)
print(response.json())
```

</TabItem>
</Tabs>

| Field | Description |
| --- | --- |
| `uuid` | Public identifier of the standalone class. |
| `title` | Class title. |
| `session_type` | Type of live class, such as `One-on-One Live Class`, `Group Live Class`, or `Public Live Class`. |
| `instructor_name` | Instructor display name, or `null` when no instructor is set. |
| `start` | Class start timestamp. |
| `duration` | Class duration, returned as a formatted duration string, or `null` when no duration is available. |
| `attended` | `true` when the student has a recorded join time; otherwise `false`. |
| `joined_at` | Student join timestamp, or `null` when the student did not join. |
| `time_spent` | Student's recorded time in the class, formatted as a duration string; it is `null` when no time is recorded. |
| `has_ai_summary` | Whether an AI summary is available for the class. |
| `public_url` | Public URL for the class when one is available. |

`attended` indicates that a join record exists. It does not apply a minimum attendance duration. `time_spent` is the student's recorded participation time and is distinct from the class `duration`.

Example response:

```json
{
  "count": 2,
  "next": null,
  "previous": null,
  "per_page": 20,
  "results": [
    {
      "uuid": "2c4a1c6e-7d9c-4cc1-9c2a-8b1b8c4d5e61",
      "title": "Algebra Q&A",
      "session_type": "Group Live Class",
      "instructor_name": "Asha Rao",
      "start": "2026-02-16T10:00:00Z",
      "duration": "45 mins",
      "attended": true,
      "joined_at": "2026-02-16T10:03:00Z",
      "time_spent": "38 mins",
      "has_ai_summary": false,
      "public_url": "https://your-domain.testpress.in/live-classes/2c4a1c6e-7d9c-4cc1-9c2a-8b1b8c4d5e61/"
    },
    {
      "uuid": "7f8e9d0c-1b2a-4c3d-8e9f-0a1b2c3d4e5f",
      "title": "Geometry Workshop",
      "session_type": "Public Live Class",
      "instructor_name": null,
      "start": "2026-02-17T15:00:00Z",
      "duration": "1 hour",
      "attended": false,
      "joined_at": null,
      "time_spent": null,
      "has_ai_summary": false,
      "public_url": "https://your-domain.testpress.in/live-classes/7f8e9d0c-1b2a-4c3d-8e9f-0a1b2c3d4e5f/"
    }
  ]
}
```
