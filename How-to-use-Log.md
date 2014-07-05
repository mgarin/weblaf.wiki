Available since: **[WebLaF v1.28 release](https://github.com/mgarin/weblaf/releases/tag/v1.28)**<br>
Required Java version: **Java 6 update 30 or any later**<br>
Module: **[core](https://github.com/mgarin/weblaf/tree/master/modules/core)**

***

### What is it for?

`Log` is just a small addition offered by WebLaF for the popular SLF4J logging API. So you can actually use the SLF4J logging API instead of `Log` in case you like it more.

***

### What should I know about it?

WebLaF and some other projects I am working with always suffered from garbage logger declarations here and there or simply missing logging statement where those are really needed. 

So what i was going to achieve with `Log` is to create a simple but yet powerful logging tool that will take message, errors or both as an input and will properly log it there, where SLF4J is setup to output the log. 

In the best case - without even asking the class/object used to retrieve actual logger. That was actually achieved after the v1.28 release and will be included in the next v1.29 update and can be found in sources. It was done using the tricky `ReflectUtils.getCallerClass ()` method that tracks classes which have called current method.

***

### How to use it?

##### Logging

Whenever you want to log something simply use one of possible logging methods:
```java
Log.info ( "Sample log message" );
Log.warn ( "Sample log message" );
Log.warn ( "Sample log message", new Throwable () );
Log.error ( "Sample log message" );
Log.error ( "Sample log message", new Throwable () );
Log.error ( new Throwable () );
```
Yep, that simple. `Log` will take care of the rest.

And yes, just in case you want to use `Log` separately from WebLaF and all its possible initialization methods you will have to call this method once:
```java
Log.initialize ();
```
To setup output properly.

##### Disable logging

There is also a new option available since v1.29 - per-class log disabling:
```java
Log.setLoggingEnabled ( SettingsManager.class, false );
```
It might be useful to cut off some "noisy" WebLaF or your own logging on per-class basis.

##### SLF4J

As mentioned before WebLaF uses SLF4J API to perform actual logging, so you may also find some useful information on [SLF4J site](http://www.slf4j.org/).