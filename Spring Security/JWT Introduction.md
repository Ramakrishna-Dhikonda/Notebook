
JWT (JSON Web Token) is used in Spring Boot for authentication in a **stateless way**, meaning the server does not store any session. Instead, once the user logs in successfully, the server generates a token and sends it to the client, and the client sends that token with every subsequent requests.

A JWT is just a **string**, but it has three parts: 
- **Header :** The **header** contains metadata like the algorithm used.
- **Payload :** The **payload** contains user-related information like username, roles, and expiry.
- **Signature :** The **signature** is the most important part—it ensures the token has not been tampered with.

 The token is created by encoding the **header** and **payload** and then signing them using a **secret key**. This key is not the token itself; it is something the server keeps privately and uses to generate and validate tokens.

**Sample JWT token**

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.
eyJzdWIiOiJkZXYiLCJyb2xlIjoiVVNFUiIsImV4cCI6MTcxMDAwMDAwMH0.
SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c
```

**Decoded Parts**
```Json
// Header
{
  "alg": "HS256",
  "typ": "JWT"
}
// Payload
{
  "sub": "dev",
  "role": "USER",
  "exp": 1710000000
}
// Signature
HMACSHA256(
  base64(header) + "." + base64(payload),
  secret_key
)
```


**Sample login response** 👉 After login, server sends JWT to client

```
HTTP/1.1 200 OK
Content-Type: application/json

{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

**Sample Request with JWT to Server**

```
GET /api/users HTTP/1.1
Host: example.com
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```


The token is generated when a user logs in. The server takes user details (like username and roles), creates a payload, encodes it, and then creates a signature using the secret key. This final combination becomes the JWT. The token is then sent to the client, and the client stores it (in memory, local storage, or cookies depending on implementation). From that point, every request from the client includes the token in the `Authorization` header.

When a request comes to the server, the server does not look into any database or session to validate the user. Instead, it extracts the token, splits it into parts, and **recomputes the signature using the same secret key**. If the newly generated signature matches the one in the token, and the token is not expired, the request is considered valid. This is why JWT is stateless—the server does not store tokens, it only stores the secret key and uses it to verify authenticity.

An important point is that JWT is **not encrypted by default**, it is only Base64 encoded. That means anyone can decode the payload and see the data, but they cannot modify it without breaking the signature. If someone tries to change the payload (for example, changing role from USER to ADMIN), the signature will no longer match, and the server will reject the request.

The secret key used for signing is stored only on the server side, usually in configuration files like `application.properties`, environment variables, or secure systems like secret managers in production. The client never gets access to this key, which is why it cannot generate or modify valid tokens.

Now coming to security concerns: since JWT is a **bearer token**, whoever has the token can use it. So yes, if someone steals your JWT, they can access your account until the token expires. This does not mean JWT is insecure—it just means the security depends on how well you protect the token. To minimize risk, applications use HTTPS, short expiration times, refresh tokens, and secure storage mechanisms like HTTP-only cookies.

HTTPS plays a crucial role here. It encrypts the entire communication between client and server using TLS. During the TLS handshake, the client and server establish a shared session key securely. All data, including the JWT, is encrypted using this key while being transmitted. Even if a hacker intercepts the network traffic, they only see encrypted data and cannot read the token because they do not have the session key.

You might wonder: if the client can decrypt the response, why can’t a hacker do the same? The reason is that only the client and server participate in the secure key exchange during the TLS handshake, so only they have the session key. The hacker, who is just observing the network, never gets access to that key.

If we go deeper, even if someone somehow manages to steal the session key, it would only affect that particular session. Modern TLS uses forward secrecy, meaning keys are temporary and rotated frequently, so past and future sessions remain secure. Also, stealing a session key is not possible through simple network interception—it usually requires compromising the client or server itself, which is a much harder problem.

So in summary, JWT works by embedding user information inside a signed token, allowing the server to validate requests without storing sessions. The signature ensures integrity, the secret key ensures authenticity, and HTTPS ensures that the token is not exposed during transmission. The only real risk is token theft, which is handled through proper security practices like encryption, expiry, and secure storage.


---

**How would you secure your application? By default, it runs over HTTP, which isn’t secure—so how would you protect it? How would you enable HTTPS for your app? Briefly explain.**

By default a Spring Boot application runs over HTTP, which means data (including headers like JWT) is sent in plain text. To secure it, we enable **HTTPS**, which encrypts all communication using TLS so that data cannot be intercepted or read.

To enable HTTPS, the server needs an **SSL/TLS certificate** and a **private key**. In Spring Boot, this is usually configured using a keystore file (like `.jks` or `.p12`) that contains the certificate and key.

First, you generate or obtain a certificate (self-signed for local, CA-issued for production). Then you configure it in `application.properties` like:

```
server.port=8443  
server.ssl.key-store=classpath:keystore.p12  
server.ssl.key-store-password=yourpassword  
server.ssl.key-store-type=PKCS12  
server.ssl.key-alias=tomcat
```

Once this is set, the application runs on HTTPS (e.g., `https://localhost:8443`), and all requests are encrypted.

In real-world production, HTTPS is often handled at a **reverse proxy or load balancer** (like Nginx or cloud gateways), which terminates SSL and forwards traffic to the app internally. This keeps certificate management centralized and simpler.

In simple terms, securing the app means:

- Use HTTPS instead of HTTP
- Configure SSL certificate
- Ensure all communication is encrypted

---

**Keystore File**

A **keystore file** is basically a secure file that stores your application’s **private key and certificate**. You can think of it like a locked container. 
- The certificate is used to prove the server’s identity to clients (like browsers), and.
- The private key is used to **encrypt and decrypt data during HTTPS communication**. 
In Spring Boot, this keystore (like `.jks` or `.p12`) is configured so the server can establish secure connections.

**ENCRYPTION**

Now, **encryption** is the process of converting readable data (called plaintext) into an unreadable format (called ciphertext) using a key. Only someone who has the correct key can convert it back (decrypt it). The goal is to ensure that even if someone intercepts the data, they cannot understand it.

For example, normal data (plaintext) might look like:

```
username=dev&password=1234
```

After encryption, it might look like:

```
x8A9kL0pQz7vW3eR2tY6...
```

This encrypted data looks like **random characters or noise**, and it has no meaning unless you have the key to decrypt it.

In HTTPS, when data is sent:

- The client and server first agree on a secret key (via TLS handshake)
- Then all data is encrypted using that key
- Anyone intercepting it only sees unreadable ciphertext

So in simple terms:

- Keystore → stores keys and certificates securely
- Encryption → converts readable data into unreadable form
- Encrypted data → looks like random, meaningless characters