GedLibrary doesn't change the way to load plugin, so your main class just need to extend JavaPlugin class


List of Common Classes:

`GPlayer.class, GItem.class, GedLibrary.class ...`


There is some method maybe you need:

To get GPlayer:

`GedLibrary.getInstance().getGPlayer(String name)` return GPlayer

`GedLibrary.getInstance().getGPlayer(Player bukkitPlayer)` return GPlayer

To get Online Players:

`GedLibrary.getInstance().getOnlinePlayers()` return Collection<GPlayer>

To get Console Sender:

`GedLibrary.getInstance().getConsoleSender()` return GConsoleSender

To create a new anvil inventory:

`GedLibrary.getInstance().createNewAnvil(String title, GPlayer target)` return GAnvil

To create a new boss bar:

`GedLibrary.getInstance().createNewBossBar(String title, GBarColor color, GBarStyle style)` return GBossBar

To create a new scoreboard:

`GedLibrary.getInstance().createNewScoreboard(String title, String... context)` return GScoreBoard

To get a item

`GedLibrary.getInstance().getItem(org.bukkit.inventory.ItemStack itemStack)` return GItem
