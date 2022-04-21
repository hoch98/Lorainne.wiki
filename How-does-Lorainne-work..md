Here, I'm gonna spill the **BEANS**.

In this section, I'm going to be explaining how I get the name of the player I am dueling before the duel even begins.

Simplified version: Hypixel straight-up sends the client (us) a packet, containing the name of the user we are about to duel. Yep, that's it. We can see this using an OPEN SOURCE Minecraft packet viewer called [Pakkit](https://github.com/Heath123/pakkit). Here is a screenshot of the packet which contains the username of the player.

![](https://i.ibb.co/CsL628q/ss.png)

All these packets are classified with categories, and the one given here is a scoreboard_team packet.

Obviously it isn't as easy as using [Node Minecraft Protocol](https://github.com/PrismarineJS/node-minecraft-protocol). There is a lot of filtering to do, because Hypixel doesn't just send us packets with the ones we are dueling, but also people in lobbies, and even fake bot names. We can filter most of them out by detecting when the user is ingame using the /locraw command provided to us by Hypixel themselves.