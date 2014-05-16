# Built-in Services

Trapperkeeper includes a handful of built-in services that are intended to remove some of the tedium of tasks that are common to most applications.  There is a configuration service (which is responsible for loading the application configuration and exposing it as data to other services), a shutdown service (which provides some means for shutting down the container and allows other services to register shutdown hooks), and an optional nREPL service (which can be used to run an embedded REPL in your application, so that you can connect to it from a remote process while it is running).

There are some other basic services available that don't ship with the Trapperkeeper core, in order to keep the dependency tree to a minimum.  Of particular interest is the [webserver service](https://github.com/puppetlabs/trapperkeeper-webserver-jetty9), which you can use to run clojure Ring applications or java servlets.

Read on for more details about the built-in services.

## Configuration Service

The configuration service is built-in to Trapperkeeper and is always loaded.  It performs the following tasks at application startup:

* Reads all application configuration into memory
* Initializes logging
* Provides functions that can be injected into other services to give them access to the configuration data

In its current form, the configuration service has some fairly rigid behavior.  (We hope to make it more dynamic in the future; for more info, see the [Hopes and Dreams](home.md#hopes-and-dreams) section.)  Here's how it works:

### Loading configuration data

All configuration data is read from config files on disk.  When launching a Trapperkeeper application, you specify a `--config` command-line argument, whose value is a file path.  You may specify the path to a single config file, or you may specify a directory of config files.

We support several types of files for expressing the configuration data:

   * `.ini` files
   * `.edn` files (Clojure's [Extensible Data Notation](https://github.com/edn-format/edn) format)
   * `.conf` files (this is the [Human-Optimized Config Object Notation](https://github.com/typesafehub/config/blob/master/HOCON.md) format; a flexible superset of JSON defined by the [typesafe config library](https://github.com/typesafehub/config))
   * `.json` files
   * `.properties` files

The configuration service will then parse the config file(s) into memory as a nested map; e.g., the section headers from an `.ini` file would become the top-level keys of the map, and the values will be maps containing the individual setting names and values from that section of the ini file.  (If using `.edn`, `.conf`, or `.json`, you can control the nesting of the map more explicitly.)

Here's the protocol for the configuration service:

```clj
(defprotocol ConfigService
  (get-config [this] "Returns a map containing all of the configuration values")
  (get-in-config [this ks] [this ks default]
                 "Returns the individual configuration value from the nested
                 configuration structure, where ks is a sequence of keys.
                 Returns nil if the key is not present, or the default value if
                 supplied."))
```

Your service may then specify a dependency on the configuration service in order to access service configuration data.

Here's an example.  Assume you have a directory called `conf.d`, and in it, you have a single config file called `foo.ini` with the following contents

```ini
[foosection1]
foosetting1 = foo
foosetting2 = bar
```

Then, you can define a service like this:

```clj
(defservice foo-service
   [[:ConfigService get-in-config]]
   ;; service initialization code
   (init [this context]
     (println
      (format "foosetting2 has a value of '%s'"
         (get-in-config [:foosection1 :foosetting2])))
     context))
```

Then, if you add `foo-service` to your `bootstrap.cfg` file and launch your app with `--config ./conf.d`, during initialization of the `foo-service` you should see:

    foosetting2 has a value of 'bar'

For more information about `bootstrap.cfg`, see the [Bootstrapping](Bootstrapping.md) page.

### Logging configuration

Trapperkeeper provides some automatic configuration for logging during application startup.  This way, services don't have to deal with that independently, and all services running in the same Trapperkeeper container will be able to share a common logging configuration.  The built-in logging configuration is compatible with `clojure.tools/logging`, so services can just call the `clojure.tools/logging` functions and logging will work out of the box.

The logging implementation is based on [`logback`](http://logback.qos.ch/).  This means that Trapperkeeper will look for a `logback.xml` file on the classpath, but you can override the location of this file via configuration.  This is done using the configuration setting `logging-config` in a `global` section of your ini files.

`logback` is based on [`slf4j`](http://www.slf4j.org/), so it should be compatible with the built-in logging of just about any existing Java libraries that your project may depend on.  For more information on configuring logback, have a look at [their documentation](http://logback.qos.ch/manual/configuration.html).

For example:

```INI
[global]
logging-config = /path/to/logback.xml
```

## Shutdown Service

The shutdown service is built-in to Trapperkeeper and, like the configuration service, is always loaded.  It has two main responsibilities: 

* Listen for a shutdown signal to the process, and initiate shutdown of the application if one is received (via CTRL-C or TERM signal)
* Provide functions that can be used by other services to initiate a shutdown (either because of a normal application termination condition, or in the event of a fatal error)

### Shutdown Hooks

A service may implement the `stop` function from the `Lifecycle` protocol.  If so, this function will be called during application shutdown.  The shutdown hook for any given service is guaranteed to be called *before* the shutdown hook for any of the services that it depends on.

For example:

```clj
(defn bar-shutdown
   []
   (log/info "bar-service shutting down!"))

(defservice bar-service
   [[:FooService foo]]
   ;; service initialization code
   (init [this context]
     (log/info "bar-service initializing.")
     context)

   ;; shutdown code
   (stop [this context]
      (bar-shutdown)
      context))
```

Given this service definition, the `bar-shutdown` function would be called during shutdown of the Trapperkeeper container (during both a normal shutdown or an error shutdown).  Because `bar-service` has a dependency on `foo-service`, Trapperkeeper would also guarantee that the `bar-shutdown` is called *prior to* the `stop` function for the `foo-service` (assuming `foo-service` provides one).

### Provided Shutdown Functions

The shutdown service provides two functions that can be injected into other services: `request-shutdown` and `shutdown-on-error`.  Here's the protocol:

```clj
(defprotocol ShutdownService
  (request-shutdown [this] "Asynchronously trigger normal shutdown")
  (shutdown-on-error [this service-id f] [this service-id f on-error]
    "Higher-order function to execute application logic and trigger shutdown in
    the event of an exception"))
```

To use them, you may simply specify a dependency on them:

```clj
(defservice baz-service
   [[:ShutdownService request-shutdown shutdown-on-error]]
   ;; ...
   )
```

#### `request-shutdown`

`request-shutdown` is a no-arg function that will simply cause Trapperkeeper to initiate a normal shutdown of the application container (which will, in turn, cause all registered shutdown hooks to be called).  It is asynchronous.

#### `shutdown-on-error`

`shutdown-on-error` is a higher-order function that can be used as a wrapper around some logic in your services; its functionality is simple:

```clj
(try
  ; execute the given function
  (catch Throwable t
    ; initiate Trapperkeeper's shutdown logic
```

This has two main use-cases:

  * "worker" / background threads that your service may launch
  * a section of code that needs to execute in a service function, in which any error is so problematic that the entire application should shut down

`shutdown-on-error` accepts either two or three arguments: `[service-id f]` or `[service-id f on-error-fn]`.

`service-id` is the id of your service; you can retrieve this via `(service-id this)` inside of any of your service function definitions.

`f` is a function containing whatever application logic you desire; this is the function that will be wrapped in `try/catch`.  `on-error-fn` is an optional callback function that you can provide, which will be executed during error shutdown *if* an unhandled exception occurs during the execution of `f`.  `on-error-fn` should take a single argument: `context`, which is the service context map (the same map that is used in the lifecycle functions).

Here's an example:

```clj
(defn my-work-fn
   []
   ;; do some work
   (Thread/sleep 10000)
   ;; uh-oh!  An unhandled exception!
   (throw (IllegalStateException. "egads!")))

(defn my-error-cleanup-fn
   [context]
   (log/info "Something terrible happened!  Foo: " (context :foo))
   (log/info "Performing shutdown logic that should only happen on a fatal error."))

(defn my-normal-shutdown-fn
   []
   (log/info "Performing normal shutdown logic."))

(defservice yet-another-service
   [[:ShutdownService shutdown-on-error]]
   (init [this context]
      (assoc context
         :worker-thread
         (future (shutdown-on-error (service-id this) my-work-fn my-error-cleanup-fn))))

   (stop [this context]
      (my-normal-shutdown-fn)
      context))
```

In this scenario, the application would run for 10 seconds, and then the fatal exception would be thrown.  Trapperkeeper would then call `my-error-cleanup-fn`, and then attempt to call all of the normal shutdown hooks in the correct order (including `my-normal-shutdown-fn`).

## nREPL Service

To assist in debugging applications, _Trapperkeeper_ comes with a service that allows starting an embedded network REPL (`nREPL`) inside of the running _Trapperkeeper_ process. See the [Configuring the nREPL service](Configuring-the-nREPL-Service.md) page for more information.
