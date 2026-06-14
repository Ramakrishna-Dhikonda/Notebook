# Introduction to Docker Image

When people first learn Docker, they usually think an **Image** is a single file from which a **Container** is created. That's true at a high level, but internally Docker is much smarter.

## Layers

An image is actually made up of multiple **layers** stacked on top of each other. Imagine you're building a Spring Boot application image. 
- You start with a base Linux image like Ubuntu. 
- Then you install Java. 
- Then you copy your application JAR file. 
Each of these steps creates a new layer. Docker doesn't merge everything into one giant file; instead, it keeps each change as a separate layer.

So if you visualize it:

```text
Application Layer
Java Layer
Ubuntu Layer
```

Together these layers form the final image.

The reason Docker does this is efficiency. Suppose you modify only your application code and rebuild the image. Ubuntu hasn't changed. Java hasn't changed. Only the application layer has changed. Docker simply reuses the existing Ubuntu and Java layers and creates a new application layer. This is called **layer caching**, and it's one reason Docker builds can be very fast.


### Immutable Layers

Another important thing to understand is that image layers are **read-only**. Once Docker creates a layer, it never modifies it. If 100 containers are created from the same image, all 100 containers can safely share those same layers because nobody is allowed to change them.


### Copy-on-Write

But now a question arises.

If image layers are read-only, how does a running application write logs, create files, or update data?

When Docker starts a container, it adds one extra layer on top of the image layers. Unlike the image layers, this top layer is writable.

```text
Writable Container Layer
------------------------
Application Layer
Java Layer
Ubuntu Layer
```

Whenever the application writes data, Docker stores those changes in the writable container layer. The original image layers remain untouched.

This behavior is called **Copy-on-Write (CoW)**.

Suppose the image contains a file called `config.txt`. When the container first reads the file, it reads it from the image layer. If the container later modifies that file, Docker does not change the original file in the image. Instead, Docker copies the file into the writable container layer and applies the modification there. From that point on, the container sees the modified version while the original image remains unchanged.

This is incredibly efficient because Docker only copies files when they are actually modified. Containers can therefore share image layers while still having their own independent changes.

### Container Life cycle

Now let's connect this to the **container lifecycle**.

When you run `docker create`, Docker creates the container metadata and writable layer, but nothing is running yet. 

When you run `docker start` (or `docker run`), the container enters the Running state and its main process begins executing.

While the container is running, all changes go into the writable layer. If you stop the container, the process ends but the writable layer still exists, so you can start it again later and continue from where you left off.

However, when you remove the container using `docker rm`, Docker deletes the writable layer as well. That's why any data stored inside the container disappears. The image layers remain because they are shared and reusable, but the container-specific layer is gone.

This is also why Docker Volumes exist. Volumes store data outside the writable container layer so the data survives even when the container is removed.

The whole picture is:

```text
Dockerfile
    ↓
Image (multiple read-only layers)
    ↓
Container (image + writable layer)
    ↓
Running Application
```

The most important idea to remember is:

> [!Note]
> An image is a collection of immutable read-only layers. 
> 
> A container is simply that image plus one writable layer and a running process. 
> 
> Docker's Copy-on-Write mechanism allows containers to make changes without ever modifying the original image layers, which is what makes containers lightweight, fast, and efficient.