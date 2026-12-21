---
sidebar_position: 5
---

# Student Reports

Student Reports are general-purpose Admin APIs for retrieving an individual student's learning activity, performance, and attendance records.

All endpoints require an authenticated Admin API request. Send the admin token in the `Authorization` header:

```text
Authorization: JWT <admin_token>
```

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

Returns the exam attempts for the user identified by `id`. This endpoint does not define additional query filters beyond pagination.

```bash
curl --request GET \
  --url https://your-domain.testpress.in/api/v2.5/admin/users/123/attempts/?page=1&page_size=20 \
  --header 'Authorization: JWT <admin_token>'
```

Each result includes the attempt `id`, attempt `date`, exam `title`, and the following performance fields:

| Field | Description |
| --- | --- |
| `result` | The result label: `Not taken`, `Pass`, or `Fail`. |
| `total_questions` | Number of questions in the exam. |
| `correct_answers_count` | Number of correct answers. |
| `incorrect_answers_count` | Number of incorrect answers. |
| `unanswered_count` | Number of unanswered questions. |
| `score` | The attempt score. It is `NA` while the attempt is pending evaluation and can be `null` when a scaled score is configured but is not available. |
| `percentage` | The attempt percentage, returned as an integer. |
| `rank` | The student's rank for the exam when ranking is available. |
| `toppers_score` | The top score when ranking is enabled; otherwise `null`. |
| `time_taken` | The time spent on the attempt, formatted as a duration such as `2:47:53`. |
| `remaining_time` | The remaining exam time, formatted as a duration, or `null` when unavailable. |
| `course_title`, `chapter_name` | The course and chapter containing the exam, when the attempt is linked to course content. |
| `content_created_date` | The course-content date, or the exam start date when no course-content date is available. |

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
| `start_date` | Include records created on or after this date. |
| `end_date` | Include records created on or before this date. |
| `course` | Filter by course ID. |
| `chapter` | Filter by chapter ID. |
| `page` | Page number. |
| `page_size` | Number of results per page. |

`start_date` and `end_date` are date filters. `end_date` includes the full specified day. `course` and `chapter` filter by the course or chapter containing the watched video content.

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
| `last_watched_date` | Last modification timestamp returned for the watch record. |
| `course_title`, `chapter_name` | Course and chapter containing the video. |
| `content_created_date` | Date of the video content. |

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

Returns the recorded video conference attempt records for the user identified by `id`. It is not a list of every scheduled conference class; a result represents a conference record associated with the student.

```bash
curl --request GET \
  --url https://your-domain.testpress.in/api/v2.5/admin/users/123/video_conference_attempts/?page=1&page_size=20 \
  --header 'Authorization: JWT <admin_token>'
```

| Field | Description |
| --- | --- |
| `id` | ID of the student's conference attempt record. |
| `title` | Video conference title. |
| `join_time` | Timestamp recorded when the student joined; it can be `null`. |
| `leave_time` | Timestamp recorded when the student left; it can be `null`. |
| `duration` | Recorded attendance duration, formatted as a duration string; it can be `null`. |
| `created` | Creation timestamp of the attempt record. |
| `course_title`, `chapter_name`, `content_created_date` | Course-content context for the conference. |

`join_time`, `leave_time`, and `created` are datetime values in the API's normal ISO 8601 response format. A record with a missing join or leave timestamp is returned with the corresponding field as `null`; these records should not be treated as a complete schedule or as proof of full-class attendance.

## Get Student Live Stream Attempts

```text
GET /api/v2.5/admin/users/{id}/live_stream_attempts/
```

Returns live stream attempt records for the user identified by `id`. An attempt is a recorded student/live-stream association created for the live-stream content.

```bash
curl --request GET \
  --url https://your-domain.testpress.in/api/v2.5/admin/users/123/live_stream_attempts/?page=1&page_size=20 \
  --header 'Authorization: JWT <admin_token>'
```

| Field | Description |
| --- | --- |
| `id` | ID of the live stream attempt record. |
| `title` | Live stream title. |
| `duration` | Configured live stream duration, formatted as a duration string. This is the live stream duration, not the student's actual viewing duration. |
| `created` | Creation timestamp of the attempt record. |
| `course_title`, `chapter_name`, `content_created_date` | Course-content context for the live stream. |

This response does not include a separate student viewing-duration field. The existence of an attempt record does not establish full attendance or completion of the live stream.

## Get Student Standalone Classes

```text
GET /api/v2.5/admin/users/{id}/standalone_classes/
```

Returns ended standalone live classes made available to the user identified by `id`, excluding guest-only classes. A class is included when it is available to the student through its audience rules; public classes are included for students who joined them.

```bash
curl --request GET \
  --url https://your-domain.testpress.in/api/v2.5/admin/users/123/standalone_classes/?page=1&page_size=20 \
  --header 'Authorization: JWT <admin_token>'
```

| Field | Description |
| --- | --- |
| `uuid` | Public identifier of the standalone class. |
| `title` | Class title. |
| `session_type` | Type of live class, such as `One-on-One Live Class`, `Group Live Class`, or `Public Live Class`. |
| `instructor_name` | Instructor display name, or `null` when no instructor is set. |
| `start` | Class start timestamp. |
| `duration` | Actual class duration in seconds when recorded; otherwise the scheduled duration. It is returned as a formatted duration string and can be `null`. |
| `attended` | `true` when the student has a recorded join time; otherwise `false`. |
| `joined_at` | Student join timestamp, or `null` when the student did not join. |
| `time_spent` | Student's recorded time in the class, formatted as a duration string; it is `null` when no time is recorded. |
| `has_ai_summary` | Whether an AI summary is available for the class. |
| `public_url` | Public URL for the class when one is available. |

`attended` indicates that a join record exists. It does not apply a minimum attendance duration. `time_spent` is the student's recorded participation time and is distinct from the class `duration`.
