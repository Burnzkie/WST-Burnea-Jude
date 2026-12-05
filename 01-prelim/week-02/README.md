# Web Systems and Technologies – Hands-On Activity 2: HTTP Requests and Postman API Testing

## Student Name

Jude Burnea

## Course and Section

BSIT 3

## Activity Title

Hands-On Activity 2: HTTP Requests and Postman API Testing (Prelim – Week 2)

## Activity Objectives

- To inspect an HTTP request and response using Chrome Developer Tools.
- To create a Postman collection with a collection variable.
- To test GET, POST, PUT, PATCH, and DELETE requests and a 404 error case.
- To record the actual HTTP status codes and responses.
- To document the results in a report and export the Postman collection.

## Tools Used

- Google Chrome (Developer Tools, Network tab)
- Postman (desktop app)
- Visual Studio Code
- Git and GitHub
- Windows PowerShell

## Public API Used

**JSONPlaceholder** – `https://jsonplaceholder.typicode.com`

This is a free fake API for testing. It simulates POST, PUT, PATCH, and DELETE requests, so these changes are not saved permanently. The Postman collection uses a variable `base_url` for the API address.

## Summary of API Testing Results

| # | Request | Method | Endpoint | Expected | Actual |
|---|---|---|---|---|---|
| 1 | GET All Tasks | GET | `/todos` | 200 | 200 OK |
| 2 | GET Single Task | GET | `/todos/1` | 200 | 200 OK |
| 3 | POST Create Task | POST | `/todos` | 201 | 201 Created |
| 4 | PUT Update Task | PUT | `/todos/1` | 200 | 200 OK |
| 5 | PATCH Update Task Status | PATCH | `/todos/1` | 200 | 200 OK |
| 6 | DELETE Task | DELETE | `/todos/1` | 200 | 200 OK |
| 7 | GET Nonexistent Task | GET | `/todos/99999` | 404 | 404 Not Found |

All actual status codes matched the expected ones. Some observations:

- The POST request returned a new task with `id` 201, even though it is not really saved.
- The PUT response returned the full task with the new title, while the PATCH response kept the original title and changed only `completed`.
- The DELETE request returned 200 OK with an empty body `{}`.
- The 404 response happened because no task with ID 99999 exists (the API only has IDs 1 to 200).
- In Chrome DevTools, my first reload showed 304 Not Modified because of the browser cache. After disabling the cache, the request showed 200 OK in 103.17 ms.

## Screenshots

### Browser Developer Tools

![Network tab overview](screenshots/browser-network-overview.png)

![Request details](screenshots/browser-request-details.png)

![JSON response](screenshots/browser-json-response.png)

### Postman

![GET All Tasks](screenshots/postman-get-all-tasks.png)

![GET Single Task](screenshots/postman-get-single-task.png)

![POST Create Task](screenshots/postman-post-create-task.png)

![PUT Update Task](screenshots/postman-put-update-task.png)

![PATCH Update Task Status](screenshots/postman-patch-update-task.png)

![DELETE Task](screenshots/postman-delete-task.png)

![GET Nonexistent Task](screenshots/postman-get-nonexistent-task.png)

More screenshots (request headers, timing, and the collection variable) are included in the [HTTP Communication Report](http-communication-report.md).

## HTTP Communication Report

Full details, the results table, and my answers to the five questions are in [http-communication-report.md](http-communication-report.md).

The exported Postman collection is in [postman/WST_Week02_HTTP_API_Testing.postman_collection.json](postman/WST_Week02_HTTP_API_Testing.postman_collection.json).

## Learning Reflection

**1. What did you learn about HTTP requests and responses?**

I had already used HTTP requests and Postman several times before, so most of this activity was practice and review for me. It still helped me organize what I know. Each request has a method, a URL, headers, and sometimes a body, and each response has a status code, headers, and a body. Looking at the same request in Chrome DevTools made it clearer that the browser does the same thing Postman does, such as the `Accept` and `Content-Type` headers and the timing details. I also saw how caching can change the result, since my first reload showed 304 instead of 200.

**2. How does Postman help developers test and troubleshoot web services?**

Postman lets me send requests without building a frontend first. I can choose the method, add a JSON body and headers, and see the status code, response time, and response size right away. Collections and variables like `base_url` keep the requests organized and save me from retyping the full URL. When something fails, the response and the error message help me find where the problem is. I can also export the collection so other people can run the same tests.

**3. Why are HTTP status codes important in web application development?**

Status codes tell the client what happened to its request. A 200 means success, a 201 means something was created, a 404 means the resource was not found, and so on. Because of them, the frontend can decide what to show the user, and the developer can quickly tell if the problem is in the request or on the server. Using the correct status code in my own API will make it easier for others, and for me, to use and debug.

**4. How will your knowledge of API communication help you develop the Task Management Web Service?**

The requests I tested follow the same pattern as the Task Management Web Service. Getting all tasks, getting one task, creating a task, updating a task, updating only its status, deleting a task, and handling a task that doesn't exist all match the planned REST API. I can use the same structure for the endpoints, return suitable status codes such as 201 for creating and 404 for missing tasks, and test each endpoint in Postman while I develop the Laravel backend.
