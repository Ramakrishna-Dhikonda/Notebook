## What is REST?

REST (Representational State Transfer) is an architectural style used to design web services. It allows different systems to communicate over HTTP in a simple and standardized way. In REST, everything is treated as a resource, and each resource is identified by a URL. For example, /users/101 represents a specific user. We use standard HTTP methods like GET, POST, PUT, and DELETE to perform operations on these resources.

## Principles of REST

REST is not just about APIs—it follows some core principles.

- The first is **statelessness**, which means every request from the client must contain all the information needed to process it. The server does not store client state between requests. This makes the system scalable and easier to maintain.
- The second is **client-server decoupling**, where the frontend and backend are independent. The client only cares about the API, not how the server is implemented. This allows both sides to evolve separately.
- Another important principle is **uniform interface**, which means using standard HTTP methods and predictable URL structures. For example, using GET to fetch data and POST to create data, instead of custom actions.
- There is also **resource-based design**, where everything is treated as a resource (like users, orders, products), and each resource is uniquely identifiable via a URL.
- Finally, **cacheability** allows responses to be cached so that repeated requests can be served faster without hitting the server again.


## Why do we need REST?

Before REST, systems often used tightly coupled communication methods, which made integration difficult. REST solves this by providing a simple, standardized way for systems to communicate over HTTP. It is lightweight compared to protocols like SOAP, and it works well with web and mobile applications.

REST is widely used because it is scalable, easy to understand, and language-independent. A frontend written in React, a mobile app, and a backend written in Java can all communicate easily using REST APIs.

---

**Important things you must know as a Java developer**

- As someone building REST APIs (usually with Spring Boot), you should understand how to design clean and meaningful endpoints. For example, instead of /getUsers, you should use /users with a GET request. Naming and structure matter a lot.
- You should also know HTTP methods properly—GET for fetching data, POST for creating, PUT for updating, PATCH for partial updates, and DELETE for removing resources. Misusing these is a common mistake.
- Another important concept is HTTP status codes. You should return proper responses like 200 (OK), 201 (Created), 400 (Bad Request), 404 (Not Found), and 500 (Internal Server Error). This helps clients understand what happened.
- You should also understand request and response structure, usually in JSON format. Handling request bodies, query parameters, and path variables is basic but essential.
- Error handling is very important in real projects. Instead of returning raw exceptions, you should return structured error responses with meaningful messages.
- Security is another key aspect. REST APIs are usually secured using authentication mechanisms like tokens (for example JWT), and should not expose sensitive data.
- Finally, you should know that REST APIs are stateless, so things like sessions are avoided. Instead, authentication data is sent with every request.


**Sample REST API design:**

```
Users

POST /api/v1/users

GET /api/v1/users
GET /api/v1/users/{userId}

PUT /api/v1/users/{userId}
PATCH /api/v1/users/{userId}
DELETE /api/v1/users/{userId}
```
