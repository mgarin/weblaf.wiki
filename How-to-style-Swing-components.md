Available since: **[WebLaF v1.2.9 release](https://github.com/mgarin/weblaf/releases/tag/v1.2.9)**<br>
Required Java version: **Java 6 update 30 or any later**<br>
Module: **[ui](https://github.com/mgarin/weblaf/tree/master/modules/ui)**

***

### How to?

As you might know - all `Web`-components coming along with WebLaF have a lot of additional convenience methods to access various exclusive component and library features. One of such features is styling system allowing you to re-style any components to look the way you want them to be.

To simplify re-styling of each specific component all `Web`-components implement `Styleable` interface and provide multiple bridge methods leading into `StyleManager`. Also all `Web`-components provide an additional constructor where you can put `StyleId` for that specific component instance on its creation. Here are a few examples of how common re-styled button would look like in code:
```java
final WebButton button = new WebButton ( StyleId.of ( "custom" ) );
```
```java
final WebButton button = new WebButton ();
button.setStyleId ( StyleId.of ( "custom" ) );
```
Though that would force you to use WebLaF imports directly which is not good if WebLaF is simply one of Look and Feel options your application has and even in that case you might still want to customize some UI elements to look better differently.

This is where an additional option of styling base Swing components kicks in:
```java
final JButton button = new JButton ();
button.putClientProperty ( "styleId", "custom" );
```
As soon as you put this property into component it will be updated with according style if one can be found.

**Note:** you also provide `StyleId.of ( "custom" )` instance instead of "custom" and use `StyleId.STYLE_PROPERTY` reference instead of "styleId", but that will force you to use WebLaF imports which might not be acceptable in some cases.

There is also a second option that can be specified in a similar way:
```java
final JPanel panel = new JPanel ();
final JButton button = new JButton ();
button.putClientProperty ( "styleId", "custom" );
button.putClientProperty ( "parent", panel );
```
This might be required if you are using a complex structure of styles instead of a flat list. 

**Note:** "parent" can also be repaced with `StyleId.PARENT_STYLE_PROPERTY` reference here.