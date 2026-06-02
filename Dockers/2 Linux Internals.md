## Namespaces
**Linux Namespaces** are a Linux kernel feature that provides **isolation** between containers.

The easiest way to think about namespaces is that they **create the illusion that a container has its own separate machine**, even though multiple containers are actually sharing the same operating system.

Imagine you're staying in a large apartment building. There may be hundreds of people in the building, but from inside your apartment, you only see your own rooms, furniture, and belongings. You don't see what is inside everyone else's apartment. Namespaces work similarly—they give each container its own isolated view of the system.

For example, on a Linux server there may be thousands of processes running:

```
Server Processes:PID 1   systemdPID 2   kernel threadPID 100 nginxPID 200 mysqlPID 300 java-app...
```

Without namespaces, every application could see all these processes.

With a **PID namespace**, a container sees only its own processes:

```
Container View:PID 1   java-appPID 2   worker-threadPID 3   scheduler
```

The container thinks it is the only thing running on the machine, even though many other containers and processes exist outside of its view.

Namespaces can isolate several parts of the system:

- **PID Namespace** → Isolates processes. A container sees only its own processes.
- **Network Namespace** → Gives a container its own network interfaces, IP addresses, routing tables, and ports.
- **Mount Namespace** → Gives a container its own filesystem view.
- **UTS Namespace** → Gives a container its own hostname.
- **User Namespace** → Provides separate user and group IDs.
- **IPC Namespace** → Isolates inter-process communication resources.

For example, two containers can both run an application on port 8080 internally because each container has its own network namespace. They don't know about each other's network stack.

The important thing to understand is that namespaces **do not create virtual machines**. All containers still share the same Linux kernel. Namespaces simply hide resources from one container so it appears to have its own private environment.

In simple terms:

> **Linux Namespaces are a kernel feature that isolates system resources and gives each container its own view of processes, networking, filesystems, users, and other resources. They make a container feel like it is running on its own machine even though it is sharing the same operating system with other containers.**

## Linux Cgroups (Control Groups)

**Linux Cgroups (Control Groups)** are a Linux kernel feature that controls and limits how much system resources a process or a group of processes can use.

If **Namespaces provide isolation**, then **Cgroups provide resource control**.

Imagine three containers running on the same server:

```
Container A → Java ApplicationContainer B → MySQLContainer C → Redis
```

Without Cgroups, if the Java application suddenly starts consuming all available CPU or memory, it could slow down or even crash the other applications on the server. There would be nothing preventing one container from taking all the resources.

Cgroups solve this problem by allowing the operating system to allocate and enforce resource limits for each container.

For example, a server has:

```
8 CPU Cores16 GB RAM
```

Using Cgroups, Docker can enforce limits such as:

```
Container A:4 CPU Cores8 GB RAMContainer B:2 CPU Cores4 GB RAMContainer C:2 CPU Cores4 GB RAM
```

Now, even if Container A tries to consume more than 8 GB RAM or use all CPU cores, the Linux kernel will prevent it from exceeding its assigned limits.

Cgroups can manage several resources:

- **CPU** → Limit how much processor time a container can use.
- **Memory** → Restrict RAM usage.
- **Disk I/O** → Control disk read/write operations.
- **Network bandwidth** → Manage network resource consumption.
- **Process count** → Restrict the number of processes that can be created.

For example, when you run a Docker container like:

```
docker run -m 512m --cpus=1 my-app
```

Docker internally configures Linux Cgroups so that:

- The container cannot use more than **512 MB RAM**
- The container cannot use more than **1 CPU core worth of processing power**

The container itself is usually unaware of these restrictions. The Linux kernel continuously monitors and enforces them behind the scenes.


## Why Dockers created

Docker was not created because containers didn't exist. In fact, **containers already existed before Docker**.

Technologies such as:
- LXC (Linux Containers)
- OpenVZ
- Solaris Zones

already provided operating-system-level virtualization and isolation.

The problem was that these technologies were **difficult to use and manage**. Creating and managing containers required deep Linux knowledge. Developers needed to understand Linux namespaces, cgroups, networking, filesystems, and various low-level operating system concepts. Setting up containers was often a manual and complex process, making them primarily useful to Linux experts and system administrators rather than everyday developers.

Docker changed this by providing a **simple and developer-friendly platform on top of existing container technologies**. Instead of manually configuring namespaces, cgroups, networking, and storage, developers could simply define their application in a Dockerfile and use straightforward commands such as:

```bash
docker build
docker run
docker stop
```

Docker also introduced several innovations that made containers practical for mainstream adoption:

- A simple command-line interface.
- Portable Docker Images that could be shared easily.
- Versioned image layers for efficient storage and distribution.
- Docker Hub for publishing and downloading images.
- Consistent workflows across development, testing, and production environments.

As a result, developers no longer needed to be Linux experts to use containers. Docker made container technology accessible, portable, and easy to adopt.

In simple terms:

> **Containers already existed before Docker, but they were difficult to use and required deep Linux expertise. Docker made containers easy to build, share, deploy, and manage, which is why container adoption exploded across the industry.**