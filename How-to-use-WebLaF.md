***

Fast and convenient way to use WebLaF as your application L&F:
```java
WebLookAndFeel.install ();
```

And a few "old" ways to do the same stuff:
```java
UIManager.setLookAndFeel ( WebLookAndFeel.class.getCanonicalName () );
```
```java
UIManager.setLookAndFeel ( new WebLookAndFeel () );
```
```java
UIManager.setLookAndFeel ( "com.alee.laf.WebLookAndFeel" );
```
Using any of those ways to install WebLaF will give the same result:<br>
All Swing components in your application will be styled using WebLaF UIs.