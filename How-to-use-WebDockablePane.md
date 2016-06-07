Available since: **[WebLaF v1.2.9 release](https://github.com/mgarin/weblaf/releases/tag/v1.2.9)**<br>
Required Java version: **Java 6 update 30 or any later**<br>
Module: **[ui](https://github.com/mgarin/weblaf/tree/master/modules/ui)**

***

### What is it for?

Dockable pane (or `WebDockablePane`) is a highly customized container that could hold single content element (any `JComponent`) and multiple instances of frame elements (instances of `WebDockableFrame`) and provides flexible customization of element sizes and positions.

***

### What should I know about it?

Dockable framework operates with two main types of components:

- `WebDockablePane` - base dockable area container that can be placed where you want it to be within application
- `WebDockableFrame` - custom container with a title panel that can be moved and resized within pane

All dockable data is stored within `WebDockablePane` model implementation and described by a set of classes:

- `DockablePaneModel` - model holding `WebDockablePane` data and custom layout
- `WebDockablePaneModel` - basic implementation of `DockablePaneModel`
- `DockableElement` - base interface for all structural data elements
- `DockableContainer` - base interface for all container data elements
- `DockableContentElement` - element representing dockable pane content within elements structure
- `DockableFrameElement` - element representing dockable frame within elements structure
- `DockableListContainer` - base layout representing either horizontal or vertical list of dockable elements

`WebDockablePane` uses hierarchical data to store its elements positions which heavily affects the way they can be moved around and how layout is functioning in general. For example it might be quite hard to position elements on the pane the way you want it to be initially from the code, but on the opposite side it offers flexible layout in which elements can be placed anywhere you want them to be in runtime and that position can then be saved and reused later on.

All implementations of `DockableElement` are serializable and are annotated for convenient serialization/deserialization through XStream. That is used to save and restore dockable pane model data (elements position, size, state).

***

### How to use it?

##### WebDockablePane

First of all you need to create and configure an instance of `WebDockablePane` where you will add your custom frames and content:
```java
final WebDockablePane dockablePane = new WebDockablePane ();
dockablePane.setSidebarVisibility ( SidebarVisibility.all );
dockablePane.setPreferredSize ( 500, 400 );
```
All configurations can also be applied later on, but it is more optimal to provide them first to avoid excessive UI updates on startup. 

Here is the full list of `WebDockablePane` settings:

- `sidebarVisibility` - describes when sidebar buttons should be visible
- `contentSpacing` - spacing between all pane elements except sidebar buttons
- `resizeGripper` - draggable resize gripper width
- `minimumElementSize` - minimum visible elements size
- `occupyMinimumSizeForChildren` - whether or not containers minimum size should include children minimum sizes

More options will be added in future depending on what would be required/requested.

Next step is configuring dockable settings auto-save to avoid dockable frame and content positions reset after each application startup. This can be easily done using existing methods:
```
dockablePane.registerSettings ( "MyDockablePane", "state" );
```
I will explain how this feature works a bit later so we don't get distracted right now.

##### WebDockableFrame

Now it is time to put something into the dockable pane. 

Let's start with a small frame with a common file tree as content:
```java
final WebDockableFrame frame = new WebDockableFrame ( "filesystem", "File system" );
frame.setPosition ( CompassDirection.west );
frame.add ( new WebScrollPane ( new WebFileTree () ) );
```
The most important setting for `WebDockableFrame` is its `id` - it will be used to reference that frame in model and also save and restore its position data. That ID should be unique within single dockable pane instance.

Here is the full list of `WebDockableFrame` settings:

- `id` of the frame unique within its dockable pane
- `icon` which will be visible in title and on the sidebar button
- `title` which will be visible in title and on the sidebar button
- `position` which specifies initial position of the frame relative to dockable pane content
- `state` which will affect the way it is displayed initially
- `closable` and `floatable` options enabling additional frame title buttons
- `draggable` option allowing or disabling frames drag and drop functionality 
- `resetOnClose` option which asks model to reset frame data when it is closed

More options will be added in future depending on what would be required/requested.

So, back to the track, we have our frame now - let's add it into the pane:
```java
dockablePane.openFrame ( frame );
```
This call will add our frame onto the dockable pane and ensure that dockable pane model will have position data on that frame.

Now we can put all parts together and run our mini-application:
```java
public class Example
{
    public static void main ( final String[] args )
    {
        WebLookAndFeel.install ();

        final WebDockablePane dockablePane = new WebDockablePane ();
        dockablePane.setSidebarVisibility ( SidebarVisibility.all );
        dockablePane.setPreferredSize ( 500, 400 );
        dockablePane.registerSettings ( "MyDockablePane", "state" );

        final WebDockableFrame frame = new WebDockableFrame ( "filesystem", "File system" );
        frame.setPosition ( CompassDirection.west );
        frame.add ( new WebScrollPane ( new WebFileTree () ) );
        dockablePane.openFrame ( frame );

        TestFrame.show ( dockablePane );
    }
}
```
Here is what we will see:<br>
![Dockable example](http://weblookandfeel.com/wiki/dockable-example2.png)

##### Content

Last but not least - dockable pane content. You can provide any `JComponent`-based Swing component as dockable pane content. It will fill middle area of the dockable pane left free after all visible docked frames are placed.

We will use `WebDocumentPane` with three opened tabs as our example content:
```java
final WebDocumentPane tabs = new WebDocumentPane ();
tabs.openDocument ( new DocumentData ( "1", WebLookAndFeel.getIcon ( 16 ), "Tab 1", new WebLabel ( "Sample tab" ) ) );
tabs.openDocument ( new DocumentData ( "2", WebLookAndFeel.getIcon ( 16 ), "Tab 2", new WebLabel ( "Sample tab" ) ) );
tabs.openDocument ( new DocumentData ( "3", WebLookAndFeel.getIcon ( 16 ), "Tab 3", new WebLabel ( "Sample tab" ) ) );
```
Now we just need to set it into dockable pane:
```java
dockablePane.setContent ( tabs );
```

##### Styling

This is how our example look like at this point:<br>
![Dockable example](http://weblookandfeel.com/wiki/dockable-example3.png)

Not too visually appealing, right? So let's tune the code a bit:
```java
public class Example
{
    public static void main ( final String[] args )
    {
        WebLookAndFeel.install ();

        final WebDockablePane dockablePane = new WebDockablePane ();
        dockablePane.setSidebarVisibility ( SidebarVisibility.all );
        dockablePane.setPreferredSize ( 500, 400 );
        dockablePane.registerSettings ( "MyDockablePane", "state" );

        final WebDockableFrame frame = new WebDockableFrame ( "filesystem", "File system" );
        frame.setPosition ( CompassDirection.west );
        frame.add ( new WebScrollPane ( StyleId.scrollpaneUndecorated, new WebFileTree () ) );
        dockablePane.openFrame ( frame );

        final WebDocumentPane tabs = new WebDocumentPane ();
        tabs.openDocument ( new DocumentData ( "1", WebLookAndFeel.getIcon ( 16 ), "Tab 1", new WebLabel ( "Sample tab", WebLabel.CENTER ) ) );
        tabs.openDocument ( new DocumentData ( "2", WebLookAndFeel.getIcon ( 16 ), "Tab 2", new WebLabel ( "Sample tab", WebLabel.CENTER ) ) );
        tabs.openDocument ( new DocumentData ( "3", WebLookAndFeel.getIcon ( 16 ), "Tab 3", new WebLabel ( "Sample tab", WebLabel.CENTER ) ) );
        dockablePane.setContent ( new WebPanel ( StyleId.panelDecorated, tabs ) );

        TestFrame.show ( dockablePane );
    }
}
```
Just a custom decorated container for `WebDocumentPane` and a few predefined styles make our example look times better:<br>
![Dockable example](http://weblookandfeel.com/wiki/dockable-example4.png)

In case you want to fully restyle dockable elements - you will need to create custom `WebDockablePane` and `WebDockableFrame` styles. I suggest looking at default `dockablepane.xml` and `dockableframe.xml` first:
https://github.com/mgarin/weblaf/blob/styling/modules/ui/src/com/alee/skin/web/resources/dockablepane.xml
https://github.com/mgarin/weblaf/blob/styling/modules/ui/src/com/alee/skin/web/resources/dockableframe.xml

These two parts of default skin contain all dockable pane and frame styles, including styles for all of their sub-components like frame title and sidebar button and can be extended or overridden within your custom skins or skin extensions.

##### Element sizes

One of important things when you are working with docking framework is initial size of each element on the pane. When you are adding frame into the dockable pane first time its preferred size will affect its size on the pane and the way resize is performed.

There are two ways to handle frames and content sizes properly and each of those have its own pros and cons:

1. Easiest way - simply set custom preferred size for your frame, frame content or dockable pane content. That will ensure that frame doesn't want too much space or isn't too small initially. 
  - pros: Simple, always works exactly as you imagine it would
  - cons: Doesn't take actual content sizes into account

2. Harder way - create frame and dockable pane content in such way that it will return preferred size you want it to have. This might be tricky with some components and will require good knowledge of components you are working with. For example some components might switch between static and dynamic preferred sizes depending on their configuration - like `JTextField` - by default its preferred size depends on its text content, but if you provide specific amount of visible columns it will become static.
  - pros: Content provides desired preferred size on its own which eventually minimizes chances to get issues
  - cons: Harder to configure than simple preferred size

I personally always suggest the second option when it is possible as it is design-correct in terms of the Swing UI. Also having too many custom preferred sizes in components will eventually cause you a lot of headache as it completely denies actual component preferred size when set and might cause different layouts to place component incorrectly.

You can follow a simple rule - if component offers tools to configure its own preferred size - use them, if not - consider using some layout that might fit component into bounds you want it to take. If neither of those two options work for your specific case then you can actually use preferred size as your last resort.

Let's have a look at this code example:
```java
public class Example
{
    public static void main ( final String[] args )
    {
        WebLookAndFeel.install ();

        final ImageIcon icon = WebLookAndFeel.getIcon ( 16 );

        final WebDockablePane dockablePane = new WebDockablePane ();
        dockablePane.setSidebarVisibility ( SidebarVisibility.minimized );
        dockablePane.setPreferredSize ( 800, 600 );

        final WebDockableFrame filesystem = new WebDockableFrame ( "filesystem", icon, "File system" );
        filesystem.setPosition ( CompassDirection.west );
        filesystem.setPreferredWidth ( 210 );
        filesystem.add ( new WebScrollPane ( StyleId.scrollpaneUndecorated, new WebFileTree () ) );
        dockablePane.openFrame ( filesystem );

        final WebDockableFrame textarea = new WebDockableFrame ( "textarea", icon, "Text area" );
        textarea.setPosition ( CompassDirection.east );
        textarea.setPreferredWidth ( 210 );
        textarea.add ( new WebScrollPane ( StyleId.scrollpaneUndecorated, new WebTextArea () ) );
        dockablePane.openFrame ( textarea );

        final WebDockableFrame labelframe = new WebDockableFrame ( "labe", icon, "Label frame" );
        labelframe.setPosition ( CompassDirection.south );
        labelframe.setPreferredHeight ( 150 );
        labelframe.add ( new WebScrollPane ( StyleId.scrollpaneUndecorated, new WebLabel ( "Content", WebLabel.CENTER ) ) );
        dockablePane.openFrame ( labelframe );

        final WebDocumentPane tabs = new WebDocumentPane ();
        tabs.openDocument ( new DocumentData ( "1", icon, "Tab 1", new WebLabel ( "Sample tab", WebLabel.CENTER ) ) );
        tabs.openDocument ( new DocumentData ( "2", icon, "Tab 2", new WebLabel ( "Sample tab", WebLabel.CENTER ) ) );
        tabs.openDocument ( new DocumentData ( "3", icon, "Tab 3", new WebLabel ( "Sample tab", WebLabel.CENTER ) ) );
        dockablePane.setContent ( new WebPanel ( StyleId.panelDecoratedFocusable, tabs ) );

        TestFrame.show ( dockablePane );
    }
}
```
This is what you will see if you launch it:<br>
![Dockable example](http://weblookandfeel.com/wiki/dockable-example5.png)

Seems good so far? Yes, but only until we will start dragging our frames around:<br>
![Dockable example](http://weblookandfeel.com/wiki/dockable-example6.png)

Label frame is still far thanks to the title width, but two other frames have got their sizes distorted. Why did that happen? Well, because they actually have those preferred heights. We only modified their preferred widths and left heights untouched in the code. Of course we can specify widths as well, but I would rather work a bit more with each frame to make give out preferred size I want.

**Tree frame** - it contains scroll pane with a tree. Scroll pane uses either its content preferred size or the one returned by `Scrollable` method implementation if component implements it. Tree does implement `Scrollable` and even offers additional method on top of that, we will use it:
```java
tree.setVisibleRowCount ( 5 );
```
This will fix frame height. Width will unfortunately always depend on tree width, so this is one of the cases where you might want to provide preferred width as I did from the start in this example.

**Text area frame** - it contains scroll pane with a text area which also implements `Scrollable` and on top of that allows you to specify visible rows and columns count:
```java
view.setRows ( 5 );
view.setColumns ( 20 );
```
This will fix both - width and height, so we won't need frame preferred size anymore.

**Label frame** - it contains simple label as the only content. If you want this frame to take more than just that label size you will have to provide full preferred size for it or the frame:
```java
labelframe.setPreferredSize ( 210, 150 );
```

Now let's have a look at full example code again:
```java
public class Example
{
    public static void main ( final String[] args )
    {
        WebLookAndFeel.install ();

        final ImageIcon icon = WebLookAndFeel.getIcon ( 16 );

        final WebDockablePane dockablePane = new WebDockablePane ();
        dockablePane.setSidebarVisibility ( SidebarVisibility.minimized );
        dockablePane.setPreferredSize ( 800, 600 );

        final WebDockableFrame filesystem = new WebDockableFrame ( "filesystem", icon, "File system" );
        filesystem.setPosition ( CompassDirection.west );
        filesystem.setPreferredWidth ( 210 );
        final WebFileTree tree = new WebFileTree ();
        tree.setVisibleRowCount ( 5 );
        filesystem.add ( new WebScrollPane ( StyleId.scrollpaneUndecorated, tree ) );
        dockablePane.openFrame ( filesystem );

        final WebDockableFrame textarea = new WebDockableFrame ( "textarea", icon, "Text area" );
        textarea.setPosition ( CompassDirection.east );
        final WebTextArea view = new WebTextArea ();
        view.setRows ( 5 );
        view.setColumns ( 20 );
        textarea.add ( new WebScrollPane ( StyleId.scrollpaneUndecorated, view ) );
        dockablePane.openFrame ( textarea );

        final WebDockableFrame labelframe = new WebDockableFrame ( "labe", icon, "Label frame" );
        labelframe.setPosition ( CompassDirection.south );
        labelframe.setPreferredSize ( 210, 150 );
        labelframe.add ( new WebScrollPane ( StyleId.scrollpaneUndecorated, new WebLabel ( "Content", WebLabel.CENTER ) ) );
        dockablePane.openFrame ( labelframe );

        final WebDocumentPane tabs = new WebDocumentPane ();
        tabs.openDocument ( new DocumentData ( "1", icon, "Tab 1", new WebLabel ( "Sample tab", WebLabel.CENTER ) ) );
        tabs.openDocument ( new DocumentData ( "2", icon, "Tab 2", new WebLabel ( "Sample tab", WebLabel.CENTER ) ) );
        tabs.openDocument ( new DocumentData ( "3", icon, "Tab 3", new WebLabel ( "Sample tab", WebLabel.CENTER ) ) );
        dockablePane.setContent ( new WebPanel ( StyleId.panelDecoratedFocusable, tabs ) );

        TestFrame.show ( dockablePane );
    }
}
```
Now we have a healthy mix of components configurations and preferred sizes complementing some areas.

##### Save/restore state

I have mentioned this piece of code at the start:
```java
dockablePane.registerSettings ( "MyDockablePane", "state" );
```
So this basically asks WebLaF `SettingsManager` to store this dockable pane settings into separate `MyDockablePane` group under `state` key - practically this will be a separate `MyDockablePane.xml` file in file system which will contain serialized settings. Location of that file will is determined by `SettingsManager` configuration. Check [How to use SettingsManager](https://github.com/mgarin/weblaf/wiki/How-to-use-SettingsManager) article for more information on how `SettingsManager` works.

You might want to execute this line of code before adding any frames or displaying dockable pane, otherwise this might cause major UI updates which won't be visually appealing. Plus preloading settings earlier will also optimize your application startup performance which is never a bad thing.

It might sound complicated, but all it does - registers `DockablePaneSettingsProcessor` for your dockable pane instance. That processor listens for dockable elements changes (for example when you move a frame an event is generated) and auto-saves model data.

That data can be retrieved directly from dockable pane:
```java
DockableContainer state = dockablePane.getState ();
```
This state object contains information about current dockable pane structure and it is also serializable and annotated for convenient usage in conjunction with XStream library.

State can also be restored for any specific dockable pane at any time:
```java
dockablePane.setState ( state );
```
Also you don't need to worry that restored data might not contain some of your frames. If data for any specific frame is missing it will be created and properly added into the model.

***

That is pretty much all you need to know to start working with `WebDockablePane`.

If this article still doesn't explain something, incomplete or can be improved somehow - contact me using any possible way convenient for you, I will make sure to improve it:

- [Chat with me on Gitter](https://gitter.im/mgarin/weblaf)
- [Post request on GitHub](https://github.com/mgarin/weblaf/issues/new)
- [Email me](mailto:mgarin@alee.com)