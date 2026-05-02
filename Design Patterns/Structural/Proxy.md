The Proxy design pattern is used when you want to **control access to an object** instead of interacting with it directly.

Instead of calling the real object, you call a **proxy object**, which internally decides **how and when to forward the request** to the actual object. So the proxy acts like a middle layer between the client and the real object.

**What problem does it solve?**

Sometimes:
- The object is heavy (like loading from DB or remote service)
- You want to add security (check permissions)
- You want logging, caching, or lazy loading

Instead of changing the original class, you add a proxy in front of it.

**Simple Example (Concept)**

You have an Interface:
```Java
interface Image {
    void display();
}
```

Real Object:
```Java
class RealImage implements Image {
    private String fileName;

    public RealImage(String fileName) {
        this.fileName = fileName;
        loadFromDisk();
    }

    private void loadFromDisk() {
        System.out.println("Loading image from disk: " + fileName);
    }

    public void display() {
        System.out.println("Displaying image: " + fileName);
    }
}
```

Proxy:
```Java
class ImageProxy implements Image {
    private RealImage realImage;
    private String fileName;

    public ImageProxy(String fileName) {
        this.fileName = fileName;
    }

    public void display() {
        if (realImage == null) {
            realImage = new RealImage(fileName); // lazy loading
        }
        realImage.display();
    }
}
```