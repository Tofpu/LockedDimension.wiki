# Instructions
## Requirements & Installation

### Requirements
* **Server Version** has to be 1.8.9 and above!
* You have to use **Spigot**, **Paper**, or **other Spigot based forks**. It doesn't work on CraftBukkit.
* The **Java Version** has to be Java 8 or above!


### Server Owners
* **Download** LockedDimension at [Spigot](https://www.spigotmc.org/resources/lockeddimension-1-8-8-1-16-4-have-freedom-over-your-dimensions.84331/).
  * **Drag and Drop** or **Upload** it to the plugins folder and restart the server.
    * Find a folder called **"LockedDimension"** in the plugin folder, click it, and open a file called config.yml

### Developers
* Build it by cloning the code at [GitHub](https://github.com/Tofpu/LockedDimension)
  * Modify it to your needs (optional)
  * Find & Open the folder, Copy the Folder Path, Open CMD, Type `cd (PATH)`, Type `mvn clean install`, and once it finishes. It should be built on the /target folder.

---

## Configration Options

### Settings

* `notify-updates: true`
  * Receive an update notification to OP users once it's live on [Spigot](https://www.spigotmc.org/resources/lockeddimension-1-8-8-1-16-4-have-freedom-over-your-dimensions.84331/).


* `check-errors: false`
  * This is still in development but anyway, it'll notify you in the console if you mistyped something or it cannot be found. (useful for debugging)
---
### Dimensions Options

* `lock: false`
  * If locked, It'll send the player the locked message.  


* `permission: "lockeddimension.world"`
  * It would check if the player contains the permission `lockeddimension.world`. if empty, everyone would be able to use it.



* `succeed-message: "Welcome welcome!"`
  * If the player successfully goes through the dimension, the player would receive the succeed message.
* `succeed-sound: CLICK`
  * `CLICK` will be played if the player successfully goes through the dimension.



* `broadcast-message: "%player_name% has traveled to the nether."`
  * If the player successfully goes through the dimension, everyone would receive a message.  



* `denied-message: "You do not have permission to go to the example_world."`
  * If the player does not have permission, the player would receive the denied message.
* `denied-sound: CLICK`
  * `CLICK` will be played if the player does not have permission.



* `locked-message: "example_world has been locked."`
  * If the dimension is locked, the player would receive the locked message.  

* `locked-sound: CLICK` 
  * `CLICK` will be played If the dimension is locked.