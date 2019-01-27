# File/Folder Creation

## Creating a File
A File can be created in one of two ways: with or without content. If the latter is not specified, it will pass an empty string to it's attribute. Below are both constructors for the File class. `validateName(name)` checks if the given name is valid (forbids special characters and other illegal tokens).
```java
    public File(String name,
                Author loggedUser, Permissions permissions) {
        super(name, loggedUser, permissions);

        content = "";
    }

    public File(String name, String content,
                Author loggedUser, Permissions permissions) {
        super(name, loggedUser, permissions);

        this.content = content;
    }

    @Override
    protected String validateName(String name) {
        IllegalArgumentException e =
                new IllegalArgumentException("Invalid file name given.");

        if (name == null) throw e;

        if (name.trim().equals("")) throw e;

        if (name.matches(".*[!§@#€$%&/()=?'*+`´ºª~^;,].*")) throw e;

        return name;
    }
```

***

## Creating a Folder
Creating a folder works the same way as creating a file, with the exception that it's content(folder's children) is not specified on constructor. Similarly to the above, the folder name needs to be validated to prevent illegal characters. Since files and folders allow different rules for their names, separate methods need to be implemented.

```java
    public Folder(String name, Author loggedUser, Permissions permissions) {
        super(name, loggedUser, permissions);

        children = new LinkedList<>();
    }

    @Override
    protected String validateName(String name) {
        IllegalArgumentException e =
                new IllegalArgumentException("Invalid file name given.");

        if (name == null) throw e;

        if (name.trim().equals("")) throw e;

        if (name.matches(".*[.!§@#€$%&()=?'*+`´ºª~^;,].*")) throw e;

        return name;
    }
```

***

## Adding the newly created Item to the File Structure

After creating the new Item, it needs to be added to the File Structure. This is a 3 step process:

1. Validate if the destination path exists and is valid;
2. Add the new item to the destination folder;
3. Update the new item's absolute path to match it's new destination (if this item is a folder and has children, then it needs to recursively update the paths of it's children)

**FileSystem.java**
```java
    public void addItemToFolder(String pathToFolder, Item newItem) {
        if (newItem == null) {
            throw new IllegalArgumentException("Null Item given.");
        }

        Item foundItem = findItem(pathToFolder);

        if (foundItem == null) {
            throw new IllegalArgumentException("Could not find path specified.");
        }

        if (foundItem instanceof File) {
            throw new IllegalArgumentException("Cannot add items to file.");
        }

        ((Folder)foundItem).addChild(newItem);
    }
```

**Folder.java**
```java
   public void updatePath(String pathOfParent) {
        for (Item child : children) {
            if (pathOfParent.equals("/")) {
                child.changePath(pathOfParent + child.getName());
            } else {
                child.changePath(pathOfParent + "/" + child.getName());
            }

            if (child instanceof Folder) {
                ((Folder)child).updatePath(child.getAbsolutePath());
            }
        }
    }
```

