### Including WebLaF library

First of all you need to download one of two binary versions of WebLaF library:<br>
https://github.com/mgarin/weblaf/releases<br>
You need either `weblaf-x.xx.jar` or `weblaf-complete-x.xx.jar` where x.xx is the latest available version. The difference between those jars is that `-complete` jar include libraries WebLaF uses. In case you are using the other one you will have to manually attach WebLaF libraries to your project. Its up to you to choose which one you want to have.

You can also use separated `core` and `ui` binaries: `weblaf-core-x.xx.jar` and `weblaf-ui-x.xx.jar`. Two of them are equal to `weblaf-x.xx.jar`. Those might be useful if you want to use `core` separately from the `ui` sometimes, for example for your server-side application.

After you have downloaded the binaries you will have to include them into your application's classpath.<br>
[Including JAR in application's classpath](http://stackoverflow.com/questions/8084926/including-jar-files-in-class-path)

If you are using some of modern IDEs you might wanna read one of these:<br>
[Adding JAR to IntelliJ IDEA project classpath](http://stackoverflow.com/questions/16742085/adding-jar-files-to-intellijidea-classpath)<br>
[Adding JAR to NetBeans project classpath](http://stackoverflow.com/questions/4879903/how-to-add-a-jar-in-netbeans)<br>
[Adding JAR to Eclipse project classpath](http://www.wikihow.com/Add-JARs-to-Project-Build-Paths-in-Eclipse-(Java))<br>
Those are just first relevant articles/answers i have found. You might want to look into your IDE's manual to read about all the specifics.

***

### Using WebLaF in code

Now when you have included WebLaF into your project there are a few fast and convenient ways to use WebLaF as your application L&F. I suggest you to use this one:
```java
WebLookAndFeel.install ();
```

Of course it should be done inside EDT (Event Dispatch Thread):
```java
public class UsageExample
{
    public static void main ( String[] args )
    {
        // You should work with UI (including installing L&F) inside Event Dispatch Thread (EDT)
        SwingUtilities.invokeLater ( new Runnable ()
        {
            public void run ()
            {
                // Install WebLaF as application L&F
                WebLookAndFeel.install ();

                // Create you Swing application here
                // JFrame frame = ...
            }
        } );
    }
}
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

Here is how this application:
```java
public class TestApp
{
    public static void main ( final String[] args )
    {
        SwingUtilities.invokeLater ( new Runnable ()
        {
            public void run ()
            {
                // Initialize L&F here, before creating any UI

                final JTextArea textArea = new JTextArea ( "Simple text area" );
                final JScrollPane scrollPane = new JScrollPane ( textArea );
                scrollPane.setPreferredSize ( new Dimension ( 300, 150 ) );
                scrollPane.setVerticalScrollBarPolicy ( ScrollPaneConstants.VERTICAL_SCROLLBAR_ALWAYS );
                scrollPane.setHorizontalScrollBarPolicy ( ScrollPaneConstants.HORIZONTAL_SCROLLBAR_ALWAYS );

                final JProgressBar progressBar = new JProgressBar ();
                progressBar.setIndeterminate ( true );

                final JButton ok = new JButton ( "Ok" );
                final JButton cancel = new JButton ( "Cancel" );

                TestFrame.show ( new GroupPanel ( GroupingType.fillFirst, 5, false, scrollPane, progressBar,
                        new GroupPanel ( GroupingType.fillFirst, 5, new WhiteSpace (), ok, cancel ) ), 5 );
            }
        } );
    }
}
```
looks like with MetalLookAndFeel:<br>
![MetalLookAndFeel styling](http://s7.hostingkartinok.com/uploads/images/2014/07/f261ded464d5a6e7744447a30ed7d5f6.png)<br>
NimbusLookAndFeel:<br>
![NimbusLookAndFeel styling](http://s7.hostingkartinok.com/uploads/images/2014/07/4f489af9968ee55a7e18ccc90f9fa4c7.png)<br>
and WebLaF:<br>
![WebLaF styling](http://s7.hostingkartinok.com/uploads/images/2014/04/22cd8362767145864ea4928c54847c32.png)

***

### Using WebLaF core

To properly use core WebLaF features you will need to initialize core managers:
```java
CoreManagers.initialize ();
```
Nothing else is required.

***

### Using WebLaF components and managers

If you want to use custom WebLaF components or Swing components with WebLaF styling you will have to initialize WebLaF managers instead of installing WebLaF as your application L&F.

There are two ways to initialize them - through the L&F class:
```java
WebLookAndFeel.initializeManagers ();
```
Or through the separate `WebLafManagers` class:
```java
WebLafManagers.initialize ();
```

So this is how it could be done in context of the application:
```java
public class UsageExample
{
    public static void main ( String[] args )
    {
        // You should work with UI (including installing L&F) inside Event Dispatch Thread (EDT)
        SwingUtilities.invokeLater ( new Runnable ()
        {
            public void run ()
            {
                // Initializing WebLaF managers
                // Your application L&F will still be the same as before
                WebLookAndFeel.initializeManagers ();

                // Use custom WebLaF components here
                // WebButton button = ...
            }
        } );
    }
}
```
Any Web-named component will still have WebLaF styling, any Swing J-named component will have styling of your currently installed L&F (for example NimbusLookAndFeel).

Here is an example with differently styled buttons:
```java
public class TestApp
{
    public static void main ( final String[] args )
    {
        SwingUtilities.invokeLater ( new Runnable ()
        {
            public void run ()
            {
                try
                {
                    UIManager.setLookAndFeel ( NimbusLookAndFeel.class.getCanonicalName () );
                    WebLookAndFeel.initializeManagers ();
                    
                    final JButton jButton = new JButton ( "Nimbus button" );
                    final WebButton webButton = new WebButton ( "WebLaF button" );
                    TestFrame.show ( new GroupPanel ( 5, jButton, webButton ), 5 );
                }
                catch ( final ClassNotFoundException e )
                {
                    e.printStackTrace ();
                }
                catch ( final InstantiationException e )
                {
                    e.printStackTrace ();
                }
                catch ( final IllegalAccessException e )
                {
                    e.printStackTrace ();
                }
                catch ( final UnsupportedLookAndFeelException e )
                {
                    e.printStackTrace ();
                }
            }
        } );
    }
}
```
Here is how it will look like:<br>
![WebLaF and Nimbus together](http://s7.hostingkartinok.com/uploads/images/2014/04/9540bd4ead46252e5be2ca98b367a0ea.png)

***

That is all for the basics, thanks for reading!