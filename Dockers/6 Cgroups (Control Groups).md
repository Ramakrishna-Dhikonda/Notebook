Namespaces answer the question:

> "How do containers stay isolated from each other?"

But another problem still exists.

Imagine you have three containers running on the same machine. Namespaces ensure that each container sees only its own processes, files, and network. However, nothing stops one container from consuming all the CPU or memory on the host.

Without limits, one container could starve the others and potentially slow down or crash the entire host machine.

This is where **Cgroups (Control Groups)** come in.

A Cgroup is a Linux kernel feature that allows the operating system to **limit, and control how much hardware resources a group of processes can use**. While Namespaces answer the question _"What can this container see?"_, Cgroups answer the question _"How much can this container use?"_

With Cgroups, Docker can tell the Linux kernel things like:

- This container can use at most 512 MB of memory.
- This container can use only 1 CPU core.
- This container gets lower priority than other containers.
- This container can perform only a limited amount of disk I/O.

So, the two most important Linux features behind containers are:

- **Namespaces** → Isolation (what a container can see)
- **Cgroups** → Resource control (what a container can use)

Together they make containers possible. Namespaces make a container feel like it has its own machine, while Cgroups ensure that no container can monopolize the machine's resources. Without Namespaces, containers wouldn't be isolated. Without Cgroups, containers wouldn't be safe to run together on the same host.