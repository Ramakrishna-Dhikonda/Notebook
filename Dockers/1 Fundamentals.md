
Before diving into Docker, let’s first understand containers. Imagine that you’re working on a project, and your application works perfectly on your laptop. But when you try to run the same application on a different machine, it fails. This is often due to differences in environments: different operating systems, installed software versions, or configurations...

**Containers** solve this problem by packaging an application and all its dependencies like libraries, frameworks, and configuration files into a single, standardized unit. This ensures that the application runs the same no matter where it's deployed, whether on your laptop, a server, or in the cloud.
## Virtual Machines

A virtual machine (VM) is another way of creating an isolated environment. 

A Virtual Machine (VM) is essentially a computer running inside another computer. Instead of one operating system running directly on hardware, we create multiple virtual computers.

So the architecture becomes: 

![[Pasted image 20260601103332.png]]

Each Virtual Machine consists of:
- Its own operating system
- Its own kernel
- Its own memory allocation
- Its own virtual hardware 

From the VM's perspective, it believes it owns an entire computer. VMs are created by virtualising the host machine’s underlying hardware (processing, memory and disk). 

As you can see in the figure above, the thing that sits between the VMs and the host is the hypervisor layer. The hypervisor is a piece of software that virtualises the host’s hardware and acts as the broker: managing the virtualised hardware and feeding resources to the VMs.

This virtualisation process brings with it substantial computational overhead. Furthermore, since each VM is basically its own machine, they have their own OS installed, which typically require tens of gigabytes of storage, and which therefore takes time to install, which has to be done every time you want to spin up a new VM.
## Hypervisor
A **hypervisor** is the software responsible for creating and managing virtual machines (VMs). It acts as a layer between the physical hardware and the virtual machines, allowing multiple operating systems to run on the same physical server simultaneously.

Normally, a physical server can run only one operating system at a time because the operating system expects full control over the server's CPU, memory, storage, and network resources. A hypervisor solves this problem by abstracting the physical hardware and presenting virtual hardware to each VM. As a result, every VM believes it has its own dedicated CPU, RAM, disk, and network card, even though these resources are actually being shared with other VMs on the same server.

The hypervisor is responsible for allocating hardware resources to each VM, ensuring isolation between VMs, and managing their lifecycle, such as creating, starting, stopping, and deleting virtual machines. For example, on a server with 16 CPU cores and 64 GB RAM, a hypervisor can create multiple VMs and distribute those resources among them based on configuration.
## Problems With Virtual Machines
Virtual Machines solved many problems by allowing multiple operating systems to run on the same physical server, but they introduced several challenges of their own.

The biggest problem is that **every VM requires its own complete operating system**. If you have 10 applications running in 10 VMs, you are also running 10 separate operating systems. Each OS consumes CPU, memory, disk space, and requires maintenance such as updates, security patches, and monitoring. A large portion of the server's resources is spent running operating systems rather than the actual applications.

Because each VM includes a full operating system, they are also **large in size**. A VM image can easily be several gigabytes, making it slower to create, copy, store, and distribute. Moving VMs between environments can take significant time compared to modern container images.

Another issue is **slow startup time**. Starting a VM is similar to booting a physical computer. The operating system must initialize, load services, and complete the boot process before the application can start. This can take anywhere from tens of seconds to several minutes. In contrast, containers typically start in a few seconds or less.

These limitations led to the rise of containers and Docker. Instead of virtualizing the entire hardware stack and running a full operating system per application, containers share the host operating system's kernel, making them much lighter, faster, and more resource-efficient. This is one of the primary reasons Docker became so popular.
## Containers
A **container** is a lightweight, isolated environment that packages an application together with everything it needs to run, such as its code, runtime, libraries, dependencies, and configuration files.

To understand why containers exist, think about the problems with Virtual Machines. In a VM, every application runs inside its own operating system. This means if you have 10 applications, you might also have 10 operating systems consuming CPU, memory, and storage. Most of those resources are spent running operating systems rather than the applications themselves.

Containers take a different approach. Instead of virtualizing the hardware like a hypervisor does, containers **virtualize at the operating system level**. Multiple containers share the same host operating system kernel, but each container remains isolated from the others.

![[Pasted image 20260601105756.png]]
