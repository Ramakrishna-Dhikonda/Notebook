When people hear "Docker", they often think it's a single application. In reality, Docker is made up of several components that work together to build, manage, and run containers.

Docker uses a client-server architecture. The **Docker client** talks to the **Docker daemon**, which does the heavy lifting of building, running, and distributing your Docker containers. The Docker client and daemon can run on the same system, or you can connect a Docker client to a remote Docker daemon. 

The Docker client and daemon communicate using a REST API, over UNIX sockets or a network interface.

---

**The Core Components**

- Docker Client
- Docker Daemon
- Docker Registry
### Docker Client

The Docker Client itself does not create containers, build images, or download anything. Its only job is to **take your command and send it to the Docker Daemon**, which does the actual work.

Think of it like sending a message on WhatsApp. You type and send the message using the app, but the app doesn't deliver the message directly. It sends it to WhatsApp's servers, which handle the delivery. Similarly, the Docker Client sends your requests to the Docker Daemon.

The Docker client (`docker`) is the primary way that many Docker users interact with Docker. When you use commands such as `docker run`, the client sends these commands to `dockerd`, which carries them out. The `docker` command uses the Docker API. The Docker client can communicate with more than one daemon.

> Docker Client is the command-line tool that you use to interact with Docker. It takes your commands and forwards them to the Docker Daemon, which performs the actual work.

### Docker Daemon
The **Docker Daemon** (`dockerd`) is the main background service that does all the actual Docker work.

While the Docker Client is the tool you use to type commands, the Docker Daemon is the component that receives those commands and executes them.

For example, when you run:

```
docker run nginx
```

the Docker Client sends a request to the Docker Daemon saying:

> "Please create and start an Nginx container."

The Docker Daemon then performs all the work behind the scenes:

- Checks whether the Nginx image exists locally.
- Downloads the image if it doesn't exist.
- Creates a container from the image.
- Configures networking.
- Sets up storage and resource limits.
- Starts the container process.

All of this happens automatically within a few seconds.

The Docker Daemon is also responsible for managing almost everything in Docker:

- Docker Images
- Docker Containers
- Docker Networks
- Docker Volumes
- Image Downloads and Uploads

In simple terms:

> **The Docker Daemon is the core Docker service that runs in the background and manages images, containers, networks, and volumes. It receives requests from the Docker Client and performs the actual work required to execute them.**

### Docker Registry

A **Docker Registry** is a storage location where Docker Images are stored and shared.

Think of a Docker Image as a packaged application. If you want to use that image on another machine, you need a place to store and download it from. That place is called a Docker Registry.

> A Docker Registry is a repository where Docker Images are stored, shared, and downloaded. It acts as a central place from which Docker can pull images and to which users can push their own images.


---

**Key Docker Objects**

When you use Docker, you are creating and using images, containers, networks, volumes, plugins, and other objects. This section is a brief overview of some of those objects.

### Images

Before we understand Docker Images, let's first think about how we normally run a Java application.

Suppose you build a Spring Boot application and want to run it on another machine. That machine must have Java installed, the correct operating system libraries, your application JAR file, configuration files, environment variables, and the correct startup commands. If even one of these requirements is missing or configured differently, the application may fail to start. This is one of the most common reasons developers hear the phrase, _"It works on my machine, but not on yours."_

Docker was designed to solve this problem by packaging everything an application needs into a single unit called a **Docker Image**. A Docker Image is essentially a blueprint that contains the application along with all of its dependencies, libraries, runtime, and configuration required to run it successfully.

Now let's look at what actually exists inside a Docker Image. A typical image contains a base operating system, application code, required libraries, dependencies, runtime software, and configuration files. In the case of a Spring Boot application, the image may contain an Alpine or Ubuntu Linux base image, a Java Runtime Environment, your Spring Boot JAR file, and a startup command that launches the application.

Conceptually, it looks like this:

```
Base Operating System
+
Java Runtime
+
Application JAR
+
Libraries & Dependencies
+
Configuration
```

Since everything is packaged together, the application behaves the same way regardless of where it runs.

Another extremely important concept is **Image Layers**. Docker does not create images as one huge file. Instead, every instruction in a Dockerfile typically creates a separate layer.

Consider this Dockerfile:

```
FROM ubuntu:24.04
RUN apt-get update
RUN apt-get install -y openjdk-21-jdk
COPY app.jar app.jar
CMD ["java", "-jar", "app.jar"]
```

Docker builds this image layer by layer:

```
Layer 1: Ubuntu OS
Layer 2: apt-get update
Layer 3: OpenJDK Installation
Layer 4: app.jar
Layer 5: Startup Command
```

All these layers stacked together form the final Docker Image.

Layers provide one of Docker's biggest performance advantages. Imagine you modify only your Spring Boot code and rebuild the image. Docker compares the layers and notices that the Ubuntu and OpenJDK layers haven't changed. Only the layer containing the updated JAR file needs to be recreated.

```
Ubuntu Layer      → Reused
OpenJDK Layer     → Reused
Application Layer → Rebuilt
```

Because Docker reuses unchanged layers, image builds become significantly faster.

Another important characteristic of Docker Images is that they are **immutable**, meaning they cannot be modified after they are created. Once an image is built, it becomes read-only. If you need to make changes, you don't edit the existing image. Instead, you rebuild a new version.

```
Image v1    
↓
Rebuild
↓
Image v2
```

This immutability is one of the reasons Docker provides consistency across environments. The exact same image can run on a developer laptop, a QA server, a Kubernetes cluster, an AWS EC2 instance, or an Azure VM. Since everyone uses the same image, environment-related issues are drastically reduced.

### Containers

Now that you understand Docker Images, learning **Containers** becomes very easy because a container is simply a **running instance of an image**.

A Docker Image is just a package stored on disk. Nothing is executing. The moment Docker creates a container from that image, processes start running and the application becomes alive.

A Docker Container is a running instance of a Docker Image. It’s lightweight and isolated from other containers, yet it shares the kernel of the host operating system. Each container has its own file system, memory, CPU allocation, and network settings, which makes it portable and reproducible.

Containers can be created, started, stopped, and destroyed, and they can even be persisted between reboots. Because containers are based on images, they ensure that applications will behave the same way no matter where they’re run.

A few key characteristics of Docker containers:

- **Isolation:** Containers are isolated from each other and the host, but they still share the same OS kernel.
- **Portability:** Containers can run anywhere, whether on your local machine, a virtual machine, or a cloud provider.

