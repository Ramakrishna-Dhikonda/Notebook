
# `SpringApplication.run( )`

When you invoke the `run` method of `SpringApplication`, it creates a `WebApplicationContext` for your web application. If you look at the implementation of the `run` method, you will see that its return type is `ConfigurableApplicationContext`. ==This interface is implemented directly or indirectly by all the Application Contexts==

The type of `WebApplicationContext` that is created depends on the type of your web application. For example, if your application is a Servlet-based web application, Spring Boot creates a `AnnotationConfigServletWebServerApplicationContext`. On the other hand, if your application is a Reactive web application, Spring Boot creates a `AnnotationConfigReactiveWebServerApplicationContext`. This way, Spring Boot determines the type of your web application and creates the appropriate `WebApplicationContext` accordingly.

I understand that you’re curious about how Spring Boot determines the type of web application. It’s a great question, and I’d be happy to explain it to you.

Let me explain this to you, Spring Boot internally classifies web applications into two categories: Reactive and Servlet applications using the `WebApplicationType` enumeration. In the constructor of the SpringApplication class you will find this line :

``` ln:false
this.webApplicationType = WebApplicationType.deduceFromClasspath();
```

spring-boot uses the `deduceFromClasspath()` method to determine the type of web application based on the presence of certain dependencies on the classpath. If it finds the `spring-boot-starter-web` dependency, it will assume that the application is a Servlet-based web application and set the `webApplicationType` attribute to `SERVLET`. Similarly, if it finds the `spring-boot-starter-reactive` dependency, it will assume that the application is a reactive web application and set the `webApplicationType` to `REACTIVE`. If none of these dependencies are found, they `webApplicationType` will be set to `NONE`.

**what’s happened after the context get created ?**
The `this.refreshContext(context)` method in the `run()` method of `SpringApplication` triggers a refresh of the application context. This means that the application context will be initialized and configured with all the necessary beans and components required to run the application.

During the refresh process, Spring will scan the application’s classpath for all components that have been annotated with `@Component` or other annotations, and will create and configure instances of those components as necessary. It will also load and configure any other beans that are defined in the application context, such as those defined in XML configuration files or through Java configuration classes.

Once the application context has been fully refreshed and initialized, the application can start handling requests or performing other tasks.


---

## Spring Boot Application Starting Flow

## Spring Boot Application Starting Flow

Everything begins at the `main()` method where you call `SpringApplication.run(MyApp.class, args)`. This single line hands control to Spring Boot's internal machinery. The first thing `SpringApplication` does is figure out what kind of application it's dealing with — servlet-based, reactive, or plain — and sets up `SpringApplicationRunListeners` which act as lifecycle observers throughout the startup process.

Once that's done, Spring Boot prepares the **Environment**. This means loading all configuration sources in a defined priority order — `application.properties` / `application.yml`, environment variables, command-line arguments, and profile-specific files like `application-dev.properties` if an active profile is set. By the time this step is done, your entire externalized configuration is available.

Next, Spring Boot creates the appropriate **ApplicationContext** — for a web app it's `AnnotationConfigServletWebServerApplicationContext`. This is the central container that will hold all your beans. Once the context is created, the real work begins.

**Component scanning** kicks in because of `@ComponentScan` (part of `@SpringBootApplication`). Spring scans your base package and all sub-packages for classes annotated with `@Component`, `@Service`, `@Repository`, `@Controller`, etc., and registers them as bean definitions. Note that at this stage beans are only _defined_, not yet created.

Right alongside this, **Auto-Configuration** runs — this is Spring Boot's core value proposition. `@EnableAutoConfiguration` reads `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` and loads a large set of auto-configuration classes. Each of these is guarded by conditional annotations like `@ConditionalOnClass`, `@ConditionalOnMissingBean`, etc., so they only activate when the right dependency is on the classpath and you haven't already configured it yourself. For example, if `spring-boot-starter-data-jpa` is present, `DataSourceAutoConfiguration` sets up a DataSource automatically. Your own explicit beans always take priority over auto-configured ones.

Once all bean definitions are registered, Spring starts the **Bean Lifecycle**. Each bean gets instantiated (constructor is called), then dependencies are injected via `@Autowired` or constructor injection. After injection, `@PostConstruct` runs, then `BeanPostProcessor.postProcessBeforeInitialization()`, then `afterPropertiesSet()` if the bean implements `InitializingBean`, and finally `BeanPostProcessor.postProcessAfterInitialization()`. This last step is particularly important — it's where AOP proxies are created. So when you use `@Transactional` or `@Aspect`, Spring wraps your bean in a proxy at this stage, which is why self-invocation doesn't trigger those aspects.

After the context is fully refreshed, Spring Boot starts the **embedded Tomcat** (or Jetty/Undertow), registers the `DispatcherServlet`, and begins listening on the configured port (default `8080`). This is the biggest difference from traditional Spring MVC — no WAR deployment needed, the server is embedded inside your JAR.

Once the server is up, any beans implementing `CommandLineRunner` or `ApplicationRunner` are executed. These are used for startup logic like loading initial data or warming up caches. Finally, the `ApplicationReadyEvent` is fired, and you see the familiar _"Started Application in X seconds"_ log line — your application is fully live.

---

**Quick recall flow for interview:**

```
main() → SpringApplication.run()
  → Detect app type + setup listeners
  → Prepare Environment (properties, profiles)
  → Create ApplicationContext
  → Component Scan + Auto-Configuration (register bean definitions)
  → Bean Lifecycle (instantiate → inject → PostConstruct → BeanPostProcessors → AOP proxies)
  → Start Embedded Server
  → CommandLineRunner / ApplicationRunner
  → ApplicationReadyEvent → App is LIVE
```
