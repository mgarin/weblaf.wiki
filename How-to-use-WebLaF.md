***

### Including WebLaF library

First of all you need to download one of two binary versions of WebLaF library:<br>
https://github.com/mgarin/weblaf/releases<br>
You need either `weblaf-x.xx.jar` or `weblaf-simple-x.xx.jar` where x.xx is the latest available version.<br>
The differnce between those jars is that `-simple` jar doesn't include libraries WebLaF uses.<br>
You will have to manually attach used libraries jars to your project in case you use `-simple` jar.

After you have downloaded the library jar you will have to include it into your application's classpath.<br>
[Including JAR in application's classpath](http://stackoverflow.com/questions/8084926/including-jar-files-in-class-path)

If you are using some of modern IDEs you might wanna read one of these:<br>
[Adding JAR to IntelliJ IDEA project classpath](http://stackoverflow.com/questions/16742085/adding-jar-files-to-intellijidea-classpath)<br>
[Adding JAR to NetBeans project classpath](http://stackoverflow.com/questions/4879903/how-to-add-a-jar-in-netbeans)<br>
[Adding JAR to Eclipse project classpath](http://www.wikihow.com/Add-JARs-to-Project-Build-Paths-in-Eclipse-(Java))<br>
Those are just first relevant articles/answers i have found. You might want to look into your IDE's manual to read about all the specifics.

### Using WebLaF in code

Now when you have included WebLaF into your project there are a few fast and convenient ways to use WebLaF as your application L&F. I suggest you to use this one:
```java
WebLookAndFeel.install ();
```

But you can also use a few "old" ways to do the same stuff:
```java
UIManager.setLookAndFeel ( WebLookAndFeel.class.getCanonicalName () );
```
```java
UIManager.setLookAndFeel ( new WebLookAndFeel () );
```
```java
UIManager.setLookAndFeel ( "com.alee.laf.WebLookAndFeel" );
```
Using any of those ways to install WebLaF will give the same result.<br>
All Swing components in your application will be styled using WebLaF UIs.