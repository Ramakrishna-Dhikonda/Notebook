
**Source:** https://docs.docker.com/get-started/docker-concepts/building-images/understanding-image-layers/


Before diving into Docker, let’s first understand containers. 

Imagine that you’re working on a project, and your application works perfectly on your laptop. But when you try to run the same application on a different machine, it fails. The application that worked perfectly on your machine now fails elsewhere. This is often due to differences in environments: different operating systems, installed software versions, or configurations...

Containers solve this problem by packaging an application and all its dependencies like libraries, frameworks, and configuration files into a single, standardized unit. This ensures that the application runs the same no matter where it's deployed, whether on your laptop, a server, or in the cloud.

Key features of containers:

- Lightweight: Containers share the host system's kernel, unlike virtual machines (VMs) that require separate OS instances, making them faster and more efficient.
- Portable: Once built, a container can run consistently across various environments.
- Isolated: Containers run in isolated processes, meaning that they don’t interfere with other applications running on the same system.
## What is Docker?

Now that we understand containers, let’s talk about Docker, the platform that has made containers mainstream.

Docker is a platform that uses containerization to streamline software development. It packages applications into containers, which are lightweight and include only essential elements. This ensures applications run consistently across different environments, improving efficiency and portability in…

> [!NOTE]
> In simple words - Docker is an open platform for creating, deploying, and running applications inside standardized, isolated environments called containers. It essentially packages an application and everything it needs—like its code, runtime, system tools, and libraries—so it can run consistently and reliably across different computing environments, such as a developer's laptop, a test server, or a production environment.

## Why Docker
Docker's popularity stems from its ability to solve a variety of challenges developers face today:
- **Consistency Across Environments:** Developers can "build once, run anywhere," ensuring the same application works the same way in different environments, from local development to production.
- **Speed:** Docker containers are fast to start and stop, making them ideal for testing and deployment pipelines.
- **Efficient Use of Resources:** Since containers share the host system's resources more effectively than virtual machines, they reduce overhead and allow for greater density in deployments.
- **Version Control for Your Applications:** Docker allows you to version control not only your code but also the environment in which your code runs. This is particularly useful for rolling back to previous versions or debugging issues in production.

**_Docker images are used to build containers, and containers are used to run applications._**

> [!NOTE]
> What is a Container ?
> A container is a running instance of a Docker image that allows applications to run on a single host, with their own isolated environment. It includes everything needed to run an application, including the application code, runtime, system tools, libraries, and dependencies. Containers provide consistent execution across different environments, ensuring that an application run the same way on a developers machine, a testing server and a production environment.


> [!NOTE]
> What is Docker Container Image ?
> A Docker image is a lightweight, read-only blueprint that serves as the basis for creating Docker container. It is a lightweight, standalone, executable package of software that includes everything needed to run an application: code, runtime, system tools, system libraries and settings.
> Container images become containers at runtime and in the case of Docker containers – images become containers when they run on Docker Engine.

# Docker Architecture
When you first start using Docker, you may treat it as a box that "just works." While that’s fine for getting started, a deeper understanding of Docker’s architecture will help you troubleshoot issues, optimize performance, and make informed decisions about your containerization strategy.

Docker's architecture is designed to ensure efficiency, flexibility, and scalability. It’s composed of several components that work together to create, manage, and run containers. Let’s take a closer look at each of these components.

## Docker Architecture: Key Components
Docker’s architecture is built around a client-server model that includes the following components
- Docker Client
- Docker Daemon (dockerd)
- Docker Engine
- Docker Images
- Docker Containers
- Docker Registries

![100%](Images/docker-architecture.webp)

### Docker Client
The Docker Client is the primary way users interact with Docker. It’s a command-line tool that sends instructions to the Docker Daemon (which we’ll cover next) using REST APIs. Commands like docker build, docker pull, and docker run are executed from the Docker Client.

When you type a command like docker run nginx, the Docker Client translates that into a request that the Docker Daemon can understand and act upon. Essentially, the Docker Client acts as a front-end for interacting with Docker’s more complex backend components.

### Docker Daemon (dockerd)
The Docker Daemon, also known as dockerd, is the brain of the entire Docker operation. It’s a background process that listens for requests from the Docker Client and manages Docker objects like containers, images, networks, and volumes.

Here’s what the Docker Daemon is responsible for

Building and running containers: When the client sends a command to run a container, the daemon pulls the image, creates the container, and starts it.

Managing Docker resources: The daemon handles tasks like network configurations and volume management.

The Docker Daemon runs on the host machine and communicates with the Docker Client using a REST API, Unix sockets, or a network interface. It’s also responsible for interacting with container runtimes, which handle the actual execution of containers.

### Docker Engine
The Docker Engine is the core part of Docker. It’s what makes the entire platform work, combining the client, daemon, and container runtime. Docker Engine can run on various operating systems, including Linux, Windows, and macOS.

There are two versions of the Docker Engine

Docker CE (Community Edition): This is the free, open-source version of Docker that’s widely used for personal and smaller-scale projects.

Docker EE (Enterprise Edition): The paid, enterprise-level version of Docker comes with additional features like enhanced security, support, and certification.

The Docker Engine simplifies the complexities of container orchestration by integrating the various components required to build, run, and manage containers.

### Docker Image
A Docker Image is a read-only template that contains everything your application needs to run—code, libraries, dependencies, and configurations. Images are the building blocks of containers. When you run a container, you are essentially creating a writable layer on top of a Docker image.

Docker Images are typically built from Dockerfiles, which are text files that contain instructions on how to build the image. For example, a basic Dockerfile might start with a base image like nginx or ubuntu and include commands to copy files, install dependencies, or set environment variables.

Here’s a simple example of a Dockerfile
```bash
dockerfileCopy codeFROM nginx:latest
COPY ./html /usr/share/nginx/html
EXPOSE 80
```

In this example, we’re using the official Nginx image as the base and copying our local HTML files into the container’s web directory.

Once the image is built, it can be stored in a Docker Registry and shared with others.

### Docker Containers
A Docker Container is a running instance of a Docker Image. It’s lightweight and isolated from other containers, yet it shares the kernel of the host operating system. Each container has its own file system, memory, CPU allocation, and network settings, which makes it portable and reproducible.

Containers can be created, started, stopped, and destroyed, and they can even be persisted between reboots. Because containers are based on images, they ensure that applications will behave the same way no matter where they’re run.

A few key characteristics of Docker containers:

Isolation: Containers are isolated from each other and the host, but they still share the same OS kernel.

Portability: Containers can run anywhere, whether on your local machine, a virtual machine, or a cloud provider.

### Docker Registries
A Docker Registry is a centralized place where Docker Images are stored and distributed. The most popular registry is Docker Hub, which hosts millions of publicly available images. Organizations can also set up private registries to store and distribute their own images securely.

Docker Registries provide several key features:

Image Versioning: Images are versioned using tags, making it easy to manage different versions of an application.

Access Control: Registries can be public or private, with role-based access control to manage who can pull or push images.

Distribution: Images can be pulled from a registry and deployed anywhere, making it easy to share and reuse containerized applications.

---

## Virtual Machine

A virtual machine (VM) is another way of creating an isolated environment. A VM is effectively an individual computer that lives inside a host machine; multiple VMs can live inside a single host machine. VMs are created by virtualising the host machine’s underlying hardware (processing, memory and disk). The hardware is virtualised and split up, with a piece representing a portion of the underlying physical hardware, which a VM can be run on.
![100%](Images/Virtual_Machine.png)

As you can see in the figure above, the thing that sits between the VMs and the host is the hypervisor layer. The hypervisor is a piece of software that virtualises the host’s hardware and acts as the broker: managing the virtualised hardware and feeding resources to the VMs.

This virtualisation process brings with it substantial computational overhead. Furthermore, since each VM is basically its own machine, they have their own OS installed, which typically require tens of gigabytes of storage, and which therefore takes time to install, which has to be done every time you want to spin up a new VM.


## Containers

Containers take a different approach to producing isolation: like VMs, containers live on top of a host machine and use its resources, however, instead of virtualising the underlying hardware, they virtualise the host OS. Meaning containers don’t need to have their own OS, making them much more lightweight than VMs, and consequently quicker to spin up.

![100%](Images/Docker_Docker.png)

The parallel to the hypervisor layer with containers is the Docker daemon (assuming you’re using Docker), it acts as the broker between the host OS and containers. It comes with less computational overhead than hypervisor software (as depicted by the thinner box in the figure above), again making containers more lightweight compared to VMs.

VMs suffer from duplication: many of the capabilities and features of the guest OS(s) are found in the host OS, so why not just use the host OS? This is what containers aim to do, whilst still providing isolation and decoupling from software in the host machine. With containers, only the things that the app absolutely needs are copied into the container, as opposed to VMs were the whole OS is installed – even the things from the OS that aren’t used by the app.

What containerisation is actually doing under the covers is some clever misdirection whereby a container only gets to see a virtual view of the host OS; a view that only contains the things that have been prescribed for the container – certain things in the file system, for example.

# Containers Vs Virtual Machines

Containers and virtual machines (VMs) both provide virtualization, but in different ways. VMs include entire operating systems, making them heavier and slower to start. Containers, on the other hand, share the host system’s OS kernel and isolate only the application and its dependencies. This makes containers much lighter, more efficient in resource usage, and faster to launch than VMs. Containers offer a more streamlined, application-focused approach to virtualization compared to the broader system emulation of VMs.

Without getting too deep, a VM is an entire operating system with its own kernel, hardware drivers, programs, and applications. Spinning up a VM only to isolate a single application is a lot of overhead.

A container is simply an isolated process with all of the files it needs to run. If you run multiple containers, they all share the same kernel, allowing you to run more applications on less infrastructure.


> [!NOTE]
> **Using VMs and containers together**
> 
> Quite often, you will see containers and VMs used together. As an example, in a cloud environment, the provisioned machines are typically VMs. However, instead of provisioning one machine to run one application, a VM with a container runtime can run multiple containerized applications, increasing resource utilization and reducing costs.
