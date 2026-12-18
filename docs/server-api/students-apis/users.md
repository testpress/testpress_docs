---
sidebar_position: 1
---


import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';



# Users

Users API gives you access to get basic information about other users present in the institute.

This endpoint protects the privacy of users. It is **NOT** possible to extra    personal details of all the users  from this endpoint. An admin however can extract the personal details using the Admin APIs.  


## Get Current authenticated user

This endpoint retrieves details of the authenticated user.

### HTTP Request

**GET** /api/v2.2/me/

### Fields

| Name        | Type        | Description |
| ----------- | ----------- |----------- |
| id          | int         | The user unique ID |
| batches     | array       | List of batches to which this user belongs |
| url         | string      | URL to get details of the user |
| username    | string      | Username of the user |
| first_name  | string      | First name of the user |
| last_name   | string      | Last name of the user |
| display_name| string      | Display name of the user (Concatenates first_name & last_name if   available. Falls back to username)|
|email|string|Email of the user|
|photo|string| Original photo uploaded by the user|
|large_image | string| Profile photo transformed to 256x256 px|
|medium_image| string | Profile photo transformed to 128x128 px|
|small_image | string | Profile photo transformed to 48x48 px |
|x_small_image |string | Profile photo transformed to 32x32 px |
|mini_image | string | Profile photo transformed to 24x24 px|
|birth_date|datestring|Birth date as provided by the user|
|gender|string|Gender as provided by the user. Can be "Male", "Female" or "Transgender"|
|address1|string|Address provided by the user|
|address2|string|Address provided by the user|
|city|string|City provided by the user|
|zip|string|Pincode provided by the user|
|state|string|State provided by the user|
|phone|string|Phone provided by the user|

<Tabs>
<TabItem value="URL" label="cURL">

```bash
curl --request GET \
  --url http://demo.testpress.in/api/v2.2/me/ \
  --header 'authorization: JWT eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6InRlc3RwcmVzcyIsInVzZXJfaWQiOjE3LCJlbWFpbCI6InRlc3RwcmVzcy5pbkBnbWFpbC5jb20iLCJleHAiOjE0NDc4MzMyMjl9.Ik_yi4lHbNbrRGhqmRpsW82Nls_O9lgXakk_syV-vSw' \
  --header 'cache-control: no-cache'
```

</TabItem>
<TabItem value="rb" label="Ruby">

``` rb
require 'uri'
require 'net/http'

url = URI("http://demo.testpress.in/api/v2.2/me/")

http = Net::HTTP.new(url.host, url.port)

request = Net::HTTP::Get.new(url)
request["authorization"] = 'JWT eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6InRlc3RwcmVzcyIsInVzZXJfaWQiOjE3LCJlbWFpbCI6InRlc3RwcmVzcy5pbkBnbWFpbC5jb20iLCJleHAiOjE0NDc4MzMyMjl9.Ik_yi4lHbNbrRGhqmRpsW82Nls_O9lgXakk_syV-vSw'
request["cache-control"] = 'no-cache'

response = http.request(request)
puts response.read_body
```

</TabItem>
<TabItem value="py" label="Python">

```py
import requests

url = "http://demo.testpress.in/api/v2.2/me/"

headers = {
    'authorization': "JWT eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6InRlc3RwcmVzcyIsInVzZXJfaWQiOjE3LCJlbWFpbCI6InRlc3RwcmVzcy5pbkBnbWFpbC5jb20iLCJleHAiOjE0NDc4MzMyMjl9.Ik_yi4lHbNbrRGhqmRpsW82Nls_O9lgXakk_syV-vSw",
    'cache-control': "no-cache"
    }

response = requests.request("GET", url, headers=headers)

print(response.text)

```


</TabItem>
<TabItem value="c" label="C#">

```c
var client = new RestClient("http://demo.testpress.in/api/v2.2/me/");
var request = new RestRequest(Method.GET);
request.AddHeader("cache-control", "no-cache");
request.AddHeader("authorization", "JWT eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6InRlc3RwcmVzcyIsInVzZXJfaWQiOjE3LCJlbWFpbCI6InRlc3RwcmVzcy5pbkBnbWFpbC5jb20iLCJleHAiOjE0NDc4MzMyMjl9.Ik_yi4lHbNbrRGhqmRpsW82Nls_O9lgXakk_syV-vSw");
IRestResponse response = client.Execute(request);
```
</TabItem>
</Tabs>

### Response 

```json
{
  "id": 17,
  "batches": [
    "EEE",
    "ECE",
    "Unique UPSC Batch",
    "POZITIVE ONLINE TEST SERIES",
    "OHC 2.23",
    "st std A",
    "IBPS Morning Batch",
    "UPSC Morning  Batch",
    "NEET Morning Batch",
    "IBPS Online Batch",
    "UPSC Evening Batch"
  ],
  "url": "http://demo.testpress.in/api/v2.2/users/17/",
  "username": "testpress",
  "display_name": "Divya",
  "first_name": "Divya",
  "last_name": "",
  "email": "testpress.in@gmail.com",
  "photo": "https://s3-ap-southeast-1.amazonaws.com/media.testpress.in/i/9b69ab73fc924813871b2ef1e2ef00fa.jpeg",
  "large_image": "https://s3-ap-southeast-1.amazonaws.com/media.testpress.in/i/493054067d1d4173a22d96b824d7f0c6.jpeg",
  "medium_image": "https://s3-ap-southeast-1.amazonaws.com/media.testpress.in/i/8d96dab06a82487ab3149b771fe5d479.jpeg",
  "small_image": "https://s3-ap-southeast-1.amazonaws.com/media.testpress.in/i/4023a394cd36472fa24db76e493192ce.jpeg",
  "x_small_image": "https://s3-ap-southeast-1.amazonaws.com/media.testpress.in/i/796fa9a9727a42e4a7faa015b0388af3.jpeg",
  "mini_image": "https://s3-ap-southeast-1.amazonaws.com/media.testpress.in/i/5f9215132af54acc8e72aed968582763.jpeg",
  "birth_date": "1994-08-27",
  "gender": "Female",
  "address1": "Chennai",
  "address2": "Chennai",
  "city": "Chennai",
  "zip": "600069",
  "state": "Tamil Nadu",
  "phone": "9043570576"
}
```

## Get a single user

This endpoint retrieves publicly available details of a single user.

This endpoint protects the privacy of users. If the requested user is same as authenticated user, then the response will be same as /api/v2.2/me/. Otherwise, personal contact details will not be available.

### HTTP Request

**GET** /api/v2.2/users/{id}

### URL Parameters

|Parameter|Description|
|---------|------------|
|id       |The unique id of the user to retrieve|

<Tabs>
<TabItem value=".URL" label="cURL">

```bash

curl --request GET \
  --url http://demo.testpress.in/api/v2.2/users/18/ \
  --header 'authorization: JWT eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6InRlc3RwcmVzcyIsInVzZXJfaWQiOjE3LCJlbWFpbCI6InRlc3RwcmVzcy5pbkBnbWFpbC5jb20iLCJleHAiOjE0NDc4MzMyMjl9.Ik_yi4lHbNbrRGhqmRpsW82Nls_O9lgXakk_syV-vSw' \
  --header 'cache-control: no-cache'

```
</TabItem>
<TabItem value="rb" label="Ruby">

``` rb
require 'uri'
require 'net/http'

url = URI("http://demo.testpress.in/api/v2.2/users/18/")

http = Net::HTTP.new(url.host, url.port)

request = Net::HTTP::Get.new(url)
request["authorization"] = 'JWT eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6InRlc3RwcmVzcyIsInVzZXJfaWQiOjE3LCJlbWFpbCI6InRlc3RwcmVzcy5pbkBnbWFpbC5jb20iLCJleHAiOjE0NDc4MzMyMjl9.Ik_yi4lHbNbrRGhqmRpsW82Nls_O9lgXakk_syV-vSw'
request["cache-control"] = 'no-cache'

response = http.request(request)
puts response.read_body

```
</TabItem>
<TabItem value="py" label="Python">

```py
import requests

url = "http://demo.testpress.in/api/v2.2/users/18/"

headers = {
    'authorization': "JWT eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6InRlc3RwcmVzcyIsInVzZXJfaWQiOjE3LCJlbWFpbCI6InRlc3RwcmVzcy5pbkBnbWFpbC5jb20iLCJleHAiOjE0NDc4MzMyMjl9.Ik_yi4lHbNbrRGhqmRpsW82Nls_O9lgXakk_syV-vSw",
    'cache-control': "no-cache"
    }

response = requests.request("GET", url, headers=headers)

print(response.text)
```
</TabItem>
<TabItem value="c" label="C#">

```c
var client = new RestClient("http://demo.testpress.in/api/v2.2/users/18/");
var request = new RestRequest(Method.GET);
request.AddHeader("cache-control", "no-cache");
request.AddHeader("authorization", "JWT eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6InRlc3RwcmVzcyIsInVzZXJfaWQiOjE3LCJlbWFpbCI6InRlc3RwcmVzcy5pbkBnbWFpbC5jb20iLCJleHAiOjE0NDc4MzMyMjl9.Ik_yi4lHbNbrRGhqmRpsW82Nls_O9lgXakk_syV-vSw");
IRestResponse response = client.Execute(request);
```
</TabItem>
</Tabs>

### Response 

```json

{
  "id": 18,
  "url": "http://demo.testpress.in/api/v2.2/users/18/",
  "username": "Vinoth",
  "display_name": "Vinoth Kumar",
  "first_name": "Vinoth",
  "last_name": "Kumar",
  "photo": "",
  "large_image": "",
  "medium_image": "",
  "small_image": "",
  "x_small_image": "",
  "mini_image": ""
}
```
## Forgot Password

Sends a password-reset email for a registered, active user in the institute. The institute can disable this endpoint with its `disable_forgot_password` setting.

### HTTP Request

**POST** /api/v2.2/password/reset/

Authentication is not required. Send the request body as JSON.

### Request Parameters

| Name | Type | Description | Optionality and validation |
| --- | --- | --- | --- |
| email | string | Email address associated with the account | Required; must be a valid, registered email address. The account must be active. |

The reset email is dispatched asynchronously. A successful request returns the submitted email address in a JSON response.

### Rate Limits

Requests are limited to 2 per 5 minutes for the same institute and email by the API throttle. The public-account limiter also allows up to 20 requests per hour per IP address and 3 requests per hour per email address. Exceeding a limit returns `429 Too Many Requests` with a `detail` message. A temporary rate-limit service failure returns `503 Service Unavailable` with the plain-text body `Service temporarily unavailable. Please try again later.`

### Request Example

```bash
curl --request POST \
  --url https://demo.testpress.in/api/v2.2/password/reset/ \
  --header 'content-type: application/json' \
  --data '{"email":"user@example.com"}'
```

### Responses

#### Success: `200 OK`

```json
{
  "email": "user@example.com"
}
```

The response email preserves the casing supplied in the request. Email lookup is case-insensitive.

#### Disabled by institute: `403 Forbidden`

```json
{
  "detail": "Forgot-password is disabled for this institute."
}
```

#### Validation error: `400 Bad Request`

```json
{
  "email": [
    "Email address is not valid. Please enter a registered email address"
  ]
}
```

If the email is missing or is not a valid email address, the API returns the serializer's standard email validation error. For an inactive account, the `email` field contains the applicable account-verification message and no reset email is sent. The message depends on the institute's verification method; for example:

```json
{
  "email": [
    "Your account is inactive. Please check your inbox for the verification email you received during registration. If you cannot find it, please contact your institute administrator."
  ]
}
```

## Update current user

Updates the authenticated user's profile. The request body must be JSON, and the `{id}` path parameter must identify the authenticated user. The request requires authentication and institute-level profile editing to be enabled, unless the authenticated user is an institute moderator.

### HTTP Request

**PUT** /api/v2.2/users/{id}/

### URL Parameters

| Parameter | Description |
| --- | --- |
| id | The unique ID of the authenticated user |

### Request Parameters

All fields below are optional. Fields not included in the request are unchanged.

| Name | Type | Description | Validation |
| --- | --- | --- | --- |
| password | string | Sets a new password | Minimum 6 characters; the old password is not required. Write-only. |
| first_name | string | First name | Optional; maximum 200 characters and name validation applies. |
| last_name | string | Last name | Optional; maximum 200 characters and name validation applies. |
| email | string | Email address | Optional; must be a valid email address, or blank. |
| birth_date | string | Birth date | Optional; format `DD/MM/YYYY`. |
| gender_code | string | Gender | Optional; must be one of `male`, `female`, or `trans`. |
| address1 | string | Address line 1 | Optional; maximum 100 characters. |
| address2 | string | Address line 2 | Optional; maximum 100 characters. |
| city | string | City | Optional; maximum 100 characters. |
| zip | string | Postal/PIN code | Optional; maximum 10 characters. |
| state_code | string | State or province code | Optional; must be a supported ISO 3166-2 code. |
| phone | string | Phone number | Optional; blank or exactly 10 digits. |
| photo | string | Base64-encoded profile photo | Optional; the image is decoded and processed using the crop parameters. Invalid Base64 data returns a photo validation error. |
| x_offset | integer | Horizontal photo crop offset | Optional. |
| y_offset | integer | Vertical photo crop offset | Optional. |
| crop_height | integer | Photo crop height | Optional. |
| crop_width | integer | Photo crop width | Optional. |

The password is updated without requiring the old password and is never included in the response. `username`, `display_name`, and the generated image URLs are response-only fields for this endpoint. When `photo` is supplied, the view updates the photo and generated image fields using the crop parameters.

### Request Example

```bash
curl --request PUT \
  --url https://demo.testpress.in/api/v2.2/users/17/ \
  --header 'authorization: JWT <JWT_TOKEN>' \
  --header 'content-type: application/json' \
  --data '{
    "first_name": "John",
    "last_name": "Appleseed",
    "password": "new-password"
  }'
```

### Response: `200 OK`

```json
{
  "id": 17,
  "url": "https://demo.testpress.in/api/v2.2/admin/users/17/",
  "username": "testpress",
  "display_name": "John Appleseed",
  "first_name": "John",
  "last_name": "Appleseed",
  "email": "user@example.com",
  "photo": "",
  "large_image": "",
  "medium_image": "",
  "medium_small_image": "",
  "small_image": "",
  "x_small_image": "",
  "mini_image": "",
  "x_offset": null,
  "y_offset": null,
  "crop_height": null,
  "crop_width": null,
  "birth_date": "27/08/1994",
  "gender": "Male",
  "gender_code": "male",
  "address1": "Chennai",
  "address2": "Chennai",
  "city": "Chennai",
  "zip": "600069",
  "state": "Tamil Nadu",
  "state_code": "IN-TN",
  "phone": "9043570576"
}
```
