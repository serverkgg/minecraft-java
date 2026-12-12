## What crossplay does

Your server is a Java server. Crossplay lets **Bedrock** players on phone, console and Windows 10/11 join that same server and play with you, with nothing extra to set up.

We install `Geyser` and `Floodgate` for you and keep them updated on every start. All you do is turn on one switch.

> [!note] Crossplay works on Paper, Purpur, Fabric and NeoForge. If your server is Vanilla or Forge, switch the type from the Version tab first.

## Turn it on

In the **Settings** tab, turn on **Let Bedrock players in** and save. The server restarts right away, and the first start takes a moment while the files download.

@[open](panel:settings)

On Fabric we also install **Fabric API** with them, because Geyser and Floodgate refuse to load without it. You'll see it in the Mods tab. Leave it there, and keep it even if you turn crossplay off, because other mods use it too.

If a download fails, your server still starts without crossplay and prints a warning line in the console. We never block a start on a download.

## The address Bedrock players use

Java players join with the address you already know:

@[field](server.address)

Bedrock players use the same IP but the **Bedrock port**. The Bedrock address appears on your server page next to the Java one once crossplay is on. While it's off, or on a Vanilla or Forge server, nothing is listening on that port, so we don't show it. Then, inside the game:

1. Open **Play**, then **Servers**
2. Scroll down and tap **Add Server**
3. Give it any name, then put the IP in **Server Address**
4. Put the Bedrock port in **Port**
5. Join and play

Your server page also shows a **Bedrock (NetherNet)** port while crossplay is on. Players don't type it anywhere: your server sends it to their game, and it connects on its own.

## No Add Server on Xbox, PlayStation or Switch {#consoles}

Xbox, PlayStation and Switch have no in-game list where a player can add a server by its address. Console players join through BedrockConnect, a free open-source project: a DNS setting on the console sends the game's featured servers to a BedrockConnect server, which shows a server list where the player enters your IP and Bedrock port, then moves them to your server.

The DNS addresses the project lists:

- **Xbox** and **Switch**: primary `104.238.130.180`, secondary `8.8.8.8`.
- **PlayStation**: primary `45.55.68.52`, secondary `8.8.8.8`.

1. Turn on crossplay first, so the Bedrock address shows on your server page.
2. Open the console's internet settings and enter the two DNS addresses by hand.
3. Open Minecraft, go to the **Servers** tab, and join one of these featured servers: Mineville, Lifeboat, Enchanted, Galaxite or The Hive.
4. The BedrockConnect server list opens. Add your server's IP and the Bedrock port from your server page there, and join.

On PS5, open **Settings** → **Network** → **Settings** → **Set Up Internet Connection**, then **Advanced Settings** on your connection. On PS4, open **Settings** → **Network** → **Set Up Internet Connection**, pick your connection type, then **Custom**. On both, set **DNS settings** to **Manual**.

> [!note]
> Serverk doesn't run BedrockConnect. The steps and addresses above come from the [project's page](https://github.com/Pugmatt/BedrockConnect), so check there if they change. The project says it has no app on the App Store or Google Play, and any app with its name isn't theirs.

## Don't change the Bedrock port {#port}

We assign your server's ports and open only those. Every start, we write the Bedrock port into `bedrock.port` in Geyser's config (`plugins/Geyser-Spigot/config.yml` on Paper and Purpur, `config/Geyser-Fabric/config.yml` or `config/Geyser-NeoForge/config.yml` on Fabric and NeoForge), so a change you make there is undone at the next start. The port players type is always the one your server page shows.

## Bedrock player names

A Bedrock player's name on your server starts with a **dot**, and spaces become `_`. So a player called `Gamer Tag` joins as `.Gamer_Tag`.

The dot is deliberate: it stops a Bedrock player from taking over a Java player's name.

On Paper and Purpur we turn their name check (`perform-username-validation`) off so the dot gets through. Otherwise, Bedrock players are kicked with "Failed to verify username".

```txt
op .Gamer_Tag
kick .Gamer_Tag
```

## Whitelist your friends

In the **Players** tab, type your friend's name and press Add player. For a Java player, type the name as it is. For a Bedrock player, type the gamertag with a dot in front and its spaces kept, and we convert them.

@[open](panel:players)

> [!warning] A Bedrock player who has never joined can't be added with the plain `whitelist add` command. We run the Floodgate command for you when you add them from the tab.

## RAM

Crossplay runs an extra bridge inside the same server, and each Bedrock player costs more RAM. For a comfortable game, keep it at **2GB or more**. On a 1GB server, expect lag.

> [!note] The player counter on your server page counts Bedrock players once they join, exactly like Java players.

## Check whether joining works

Turning crossplay on doesn't guarantee that Bedrock responds. Watch the console for Geyser's startup line, and if a Bedrock player can't join, check the settings and the console. The versions Geyser supports are listed in its documentation at https://geysermc.org/wiki/geyser/supported-versions/.

Crossplay brings your friends into a Java world. For a native Bedrock world and its add-ons, choose a native Bedrock server.
