# Copying/Moving Items

The process of moving and copying items from one folder to another is pretty similar. The only difference between both is that moving a file removes the Item from it's previous location.

Before performing both of these operations 2 things need to be validated:
* The destination Item is a Folder
* The destination Folder is not a child of the moved/copied Item (this prevents infinite loops and stack overflow problems)

![](https://i.ibb.co/6WQTfKF/Untitled-Diagram.png)

### Copy Item
```java
    public void copyItem(Item item, String newPath) {
        if (item == null)
            throw new IllegalArgumentException("Null item given.");

        Folder newParent = checkPathIsFolder(newPath);

        checkInfiniteLoop(item, newParent);

        newParent.addChild(item);
    }
```

### Move Item
```java
    public void moveItem(Item item, String newPath) {
        if (item == null)
            throw new IllegalArgumentException("Null item given.");

        Folder newParent = checkPathIsFolder(newPath);

        checkInfiniteLoop(item, newParent);

        deleteItem(item);

        newParent.addChild(item);
    }
```

### Checking for Infinite Loops
```java
   /**
     * Checks if item is parent of new parent
     * Used to prevent stack overflow errors when
     * moving/copying a folder to one of it's children
     *
     * @param item item to be moved
     * @param newParent destination folder
     */
    private void checkInfiniteLoop(Item item, Folder newParent) {
        if (item instanceof Folder) {
            if (((Folder)item).findFolder(newParent) != null) {
                throw new IllegalArgumentException("Cannot add item to itself.");
            }
        }
    } 
```