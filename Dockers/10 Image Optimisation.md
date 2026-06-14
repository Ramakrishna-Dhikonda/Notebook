## Image Optimization

After learning how Docker images are built, an important question arises:

**Why should we care about image size?**

Imagine you build a Spring Boot application and the resulting image is 2 GB in size. Every time you push that image to a registry, Docker has to upload 2 GB. Every server that deploys the application must download 2 GB. Containers take longer to start, deployments become slower, and storage costs increase.

In a small project this might not matter much, but in large organizations where hundreds of services are deployed multiple times a day, image size has a direct impact on build times, deployment speed, network usage, and infrastructure costs.

This is why **Image Optimization** is important.

Image optimization is the process of building Docker images that are smaller, faster, more secure, and easier to distribute. The goal is not simply to reduce size, but also to improve build performance and minimize unnecessary content.

One of the biggest causes of large images is choosing the wrong base image. Consider:

```dockerfile
FROM ubuntu
```

Ubuntu contains many tools and packages that a Java application may never use. Instead, using a smaller runtime image can significantly reduce image size.

```dockerfile
FROM eclipse-temurin:21-jre
```

or even:

```dockerfile
FROM eclipse-temurin:21-jre-alpine
```

By starting with a smaller base image, the final image becomes much smaller because every layer built on top of it inherits that smaller foundation.

Another important optimization comes from understanding **layers**. Every `RUN`, `COPY`, or `ADD` instruction creates a new layer. If multiple commands can be combined into a single `RUN`, Docker creates fewer layers.

For example:

```dockerfile
RUN apt-get update
RUN apt-get install -y curl
RUN apt-get install -y wget
```

creates multiple layers.

A better approach is:

```dockerfile
RUN apt-get update && \
    apt-get install -y curl wget
```

Now Docker creates only one layer for the installation process.

A very common mistake is copying unnecessary files into the image. Suppose your project contains:

```text
target/
.git/
.idea/
logs/
README.md
```

If Docker copies everything, the image becomes larger than necessary. To prevent this, Docker provides a `.dockerignore` file.

```text
.git
.idea
logs
```

Files listed in `.dockerignore` are excluded from the build context, reducing image size and build time.

One of the most powerful optimization techniques is **Multi-Stage Builds**.

Consider a Spring Boot application. During the build process, you need Maven, source code, and dependencies. However, once the application is built, the running container only needs the final JAR file.

Without optimization:

```text
Image contains:
- Maven
- Source Code
- Build Cache
- JAR File
```

A lot of unnecessary files end up in production.

With a multi-stage build:

```dockerfile
FROM maven:3.9-eclipse-temurin-21 AS builder

WORKDIR /app

COPY . .

RUN mvn clean package

FROM eclipse-temurin:21-jre

COPY --from=builder /app/target/app.jar app.jar

ENTRYPOINT ["java","-jar","app.jar"]
```

The first stage builds the application. The second stage starts from a clean Java runtime image and copies only the final JAR file. Maven, source code, and build artifacts never make it into the final image.

This often reduces image size by hundreds of megabytes.

Image optimization is also important for security. Every package included in an image is another potential vulnerability. If an image contains tools that are never used, they increase the attack surface without providing any value. Smaller images generally contain fewer packages and therefore fewer security risks.

A useful way to think about image optimization is:

```text
Remove what you don't need.
Reuse what you already have.
Ship only what is required to run the application.
```

For a typical Spring Boot application, the most effective optimization techniques are:

- Use a lightweight base image.
    
- Use `.dockerignore` to exclude unnecessary files.
    
- Combine related `RUN` commands when appropriate.
    
- Use Multi-Stage Builds.
    
- Include only runtime dependencies in the final image.
    
- Avoid installing unnecessary packages.
    

The key idea is:

> An optimized Docker image contains only what is necessary to run the application. Smaller images build faster, deploy faster, consume less storage, improve security, and make containerized applications more efficient to operate.