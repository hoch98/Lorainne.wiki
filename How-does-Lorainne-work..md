Here, I'm gonna spill the **BEANS**.

In this section, I'm going to be explaining how I get the name of the player I am dueling before the duel even begins.

Simplified version: Hypixel straight-up sends the client (us) a packet, containing the name of the user we are about to duel. Yep, that's it. We can see this using an OPEN SOURCE Minecraft packet viewer called [Pakkit](https://github.com/Heath123/pakkit). Here is a screenshot of the packet which contains the username of the player.

![](https://i.ibb.co/CsL628q/ss.png)

All these packets are classified with categories, and the one given here is a scoreboard_team packet.

Obviously it isn't as easy as using [Node Minecraft Protocol](https://github.com/PrismarineJS/node-minecraft-protocol). There is a lot of filtering to do, because Hypixel doesn't just send us packets with the ones we are dueling, but also people in lobbies, and even fake bot names. We can filter most of them out by detecting when the user is ingame using the /locraw command provided to us by Hypixel themselves.

After we have found out what the player name is, we can do the stat checking. Previously, Lorainne and literally every other proxy client was using the Hypixel API to get player data directly, but recently, Lorainne has transferred to a new method called ### [web-scraping](https://en.wikipedia.org/wiki/Web_scraping).

I'm pretty sure you know what https://plancke.io is. It's a Hypixel stats checking website made by Plancke, a Hypixel developer. So, what Lorainne does, is take the data from Plancke, instead of the Hypixel API directly. This is a better way because:

1. It is much safer, for example, if Lorainne fucks up, and accidentally gets the data of other players. The API key used to get the data might tip off the moderators that you might be using an exploit, but since we are web scraping plancke, even if it does fuck up. There it is way harder to trace it back to you.
2. It is much more convenient for the user. Instead of having to add an API the first time you use Lorainne, you just don't have to do that anymore.