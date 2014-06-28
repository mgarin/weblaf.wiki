Available since: **[WebLaF v1.28 release](https://github.com/mgarin/weblaf/releases/tag/v1.28)**<br>
Required Java version: **Java 6 update 30 or any later**<br>
Module: **[ui](https://github.com/mgarin/weblaf/tree/master/modules/ui)**

***

### What is it for?

`PopupMenuGenerator` it is exactly what its title says it is - it helps you to generate standard Swing menus with minimum amount of code and maximum output.

I came up with its concept while I was working on a separate project that had loads of different menus for various trees, lists and tables. It actually reduces the amount of code required to create a menu by three or four times (or even more if you are using lambda expressions from JDK8) and makes the menu code clean and easily readable.

***

### What should I know about it?

Usually when creating menus there are a few common parts needed for each menu item:
- Menu item icons
- Menu item text
- Menu item action

What `PopupMenuGenerator` simply takes control over initializing icons, handling translations or text for the menu items and providing convenient methods to add items into menu in just one single call. There is actually nothing special about this tool, it does almost the same things you do each time when initializing some menu for your Swing components.

***

### How to use it?

There are are three steps to create menu:

**1. Initialize `PopupMenuGenerator`**
```java
// You can provide your own WebPopupMenu instance into the constructor
final PopupMenuGenerator menu = new PopupMenuGenerator ();

// Setup menu item icons location
menu.setIconSettings ( PopupMenuGeneratorExample.class, "icons/menu/", ".png" );

// Setup language prefix if your menu is translated using LanguageManager
menu.setLanguagePrefix ( "my.example.menu" );
```

**2. Create various menu items**<br>
Using either JDK7 and earlier syntax:
```java
// First "add" is the icon file name, can be null
// Second "add" is the menu item language key or simple text
// Third is the menu item hotkey
// Fourth is the menu item action
menu.addItem ( "add", "add", Hotkey.CTRL_N, new ActionListener ()
{
    @Override
    public void actionPerformed ( final ActionEvent e )
    {
        // Example add action
    }
} );
menu.addItem ( "delete", "delete", Hotkey.DELETE, new ActionListener ()
{
    @Override
    public void actionPerformed ( final ActionEvent e )
    {
        // Example delete action
    }
} );
menu.addSeparator ();
menu.addItem ( "open", "open", Hotkey.CTRL_O, new ActionListener ()
{
    @Override
    public void actionPerformed ( final ActionEvent e )
    {
        // Example open action
    }
} );
menu.addItem ( "save", "save", Hotkey.CTRL_S, new ActionListener ()
{
    @Override
    public void actionPerformed ( final ActionEvent e )
    {
        // Example save action
    }
} );
menu.addSeparator ();
menu.addItem ( "exit", "exit", Hotkey.ALT_F4, new ActionListener ()
{
    @Override
    public void actionPerformed ( final ActionEvent e )
    {
        System.exit ( 0 );
    }
} );
```
Or JDK8 and later lambda expressions:
```java
// First "add" is the icon file name, can be null
// Second "add" is the menu item language key or simple text
// Third is the menu item hotkey
// Fourth is the menu item action
menu.addItem ( "add", "add", Hotkey.CTRL_N, e -> {
    // Example add action
} );
menu.addItem ( "delete", "delete", Hotkey.DELETE, e -> {
    // Example delete action
} );
menu.addSeparator ();
menu.addItem ( "open", "open", Hotkey.CTRL_O, e -> {
    // Example open action
} );
menu.addItem ( "save", "save", Hotkey.CTRL_S, e -> {
    // Example save action
} );
menu.addSeparator ();
menu.addItem ( "exit", "exit", Hotkey.ALT_F4, e -> System.exit ( 0 ) );
```
This can actually look even shorter.

**3. Display menu**
```java
menu.getPopupMenu ().show ( source, x, y );
```

Thats all you need!

There is also a large amounts of various `add...` methods in the `PopupMenuGenerator` you can use to add any custom menu items you want.

Here is the full working example you can run:
```java
public class PopupMenuGeneratorExample
{
    public static void main ( final String[] args )
    {
        WebLookAndFeel.install ();

        final PopupMenuGenerator menu = new PopupMenuGenerator ();
        menu.setIconSettings ( PopupMenuGeneratorExample.class, "icons/menu/", ".png" );
        menu.setLanguagePrefix ( "my.example.menu" );

        menu.addItem ( "add", "add", Hotkey.CTRL_N, e -> {
            // Example add action
        } );
        menu.addItem ( "delete", "delete", Hotkey.DELETE, e -> {
            // Example delete action
        } );
        menu.addSeparator ();
        menu.addItem ( "open", "open", Hotkey.CTRL_O, e -> {
            // Example open action
        } );
        menu.addItem ( "save", "save", Hotkey.CTRL_S, e -> {
            // Example save action
        } );
        menu.addSeparator ();
        menu.addItem ( "exit", "exit", Hotkey.ALT_F4, e -> System.exit ( 0 ) );

        TestFrame.show ( new WebButton ( "Show menu", e -> {
            final Component source = ( Component ) e.getSource ();
            menu.getPopupMenu ().show ( source, 0, source.getHeight () );
        } ) );
    }
}
```
Note that even if icons location is set and icon names are passed - if they aren't found they will simply be ignored. Same applies to the item translations through LanguageManager - if the menu item key is not found, provided text is displayed "as is".

In later updates I will be extending this feature by adding more possible options and settings you might want to configure while creating your own menus.