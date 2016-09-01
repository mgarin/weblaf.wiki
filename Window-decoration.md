Available since: **[WebLaF v1.2.9 release](https://github.com/mgarin/weblaf/releases/tag/v1.2.9)**<br>
Required Java version: **Java 6 update 30 or any later**

***

### What is it?

Up to this point I've seen a lot of questions about window decorations (either native or custom ones) - how does it work? how it could be configured and customized? why I cannot do X, Y and Z with the native decoration? how does custom decoration affect the performance of the application?.. etc. 

So I want to summarize answers for all of those questions and more in this wiki article and also show some practical examples of custom window decoration using WebLaF styling system.

First of all you need to understand what window decoration is and how it works, especially when coupled with Swing window implementations, most commonly - `JFrame` and `JDialog`. When you create an instance of a `JFrame` and display it without any specific settings - you will see it being decorated according to the native OS frame decoration. For example if I would launch this piece of code:
```java
```