After understanding Images and Containers, the next question is:

**How does Docker know what should go inside an image?**

When we build an image, Docker needs instructions. 

- It needs to know which base operating system to use.
- Which dependencies to install.
- Which application files to copy, and 
- Which command should run when the container starts. 

These instructions are written in a file called a **Dockerfile**.

A Dockerfile is simply a text file containing a sequence of commands. Docker reads these commands from top to bottom and executes them one by one to build an image.

### `From`

The first and most important command is **`FROM`**. Every image needs a starting point, and `FROM` defines that starting point. For example:

```
FROM openjdk:21-jdk
```

This tells Docker to begin with an existing image that already contains Java 21. Every other instruction will build on top of this base image. Since images are built using layers, the base image becomes the foundation layer for all subsequent layers.

### `WORKDIR`

Once we have a base image, we often need a working directory. This is where **`WORKDIR`** comes in.

```
WORKDIR /app
```

This tells Docker that all future commands should execute inside the `/app` directory. It is similar to running `cd /app` in Linux, except the setting persists for the rest of the Dockerfile.

### `COPY`

To place our application inside the image, we use **`COPY`**.

```
COPY target/myapp.jar app.jar
```

This copies the JAR file from the local machine into the image. During the build process, Docker takes the file and creates a new layer containing it. Most application code enters the image through `COPY`.

### `RUN`
Sometimes we need to install software or execute shell commands while building the image. For that, Docker provides **`RUN`**.

```
RUN apt-get updateRUN apt-get install -y curl
```

Unlike `CMD` or `ENTRYPOINT`, which run when a container starts, `RUN` executes during image creation. Whatever changes the command makes become part of the image itself. For example, installing Java, Maven, Python, or system packages is typically done using `RUN`.


### `CMD`
Once the image is built, Docker needs to know which process should start when a container is launched. One way to define this is through **`CMD`**.

```
CMD ["java", "-jar", "app.jar"]
```

This specifies the default command Docker should execute when a container starts. If someone runs the container without providing any additional command, Docker uses the value defined in `CMD`.

### `ENTRYPOINT`
Closely related to `CMD` is **`ENTRYPOINT`**.

```
ENTRYPOINT ["java", "-jar", "app.jar"]
```

Both commands define what should run when the container starts, but there is an important difference. `CMD` acts as a default that can easily be overridden, whereas `ENTRYPOINT` defines the main executable of the container. In most production applications, `ENTRYPOINT` is used to ensure the container always starts the intended application.


### `EXPOSE`
Another commonly seen command is **`EXPOSE`**.

```
EXPOSE 8080
```

This tells anyone reading the image that the application listens on port 8080. It does not actually publish the port to the outside world; it simply documents the intended port. Actual port mapping happens when running the container using `docker run -p`.


### `ENV`
Applications often need configuration values such as environment names, database URLs, or API keys. Docker supports this using **`ENV`**.

```
ENV SPRING_PROFILES_ACTIVE=prod
```

This creates an environment variable inside the container. When the application starts, it can read the variable exactly as it would on a normal operating system.


### `LABEL`
Finally, Docker provides **`LABEL`** for adding metadata to an image.

```
LABEL version="1.0"LABEL owner="backend-team"
```

Labels do not affect how the application runs. They simply provide useful information about the image, such as version numbers, maintainers, or build details.