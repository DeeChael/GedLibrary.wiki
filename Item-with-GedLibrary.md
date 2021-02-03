Why use GItem in GedLibrary?

Because GItem is Serializable!

You can save GItem as a file!

But you cannot save org.bukkit.inventory.ItemStack as a file!

So GItem is better than ItemStack

You can get GItem with `new GItem(org.bukkit.inventory.ItemStack itemStack)` or `new GItem(org.bukkit.Material)`

Don't worry, all data will be saved in GItem!

## But how do I get ItemStack from GItem?

You can get ItemStack from GItem with `GItem#getHandle()`

It will return a ItemStack

## How to save GItem as a file?

You need import java.io.*

Create a new file `File file = new File("example.ged");`

Check if exist, continue, else create `if (!file.exists()) file.createNewFile();`

Create a new ObjectOutputStream `ObjectOutputStream objectOutputStream = new ObjectOutputStream(new FileOutputStream(file));`

Than save your item objectOutputStream.writeObject( GItem );

Don't forget to close the stream `objectOutputStream.close();`

## How to read GItem from a file?

You need import java.io.*

Create a new file `File file = new File("example.ged");`

Check if exist, continue, else return `if (!file.exists()) return;`

Create a new ObjectInputStream `ObjectInputStream objectInputStream = new ObjectInputStream(new FileInputStream(file));`

Read object from stream `Object object = objectInputStream.readObject();`

Check if object instanceof GItem, continue, else return `if (!(object instanceof GItem)) return;`

Cast object to GItem `GItem item = (GItem) object;`

Check your item with `Bukkit.getPlayer("Your name").getInventory.addItem(item.getHandle());`