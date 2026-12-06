---
title: "REST API vs REST: What REST Means and Why It Exists"
slug: rest-api-vs-rest
date: 2026-12-06
description: "REST is not an API or a standard. It is an architectural style on top of HTTP. What HTTP solved, what was still missing, and how REST filled the gap."
tags: ["REST", "HTTP", "API Design", "Backend"]
cover: "https://raw.githubusercontent.com/Vishal287/blog-posts/main/images/rest-api-vs-rest-cover.png"
draft: false
---

When we start our backend developer journey, there is one name we hear again and again. We talk about it everywhere, and it's a fundamental part of client-server architecture. As expected, we start our journey by learning and implementing that concept: the REST API.

But when we start learning more about it, we run into a lot of confusion. It's a real problem, because we learn it and implement it, but when we need to explain it, we get confused. Some places call it a REST API, and sometimes we hear it called the REST standard. So here I'll go through it and explain what REST actually is, why it exists and how it was introduced. Let's start.

## How it started

When the internet grew and the World Wide Web (WWW) became popular, people around the world started to develop web applications. That was the starting point of the simple client-server architecture. If we think about it deeply, it's just one call over the internet to a specific IP address to send or ask for some information. It's a simple thing, so there's no problem, right?

But as the internet developed, some developers started to see issues. In one internet call, we simply send a query, which is a string, and on the other side the server responds accordingly, reading or sending information based on that query. But here is the issue: there was no standard that defined how to indicate a confirmation or an error.

Think about it like this. My browser sends a request to google.com and gets something back, but how do I know what that response means? Did the request work, was the page not found, or did something fail on Google's server? Without a standard way to say this, I just assume Google's server isn't responding or is down. This causes two issues:

1. I'm only assuming. I don't know whether the issue is in my request, in the internet, or whether Google's server is actually down.
2. Because the reason is unclear, I'm not able to fix the issue.

At scale, this becomes a major issue as the internet grows and more advanced systems start to be built. To solve this issue, HTTP came into the picture.

## What is an HTTP API?

To solve the problem, **HTTP (Hypertext Transfer Protocol)** defined some standards. Tim Berners-Lee created it in 1991, and today it's maintained as IETF standards (RFC 9110 is the current one). It defines what a request should look like, how we know whether it's a read request or a write request, how we know the result or confirmation of that request, and what should be included in a request. These standards (rules) were discussed and finalized for all applications, servers and clients around the world to follow. Any API that runs over HTTP is called an **HTTP API**.

HTTP introduced methods, the request body, status codes, responses, headers and some security rules. For example, when we make a read request, it includes the request method, headers and so on, and the server needs to send the response with a proper status code so the client can act accordingly and we know the actual result of that request. Now both the client and the server follow the same standard, so the issue is solved.

Here are some examples:

**HTTP status codes:**

- `1xx`: Informational
- `2xx`: Success
- `3xx`: Redirection
- `4xx`: Client error
- `5xx`: Server error

**HTTP methods:**

- `GET`
- `POST`
- `PUT`
- `PATCH`
- `DELETE`
- `OPTIONS`

A read request and its response look like this:

```http
GET /users/42 HTTP/1.1
Host: api.example.com
Accept: application/json
```

```http
HTTP/1.1 200 OK
Content-Type: application/json

{ "id": 42, "name": "Asha" }
```

If the user doesn't exist, the server sends `404 Not Found` instead, so the client knows exactly what happened.

## The next problem

But as time went on, another problem came up. HTTP only defines the standard for what a request and a response look like. HTTP defines what each method means (for example, `GET` should only read data, and `PUT` and `DELETE` are idempotent, which means sending the same request twice has the same effect as sending it once), but it didn't say how to design your endpoints. So developers built applications based on their own standards, and that became a bigger problem.

When other developers went through that code, it was time-consuming and very complex to change, because just by reading an API endpoint, a developer didn't know which API did what work. On the internet, this information is sent in a simple string format.

To solve this issue, REST was introduced. It's not an API, and it's not a standard either. It's an **architectural style**, and when we follow this style to develop an API, it's called a REST API.

## What is REST?

REST is an architectural style that Roy Fielding described in his PhD dissertation in 2000. It's used to develop APIs in an easy, consistent and scalable way. Its core idea is to design the API around **resources** (users, orders, products), not actions. Developing the application doesn't complete the work; managing it is also part of the cycle. As developers, we need to write code that follows a standard, so other developers aren't confused and can understand the code. Developing APIs using REST is easy and scalable, and that's why it became so popular.

REST defines rules like where and when to use which API method, which method to use for which request, and which status code to send in which scenario.

Here is what REST means:

- **Representational:** When you request data from a server, it's represented in a certain format, and that format is the same on both sides. Usually we use one of two major formats: JSON or XML.
- **State:** The data you receive shows the current state of the resource, for example a user as it's stored on the server right now.
- **Transfer:** It means using the standard methods to move (transfer) the data.

Let's understand what these actually mean with some examples:

- When we send a read request, we now know to use the `GET` method, with no request body and all the required standard headers. On the server side, it sends the data with a proper response status code so the client can act on it.
- When we send a write request, it's recommended to use `POST` when the data is completely new, and `PUT`/`PATCH` when we're modifying something. `PUT` replaces the whole resource, and `PATCH` changes only some fields. These requests include a request body. When the data isn't in the proper format, the server throws a `4xx` status code with a message, so the client can act on it and the user can change their data accordingly.
- Similarly, when we need to delete information from the server, we use `DELETE`, and it doesn't contain a request body.

## How is the code different with and without REST?

Here are some API endpoints that show the difference:

| Use case | Action-style endpoints | RESTful endpoints |
| :--- | :--- | :--- |
| Get users from the server | `POST /get-users` | `GET /users` |
| Create a user on the server | `POST /create-user` | `POST /users` |
| Update a user on the server | `POST /update-user` | `PUT /users/:id` or `PATCH /users/:id` |
| Delete a user on the server | `DELETE /delete-user` | `DELETE /users/:id` |
| Get a user from the server by ID | `GET /get-user/:id` | `GET /users/:id` |

You can see the difference here. Using REST is very simple, easy and understandable, because it defines the endpoint once with different methods. By using the method, the server knows which request is a read, write or delete, and the endpoints are clear and readable.

When we don't follow REST, we need to define a separate endpoint for each piece of work, and there's no proper rule for which method to use for which purpose. On the server side, the application is hard to manage and scale.

I hope the difference is clear now and your confusion is cleared up.
