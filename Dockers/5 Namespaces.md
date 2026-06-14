A Virtual Machine is heavy because it runs a complete operating system for every application. Containers are much lighter because they don't run their own operating systems. Instead, all containers share the host machine's Linux kernel.

But this raises an important question:

**If all containers share the same operating system, why don't they interfere with each other?**

Imagine two containers running on the same machine:

- Container A is running a Java application.
- Container B is running a Python application.

Without any isolation, processes from Container A could see and interact with processes from Container B. They could potentially access each other's files, network connections, and system resources. That would be a disaster.

So how does Linux make each container feel like it has its own machine even though they all share the same kernel?

The answer is **Namespaces**.

In Docker, **namespaces** are a Linux kernel feature used to isolate containers from each other by giving each container its own view of system resources. 

For example:
- A process inside a container thinks it can only see its own processes.
- It thinks it has its own network interfaces.
- It thinks it has its own filesystem.
- It thinks it has its own hostname.

In reality, all containers are sharing the same Linux kernel. The kernel is simply showing each container a different "view" of the system.

**Different namespaces isolate different resources:**

- **PID Namespace** isolates processes so a container sees only its own processes and has its own process tree. 
- **Network Namespace** provides separate network interfaces, IP addresses, routing tables, and ports, making each container feel like it has its own network stack. 
- **Mount Namespace** isolates filesystem mount points so containers can have their own filesystem views without affecting the host or other containers. 
- **UTS Namespace** isolates hostname and domain name information, allowing each container to have its own hostname. 
- **IPC Namespace** isolates inter-process communication resources such as shared memory and message queues so processes in different containers cannot communicate directly through these mechanisms. 
- **User Namespace** isolates user and group IDs, allowing a process to run as root inside a container while mapping to a non-root user on the host for better security. 
- **Cgroup Namespace** isolates the view of control groups, so a container sees only its own resource limits and usage instead of the host's entire cgroup hierarchy. Together, these namespaces create the illusion that each container is an independent machine, even though all containers share the same Linux kernel.

> [!NOTE]
> Containers do not get isolation by running separate operating systems. They get isolation from Linux kernel features called **Namespaces**, which make each container believe it has its own private machine.

