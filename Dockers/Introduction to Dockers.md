
## Virtual Machines
The reason VMs became popular is that before virtualization, organizations often had one physical server per application. If a server had 64 GB RAM and an application used only 10 GB, the remaining resources were wasted. With virtualization, multiple VMs can share the same physical server. One VM might run a Java application, another a database, and another a monitoring system, all safely isolated from each other.

The biggest advantage of a VM is **strong isolation**. If one VM crashes, gets infected, or consumes too many resources, other VMs are usually unaffected because each VM has its own operating system and kernel. This makes VMs excellent for running different operating systems on the same hardware. For example, a single server could run Windows, Ubuntu Linux, and CentOS VMs simultaneously.

The downside is that every VM carries the overhead of an entire operating system. If you create ten VMs, you are effectively running ten operating systems. Each OS consumes memory, storage, CPU cycles, and startup time. A VM image can easily be several gigabytes in size and may take minutes to boot.

This limitation is what eventually led to containers such as Docker. Instead of virtualizing the entire machine, containers virtualize only the application layer and share the host operating system's kernel. While a VM contains:

```
Application
Guest OS
Virtual Hardware
```

A Docker container contains only:

```
Application
Libraries/Dependencies
```

and shares the host OS kernel.

As a Java developer, a common enterprise setup before Docker looked like this:
```
Physical Server
 ├── VM 1 (Linux + Spring Boot App)
 ├── VM 2 (Linux + MySQL)
 ├── VM 3 (Linux + Redis)
 └── VM 4 (Linux + Monitoring Tools)
```

Each VM had its own OS installation. Today, many companies instead run these services as containers because they are lighter, start faster, and use fewer resources.

The most important thing to remember is this:

**A Virtual Machine virtualizes an entire computer, including its own operating system. A container virtualizes only an application and shares the host operating system.** Understanding this single difference makes Docker's purpose much easier to grasp.

