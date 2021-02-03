How to make a scoreboard with GedLibrary?

Bukkit has some limit on scoreboard, so GedLibrary is using nms to make scoreboard

You can't create a new scoreboard with code:

`import org.gedstudio.library.bukkit.scoreboard.GScoreBoard`

`new GScoreBoard(String title, String... context)`

because org.gedstudio.library.bukkit.scoreboard.GScoreBoard is a interface not a class

However, GedLibrary has a way to create a new scoreboard easily

You can create a new GSocreBoard with code `GScoreBoard sb = GedLibrary.getInstance().createNewScoreboard(String title, String... context);`

Than you can let the player show scoreboard with code `GScoreBoard#addPlayer(GPlayer player)` or `GPlayer#setScoreboard(GScoreBoard scoreboard)`

But GPlayer is a interface, too. You can get a GPlayer with code `GPlayer player = GedLibrary.getInstance().getPlayer(String name/Player player)`

You can use `GScoreBoard#getPlayers()` to get the players can see this scoreboard