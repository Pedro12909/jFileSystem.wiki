# Deleting a File/Folder

The process of removing an item from the file structure is a pretty simple process. First, we have to find the parent folder of the item we want to remove. Then, remove the wanted file from the parent's list of children.

```java
    public void deleteItem(Item item) {
        if (item == null) {
            throw new IllegalArgumentException("Could not find path specified.");
        }
        int indexOfFather = item.getAbsolutePath().lastIndexOf("/");

        String pathOfParent = item.getAbsolutePath().substring(0, indexOfFather);

        Item currentParent = null;

        if (pathOfParent.equals("")) {
            currentParent = root;
        } else {
            currentParent= findItem(pathOfParent);
        }

        ((Folder)currentParent).deleteChild(item);
    }
```
