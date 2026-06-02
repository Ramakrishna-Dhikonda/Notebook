
# `SpringApplication.run( )`

When we run:

```
SpringApplication.run(MyApp.class, args);
```

Spring Boot takes control and starts the entire application. 

**Load Configuration Files**
It first loads all configurations from files like `application.properties`, environment variables, command-line arguments, and profile-specific configs. 

**Create ApplicationContext**
Then it creates the Application Context, which is the main container responsible for managing all Spring beans.

**Component Scan**
And then ComponentScan kicks in, Spring scans the project packages for classes annotated with `@Component`, `@Service`, `@Repository`, `@Controller`, etc., and registers them as beans. 

**AutoConfiguration**
After that, Spring Boot performs Auto-Configuration, where it checks the dependencies available in the project and automatically configures required things. For example, if Spring Web is present, it configures Tomcat and Spring MVC; if Spring Data JPA is present, it configures database-related components automatically.

Once configuration is done, Spring creates the beans, injects dependencies, runs bean lifecycle methods, and creates proxies for features like `@Transactional` and AOP. 

**Start the server**
Finally, the embedded Tomcat server starts, `DispatcherServlet` is registered, and the application begins listening on the configured port, usually `8080`. After startup completes, any `CommandLineRunner` or `ApplicationRunner` executes, and the application becomes fully ready to handle requests.


---

## Spring Boot Application Starting Flow

Everything begins at the `main()` method where you call `SpringApplication.run(MyApp.class, args)`. This single line hands control to Spring Boot's internal machinery. 

The first thing `SpringApplication` does is figure out what kind of application it's dealing with — servlet-based, reactive, or plain — and sets up `SpringApplicationRunListeners` which act as lifecycle observers throughout the startup process.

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
