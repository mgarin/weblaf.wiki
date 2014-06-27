Available since: **[WebLaF v1.17 release](https://github.com/mgarin/weblaf/releases/tag/v1.17)**<br>
Required Java version: **Java 6 update 30 or any later**<br>
Module: **[ui](https://github.com/mgarin/weblaf/tree/master/modules/ui)**

***

### What is it for?

Asynchronous tree (or `WebAsyncTree`) is an extension for `JTree` component that allows you to load tree data asynchronously in a separate non-EDT thread, which means it doesn't block the UI while something is loading unlike the standard `JTree`. This tree is useful for cases when you cannot load tree data right away and data loading methods might hang for a while because of the size of the data, slow connection or any other reason.

As a brief example - `WebFileTree` is based on `WebAsyncTree` and doesn't block the UI if file system doesn't respond fast enough. It simply displays a loader icon on the tree node while childs are being loaded. Though usually that icon will display only for a few milliseconds while files list is being loaded.

***

### What should I know about it?

`WebAsyncTree` uses specific nodes and model and you should know how to use them to avoid any unexpected exceptions from `WebAsyncTree` or its model. Actually, you might never have to work with the tree model (`AsyncTreeModel`) itself, but you will certainly have to use `AsyncTreeDataProvider` for your tree.

##### AsyncUniqueNode

`WebAsyncTree` can work only with nodes assignable to `AsyncUniqueNode`. Each node of this type has an unique ID, busy state variable and special unique animated loader icon. Unique icons are required to properly update visual tree state.

Busy state is updated by the tree itself when appropriate node starts or finishes loading its childs. Loader icon can be used within your own renderer to display busy state (if you want to display it of course) or can simply be ignored.

There is also an option to provide feedback when childs load has failed (this is a pretty common situation in many kinds of applications). To provide small failed state icon under the node icon simply use this inside any tree renderer that extends `WebAsyncTreeCellRenderer`:
```java
setIcon ( node.isFailed () ? getFailedStateIcon ( icon ) : icon );
```
Where `node` is rendered cell node (assignable to `AsyncUniqueNode`) and `icon` is the icon you provide for this cell rendering (for example a folder icon).

##### AsyncTreeDataProvider

This is the heart of the `WebAsyncTree` - this interface provide methods which you should implement to enable tree root and node childs retrieval. It also has method to provide node-dependant filter and comparator to filter-out and sort node childs.

List of `AsyncTreeDataProvider` available methods:<br>
(E is a simple AsyncUniqueNode type reference here)

`public E getRoot ()`<br>
Returns asynchronous tree root node.<br>
This request uses the EDT and should be processed quickly.

`public void loadChilds ( E node, ChildsListener<E> listener )`<br>
Performs child nodes loading for specified tree node.<br>
This request uses a separate thread and will not block UI.<br>
After childs are loaded listener's `childsLoadCompleted` method should be called.<br>
If childs load failed listener's `childsLoadFailed' method should be called instead.

`public Comparator<E> getChildsComparator ( E node )`<br>
You can return custom comparator for the specified node here.<br>
Or simply return null to disable node childs sorting.

`public Filter<E> getChildsFilter ( E node )`<br>
You can return custom filer for the specified node here.<br>
Or simply return null to disable node childs filtering.

`public boolean isLeaf ( E node )`<br>
Returns whether the specified node is leaf (doesn't have any childs) or not.<br>
This request uses the EDT and should be processed quickly.<br>
If you cannot be sure whether the node is leaf or not - simply return `false`, that will allow the tree to expand this node on request. It is not recommended to perform any requests that could hang for a while here as it will hang the UI as well.

Basically `getRoot` and `loadChilds` methods are sufficient to provide tree data.

By the way, you can find this interface implementation examples here: [Sample tree] (https://github.com/mgarin/weblaf/blob/master/src/com/alee/extended/tree/sample/SampleDataProvider.java) and [Files tree](https://github.com/mgarin/weblaf/blob/master/src/com/alee/extended/tree/FileTreeDataProvider.java)

***

### How to use it?

You already know the basics required to use `WebAsyncTree`, let's try it out!<br>
And don't panic! There is a lot of comments in the code below, but the code itself is really small.

First of all, let's make a custom node for your new tree:
```java
import com.alee.extended.tree.AsyncUniqueNode;

/**
 * Sample node.
 *
 * @author Mikle Garin
 */

public class SampleNode extends AsyncUniqueNode
{
    /**
     * Node name to display.
     */
    private String name;

    /**
     * Node type.
     */
    private SampleNodeType type;

    /**
     * Constructs sample node.
     *
     * @param name node name
     * @param type node type
     */
    public SampleNode ( String name, SampleNodeType type )
    {
        super ();
        this.name = name;
        this.type = type;
    }

    /**
     * Returns node name.
     *
     * @return node name
     */
    public String getName ()
    {
        return name;
    }

    /**
     * Changes node name.
     *
     * @param name new node name
     */
    public void setName ( String name )
    {
        this.name = name;
    }

    /**
     * Returns node type.
     *
     * @return node type
     */
    public SampleNodeType getType ()
    {
        return type;
    }

    /**
     * Changes node type.
     *
     * @param type new node type
     */
    public void setType ( SampleNodeType type )
    {
        this.type = type;
    }
}
```
```java
/**
 * Sample node types enumeration.
 *
 * @author Mikle Garin
 */

public enum SampleNodeType
{
    /**
     * Root element type.
     */
    root,

    /**
     * Folder element type.
     */
    folder,

    /**
     * Leaf element type.
     */
    leaf
}
```

Now let's create an AsyncTreeDataProvider for your tree:
```java
import com.alee.extended.tree.AbstractTreeDataProvider;
import com.alee.extended.tree.ChildsListener;
import com.alee.utils.CollectionUtils;
import com.alee.utils.MathUtils;
import com.alee.utils.ThreadUtils;

/**
 * Sample asynchronous tree data provider.
 *
 * @author Mikle Garin
 */

public class SampleDataProvider extends AbstractTreeDataProvider<SampleNode>
{
    /**
     * Returns asynchronous tree sample root node.
     *
     * @return root node
     */
    @Override
    public SampleNode getRoot ()
    {
        return new SampleNode ( "Root", SampleNodeType.root );
    }

    /**
     * Returns sample child nodes for specified asynchronous tree node.
     *
     * @param parent   childs parent node
     * @param listener childs loading progress listener
     */
    @Override
    public void loadChilds ( final SampleNode parent, final ChildsListener<SampleNode> listener )
    {
        // Sample loading delay to see the loader in progress
        ThreadUtils.sleepSafely ( MathUtils.random ( 100, 2000 ) );

        if ( parent.getName ().toLowerCase ().contains ( "fail" ) )
        {
            // Sample load fail
            listener.childsLoadFailed ( new RuntimeException ( "Sample exception cause" ) );
        }
        else
        {
            // Sample childs
            switch ( parent.getType () )
            {
                case root:
                {
                    // Folder type childs
                    final SampleNode folder1 = new SampleNode ( "Folder 1", SampleNodeType.folder );
                    final SampleNode folder2 = new SampleNode ( "Folder 2", SampleNodeType.folder );
                    final SampleNode folder3 = new SampleNode ( "Folder 3", SampleNodeType.folder );
                    final SampleNode folder4 = new SampleNode ( "Fail folder", SampleNodeType.folder );
                    listener.childsLoadCompleted ( CollectionUtils.copy ( folder1, folder2, folder3, folder4 ) );
                    break;
                }
                case folder:
                {
                    // Leaf type childs
                    final SampleNode leaf1 = new SampleNode ( "Leaf 1", SampleNodeType.leaf );
                    final SampleNode leaf2 = new SampleNode ( "Leaf 2", SampleNodeType.leaf );
                    final SampleNode leaf3 = new SampleNode ( "Leaf 3", SampleNodeType.leaf );
                    listener.childsLoadCompleted ( CollectionUtils.copy ( leaf1, leaf2, leaf3 ) );
                    break;
                }
            }
        }
    }

    /**
     * Returns whether the specified sample node is leaf or not.
     * Simply checks the node type to determine if it is leaf or not.
     *
     * @param node node
     * @return true if the specified node is leaf, false otherwise
     */
    @Override
    public boolean isLeaf ( final SampleNode node )
    {
        return node.getType ().equals ( SampleNodeType.leaf );
    }
}
```

I did not mention it before, but you might have to change tree cell renderer and editor to fit your data. There is nothing special about it, simply extend `WebAsyncTreeCellRenderer` and `WebTreeCellEditor` and change whatever you need to. Just don't forget to use the custom loader icon from the `AsyncUniqueNode` in the renderer if you want the tree to display nodes busy state properly:
```java
import com.alee.extended.tree.WebAsyncTreeCellRenderer;
import com.alee.laf.tree.WebTreeElement;
import com.alee.laf.tree.WebTreeUI;

import javax.swing.*;

/**
 * Sample asynchronous tree cell renderer.
 *
 * @author Mikle Garin
 */

public class SampleTreeCellRenderer extends WebAsyncTreeCellRenderer
{
    /**
     * Returns custom tree cell renderer component
     *
     * @param tree       tree
     * @param value      cell value
     * @param isSelected whether cell is selected or not
     * @param expanded   whether cell is expanded or not
     * @param leaf       whether cell is leaf or not
     * @param row        cell row number
     * @param hasFocus   whether cell has focusor not
     * @return renderer component
     */
    @Override
    public WebTreeElement getTreeCellRendererComponent ( final JTree tree, final Object value, final boolean isSelected,
                                                         final boolean expanded, final boolean leaf, final int row, final boolean hasFocus )
    {
        super.getTreeCellRendererComponent ( tree, value, isSelected, expanded, leaf, row, hasFocus );

        if ( value instanceof SampleNode )
        {
            final SampleNode node = ( SampleNode ) value;

            // Node icon
            if ( !node.isLoading () )
            {
                // Type icon
                final ImageIcon icon;
                switch ( node.getType () )
                {
                    case root:
                    {
                        icon = WebTreeUI.ROOT_ICON;
                        break;
                    }
                    case folder:
                    {
                        icon = expanded ? WebTreeUI.OPEN_ICON : WebTreeUI.CLOSED_ICON;
                        break;
                    }
                    case leaf:
                    {
                        icon = WebTreeUI.LEAF_ICON;
                        break;
                    }
                    default:
                    {
                        icon = null;
                        break;
                    }
                }
                setIcon ( node.isFailed () ? getFailedStateIcon ( icon ) : icon );
            }

            // Node text
            setText ( node.getName () );
        }

        return this;
    }
}
```
```java
import com.alee.laf.text.WebTextField;
import com.alee.laf.tree.WebTreeCellEditor;

import javax.swing.*;
import java.awt.*;

/**
 * Sample tree cell editor.
 *
 * @author Mikle Garin
 */

public class SampleTreeCellEditor extends WebTreeCellEditor
{
    /**
     * Last edited node.
     */
    protected SampleNode sampleNode;

    /**
     * Constructs sample tree cell editor.
     */
    public SampleTreeCellEditor ()
    {
        super ();
    }

    /**
     * Returns custom tree cell editor component.
     *
     * @param tree       tree
     * @param value      cell value
     * @param isSelected whether cell is selected or not
     * @param expanded   whether cell is expanded or not
     * @param leaf       whether cell is leaf or not
     * @param row        cell row index
     * @return cell editor component
     */
    @Override
    public Component getTreeCellEditorComponent ( final JTree tree, final Object value, final boolean isSelected, final boolean expanded,
                                                  final boolean leaf, final int row )
    {
        this.sampleNode = ( SampleNode ) value;
        final WebTextField editor = ( WebTextField ) super.getTreeCellEditorComponent ( tree, value, isSelected, expanded, leaf, row );
        editor.setText ( sampleNode.getName () );
        return editor;
    }

    /**
     * Returns current editor's value.
     *
     * @return current editor's value
     */
    @Override
    public Object getCellEditorValue ()
    {
        sampleNode.setName ( delegate.getCellEditorValue ().toString () );
        return sampleNode;
    }
}
```

Now you are ready to create a working asynchronous tree:
```java
import com.alee.extended.tree.WebAsyncTree;
import com.alee.extended.tree.sample.SampleDataProvider;
import com.alee.extended.tree.sample.SampleNode;
import com.alee.extended.tree.sample.SampleTreeCellEditor;
import com.alee.extended.tree.sample.SampleTreeCellRenderer;
import com.alee.extended.window.TestFrame;
import com.alee.laf.WebLookAndFeel;
import com.alee.laf.scroll.WebScrollPane;

/**
 * @author Mikle Garin
 */

public class AsyncTreeExample
{
    public static void main ( final String[] args )
    {
        WebLookAndFeel.install ();

        // Create data provider
        final SampleDataProvider dataProvider = new SampleDataProvider ();

        // Create a tree based on your data provider
        final WebAsyncTree<SampleNode> asyncTree = new WebAsyncTree<SampleNode> ( dataProvider );
        asyncTree.setVisibleRowCount ( 8 );
        asyncTree.setEditable ( true );

        // Setup cell renderer and editor
        asyncTree.setCellRenderer ( new SampleTreeCellRenderer () );
        asyncTree.setCellEditor ( new SampleTreeCellEditor () );

        // Show an example frame
        TestFrame.show ( new WebScrollPane ( asyncTree, false ) );
    }
}
```

Here is what you will see after running this small app:<br>
![Example](http://s7.hostingkartinok.com/uploads/images/2014/03/76cb024cf578b30f23873feb9ca8d74d.png)

Clean and simple, isn't it? :)
This example could also be found in library.