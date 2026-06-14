# Dockerfile

What is a Dockerfile? Before Docker can create an Image, it needs instructions describing **what should go inside that image**. Those instructions are written in a **Dockerfile**.

A **Dockerfile** is a plain text file that contains a series of commands telling Docker how to build an image. It defines things such as the base image to start from, files to copy, dependencies to install, ports to expose, and the command to run when a container starts.

For example:
```
FROM openjdk:21-jdk

WORKDIR /app

COPY target/myapp.jar app.jar

EXPOSE 8080

CMD ["java", "-jar", "app.jar"]
```

Reading this Dockerfile from top to bottom:

- Start with the `openjdk:21-jdk` image.
- Create and switch to the `/app` directory.
- Copy `myapp.jar` into the image.
- Document that the application uses port 8080.
- When a container starts, run `java -jar app.jar`.

When you execute:
```
docker build -t myapp .
```
Docker reads the Dockerfile and follows each instruction step by step to create an Image.


> [!NOTE]
> A Dockerfile is a text file containing instructions for building a Docker Image. Docker reads the Dockerfile, executes each instruction, and produces an Image that can later be used to create Containers.

---
# Volumes

After learning about containers, a natural question is:

**What happens to data when a container is deleted?**

By default, a container's filesystem is temporary. Any files created inside the container are stored in the container's writable layer. If the container is removed, that writable layer is removed as well, and all the data is lost.

For example, imagine you run a MySQL container and store thousands of customer records inside it. If you delete the container and create a new one, all those records would disappear because the data lived inside the container's writable layer.

This creates a problem because containers are designed to be disposable. We should be able to stop, remove, and recreate them at any time without losing important data.

This is where **Volumes** come in.

A **Docker Volume** is a storage area managed by Docker that exists outside a container's lifecycle. The volume lives on the host machine, while containers can read from and write to it. Since the volume is separate from the container, the data remains even if the container is stopped, deleted, or recreated.

Volumes are commonly used for:

- Databases (MySQL, PostgreSQL, MongoDB)
- Application logs
- User-uploaded files
- Configuration data
- Any data that must survive container restarts or replacements

An important thing to understand is that **containers are meant for running applications, not storing permanent data**. Containers come and go, but data should usually outlive them. Volumes solve this problem by separating the application from its data.

---

# Networks

After understanding containers, another important question arises:

**If containers are isolated from each other, how do they communicate?**

Imagine you have a simple application:

- A frontend container
- A backend container
- A database container

The frontend needs to call the backend, and the backend needs to connect to the database. If containers were completely isolated with no networking, they would never be able to talk to each other.

This is where **Docker Networks** come in.

A **Docker Network** is a virtual network that allows containers to communicate with each other and with the outside world. Docker creates and manages these networks automatically, giving containers their own IP addresses and network interfaces.

