# HTTP Communication Report

## Activity Information

| Item | Details |
|---|---|
| **Student Name** | Jude Burnea |
| **Course and Section** | BSIT 3 |
| **Subject** | Web Systems and Technologies |
| **Term / Week** | Prelim – Week 2 |
| **Activity** | Hands-On Activity 2: HTTP Requests and Postman API Testing |

## 1. Introduction

HTTP (HyperText Transfer Protocol) is how a client, such as a browser or an app, asks a server for data and how the server answers back. In this activity, I inspected a real HTTP request using Chrome Developer Tools and then tested seven API requests using Postman. The goal was to see how different HTTP methods and status codes work in practice, which will help me when I build the Task Management Web Service later.

## 2. Testing Environment

| Item | Details |
|---|---|
| Operating System | Windows |
| Browser | Google Chrome (Developer Tools, Network tab) |
| API Testing Tool | Postman (desktop app) |
| Public API | JSONPlaceholder – `https://jsonplaceholder.typicode.com` |
| Postman Collection | WST – Week 02 – HTTP API Testing |
| Collection Variable | `base_url` = `https://jsonplaceholder.typicode.com` |

JSONPlaceholder is a free fake API for testing. It *simulates* POST, PUT, PATCH, and DELETE requests, so these changes are not saved to a real database.

## 3. Browser Developer Tools Observations

I opened `https://jsonplaceholder.typicode.com/todos/1` in Chrome, opened DevTools (F12), selected the **Network** tab, and reloaded the page. The values below are what I saw in my own screenshots.

| Item | Observation |
|---|---|
| Request URL | `https://jsonplaceholder.typicode.com/todos/1` |
| Request Method | GET |
| HTTP Status Code | 200 OK |
| Content-Type (response) | `application/json; charset=utf-8` |
| Request Duration | 103.17 ms total (about 90.23 ms was waiting for the server response) |
| Server | cloudflare |
| Cache Status | HIT (`Cf-Cache-Status`) |
| X-Powered-By | Express |

**Response body:**

```json
{
  "userId": 1,
  "id": 1,
  "title": "delectus aut autem",
  "completed": false
}
```

**Some request headers sent by Chrome:** `Accept`, `Accept-Encoding: gzip, deflate, br, zstd`, `Accept-Language`, `Cache-Control: no-cache`, and `User-Agent` (Chrome on Windows). The `Cache-Control: no-cache` header appeared because I ticked **Disable cache** in DevTools.

**Interesting observation:** On my first reload, the status was **304 Not Modified** instead of 200. This happened because Chrome already had a saved copy and the server confirmed it had not changed, so the browser reused it. I ticked **Disable cache** and reloaded to get a normal 200 OK response.

### Screenshots

![Network tab overview](screenshots/browser-network-overview.png)

![Request details](screenshots/browser-request-details.png)

![Request details, continued](screenshots/browser-request-details-2.png)

![Request headers](screenshots/browser-request-details-3.png)

![Request timing](screenshots/browser-request-timing.png)

![JSON response](screenshots/browser-json-response.png)

## 4. API Testing Results

All requests used the URL format `{{base_url}}/todos...` from the collection variable.

| Request Number | HTTP Method | API Endpoint | Purpose | Expected Status Code | Actual Status Code | Response Description |
|---|---|---|---|---|---|---|
| 1 | GET | `/todos` | Retrieve all tasks | 200 | 200 OK | A JSON array of task objects (394 ms, 4.79 KB). |
| 2 | GET | `/todos/1` | Retrieve a single task | 200 | 200 OK | One JSON object: `userId` 1, `id` 1, `title` "delectus aut autem", `completed` false (386 ms, 1.14 KB). |
| 3 | POST | `/todos` | Create a new task | 201 | 201 Created | Returned my data (`userId` 1, title "Complete WST Week 2 Laboratory", `completed` false) with a new `id` of 201 (569 ms, 1.09 KB). |
| 4 | PUT | `/todos/1` | Replace an existing task | 200 | 200 OK | Returned the full object with the new title "Updated WST Laboratory Task" and `completed` true (1.13 s, 977 B). |
| 5 | PATCH | `/todos/1` | Update only the task status | 200 | 200 OK | Returned the full task. Only `completed` changed to true, and the title stayed "delectus aut autem" (585 ms, 965 B). |
| 6 | DELETE | `/todos/1` | Delete a task | 200 | 200 OK | Returned an empty JSON object `{}` (1.05 s, 894 B). |
| 7 | GET | `/todos/99999` | Request a task that does not exist | 404 | 404 Not Found | Returned an empty JSON object `{}` (704 ms, 905 B). |

All seven actual status codes matched the expected status codes.

### Notes on each request

**Request 1 and 2 (GET):** The first returns a list, while the second returns one object. For the single task, the four JSON properties are `userId` (which user owns the task), `id` (the task's own ID), `title` (the task description), and `completed` (true or false).

**Request 3 (POST):** I sent a JSON body and confirmed in Postman that the `Content-Type` header was `application/json`. The server replied with 201 Created and gave the new task an `id` of 201. This makes sense because the API already has 200 tasks. The task is not really stored, since JSONPlaceholder only simulates it.

**Request 4 and 5 (PUT and PATCH):** For PUT, I sent the whole task and got the whole task back with my changes. For PATCH, I sent only `{"completed": true}` and the response still had the original title, with only `completed` changed. This shows the difference between replacing and partially updating.

**Request 6 (DELETE):** The server returned 200 OK with an empty body. The task wasn't really removed because this is a simulated API.

**Request 7 (404):** The API only has tasks with IDs 1 to 200, so there is no task with ID 99999. The URL format is valid, but the resource itself doesn't exist, which is why the server answered 404 Not Found.

### Postman Screenshots

![Collection variable](screenshots/postman-collection-variable.png)

![GET All Tasks](screenshots/postman-get-all-tasks.png)

![GET Single Task](screenshots/postman-get-single-task.png)

![POST Create Task](screenshots/postman-post-create-task.png)

![POST request headers](screenshots/postman-post-headers.png)

![PUT Update Task](screenshots/postman-put-update-task.png)

![PATCH Update Task Status](screenshots/postman-patch-update-task.png)

![DELETE Task](screenshots/postman-delete-task.png)

![GET Nonexistent Task](screenshots/postman-get-nonexistent-task.png)

## 5. Questions and Answers

### 1. What is the difference between GET and POST?

GET is used to **retrieve** data from the server. In my test, `GET /todos/1` gave me the task with ID 1. A GET request doesn't need a body, and it shouldn't change anything on the server.

POST is used to **send** data to the server, usually to create something new. In my test, I sent a JSON body to `/todos`, and the server replied with 201 Created and a new task with an `id`. Unlike GET, POST carries data in the request body.

### 2. What is the difference between PUT and PATCH?

PUT **replaces** the whole resource. When I sent a PUT request with the complete task, the response showed the full object with my new title and status.

PATCH updates **only the fields I send**. When I sent only `{"completed": true}`, the response kept the original title ("delectus aut autem") and changed just the `completed` value.

So PUT is better when I want to replace everything, and PATCH is better when I only want to change one or two fields.

### 3. What happens when a DELETE request is sent?

A DELETE request asks the server to remove the resource at that URL. When I sent `DELETE /todos/1`, the server returned **200 OK** with an empty body `{}`. In a real API, the task would be removed from the database. In JSONPlaceholder, it is only simulated, so the task still exists if I request it again.

### 4. What is the purpose of the Content-Type header?

The Content-Type header tells the receiver what format the data is in. When I sent a POST request, the header `application/json` told the server that my body was JSON, so it could read it correctly. The server's responses also had `Content-Type: application/json; charset=utf-8`, which told Postman and Chrome how to display the data.

### 5. Why is it important to interpret HTTP status codes?

Status codes tell me whether a request worked and, if not, what kind of problem happened. In this activity, I saw 200 OK (success), 201 Created (a new resource was created), and 404 Not Found (the resource doesn't exist). I also saw 304 Not Modified in the browser, which meant the cached copy was still valid. Without reading these codes, I wouldn't know if a request succeeded or failed, or where to start fixing the problem.

## 6. Conclusion

In this activity, I inspected a real HTTP request in Chrome and tested seven requests in Postman using GET, POST, PUT, PATCH, and DELETE. All actual status codes matched the expected ones. I also learned how to use a collection variable (`base_url`) so I don't have to type the full URL in every request.
