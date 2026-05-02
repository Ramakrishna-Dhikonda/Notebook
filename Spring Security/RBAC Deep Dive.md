RBAC (Role-Based Access Control) is a way to protect APIs by controlling access based on user roles instead of writing custom logic for every user. In simple terms, users are assigned roles like ADMIN or USER, and each API defines which roles are allowed to access it. This makes the system clean, scalable, and easy to manage because you don’t need to hardcode conditions everywhere.

In a typical Spring Boot application using JWT, the flow starts when a user logs in. The server validates the credentials and generates a JWT token that contains user details along with roles. For example, the token payload might include something like username and roles. This token is sent back to the client, and for every subsequent request, the client includes it in the Authorization header. When the request reaches the server, a security filter extracts the token, validates its signature and expiry, and then reads the roles from it. These roles are then set into the SecurityContext, which is what Spring Security uses internally to make authorization decisions.

Once the roles are available in the SecurityContext, Spring Security checks whether the user is allowed to access a particular API. This can be done using annotations like `@PreAuthorize("hasRole('ADMIN')")` or through configuration where you define rules like certain endpoints are accessible only to ADMIN or both USER and ADMIN. If the user is not authenticated, the system returns a 401 error, and if the user is authenticated but does not have the required role, it returns a 403 error.

In terms of implementation, roles are usually stored in the database along with the user, then loaded using a UserDetailsService, converted into authorities (with a prefix like ROLE_), and included in the JWT at login time. During request processing, the JWT filter extracts these roles and sets them into Spring Security so that authorization checks can be applied.

There are a few important things to understand for interviews. Roles are essentially high-level permissions, and Spring internally treats them as authorities. JWT-based RBAC is stateless because roles are carried inside the token, so no session or database lookup is required for every request. However, this also means that if a user’s role changes in the database, the existing token will still have old roles until it expires, so systems often use short expiry or refresh tokens to handle that.

A common confusion is the difference between authentication and authorization. Authentication is about verifying who the user is (login), while authorization is about what the user is allowed to do (RBAC). Another common question is whether RBAC can work without JWT, and the answer is yes—it can also work with session-based authentication, but JWT makes it more scalable.

One limitation of RBAC is that it is role-based and not very flexible for complex scenarios like “a user can only access their own data.” For such cases, additional checks or more advanced models like attribute-based access control are used.

**Not all users should have full access—some should be limited to read-only, while others can have write permissions. How would you manage this?**

That’s exactly where **RBAC evolves into permission-based control** instead of just roles. 

Instead of giving only roles like USER or ADMIN, you define **fine-grained permissions** like `READ`, `WRITE`, `DELETE`, etc., and then assign those permissions to roles. So a USER role might have only READ permission, while ADMIN might have READ + WRITE.

In implementation, you typically store this as:

- User → has roles
- Role → has permissions

When the user logs in, along with roles, you also load their permissions and include them in the JWT payload (or derive them from roles). Then, during request processing, these permissions are extracted and set into the SecurityContext as authorities.

Now instead of checking roles like:
```Java
@PreAuthorize("hasRole('ADMIN')")
```

you check permissions:
```Java
@PreAuthorize("hasAuthority('WRITE')")
```

The way this works is: instead of saying “USER can write,” you define **API-specific permissions**, like `USER_WRITE_PROFILE`, `USER_WRITE_ORDER`, etc., or even simpler, `WRITE_PROFILE`, `WRITE_ORDER`. These permissions are either stored in DB or derived from roles, and then included in JWT (or fetched dynamically). Now, when a request comes, Spring Security doesn’t just check the role, it checks whether the user has the required permission for that specific API.

So for example, the same user might have:

- `READ_PROFILE`
- `WRITE_PROFILE`

But not:

- `WRITE_ADMIN_DATA`

Then your APIs are secured like:

- `/profile/update` → requires `WRITE_PROFILE`
- `/admin/update` → requires `WRITE_ADMIN_DATA`

So even though the role is same (`USER`), access differs because **permission being checked is different per API**.


---

**Let's look at the flow again!**

To implement RBAC in a Spring Boot application with JWT, the idea is to **assign roles to users, include those roles in the JWT during login, and then use Spring Security to authorize requests based on those roles**. You don’t build RBAC as a separate system—it naturally fits into the authentication flow.

You start by storing roles along with the user, usually in the database. A user might have roles like `USER` or `ADMIN`. When the user logs in, Spring Security uses a `UserDetailsService` to load the user and convert those roles into authorities (Spring internally expects something like `ROLE_ADMIN`). At this point, authentication is done.

After successful login, you generate a JWT token. While creating the token, you include roles inside the payload along with the username. This is important because in a stateless system, the server will rely on the token to know what roles the user has. The token is then sent back to the client.

For every request, the client sends this token in the Authorization header. A JWT filter (usually extending `OncePerRequestFilter`) intercepts the request, extracts the token, validates it, and then reads the roles from it. These roles are converted into authorities again and set into the `SecurityContext`. This step is what makes Spring Security aware of the user’s permissions for that request.

Once the roles are inside the `SecurityContext`, you configure access rules. This can be done either in the security configuration or using annotations. For example, you can define that `/admin/**` endpoints require the ADMIN role, while `/user/**` can be accessed by both USER and ADMIN. Alternatively, you can use annotations like `@PreAuthorize("hasRole('ADMIN')")` on specific methods. Spring will automatically check the roles before executing the method.

From that point, the flow is simple: if the token is valid and the user has the required role, the request is allowed. If the token is missing or invalid, the request is rejected as unauthorized. If the token is valid but the role is insufficient, the request is rejected as forbidden.

The key parts of implementation are: storing roles with users, loading them during authentication, embedding them in the JWT, extracting them in the filter, and configuring authorization rules. Once this pipeline is set up, RBAC works automatically for all secured endpoints.


---

**In a microservices architecture with multiple services, each service needs to enforce permissions for its own APIs. Would you implement this security logic in every Spring Boot service, or handle it differently? How would you approach it?**

In a microservices setup, you wouldn’t re-implement full security logic from scratch in every service, but **each service is still responsible for enforcing authorization on its own APIs**. The common pattern is to **centralize authentication** and **standardize authorization**, while keeping enforcement local.

The usual flow is: a user logs in through an **Auth service (or Identity Provider)**, which validates credentials and issues a JWT containing user info, roles, and possibly permissions. That token is then sent with every request. When the request hits your system, it often goes through an **API Gateway**, which can validate the token at a basic level (signature, expiry) and forward the request to downstream services.

Now inside each microservice, you don’t write everything again—you **reuse a shared security setup**. Typically, teams create a **common security library/module** (or starter) that includes:

- JWT validation logic
- Filter to extract and set authentication
- Utility to read roles/permissions
- Standard configuration

Every service just includes this dependency, so the core logic is reused and consistent.

Once the token is validated and user details are set in the SecurityContext, each microservice applies its own **authorization rules**, because only that service knows its business logic. For example:

- Order service checks `WRITE_ORDER`
- User service checks `WRITE_PROFILE`

This is usually done using annotations like `@PreAuthorize("hasAuthority('WRITE_ORDER')")` or config rules. So enforcement is **local**, but logic is **standardized**.

In more advanced setups, instead of embedding all permissions in JWT, services may call a **central authorization service** or use external tools like policy engines (e.g., Open Policy Agent), but for most applications, embedding roles/permissions in JWT is enough.

So the idea is:

- Authentication → centralized (Auth service)
- Token validation → shared/common logic
- Authorization → handled by each service based on its APIs

This avoids duplication while still keeping services independent.