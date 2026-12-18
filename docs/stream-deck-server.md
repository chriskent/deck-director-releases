---
title: Without adopting (Stream Deck 8)
nav_order: 7.5
---

# Without adopting (Stream Deck 8)

Stream Deck 8 has a small server of its own. With it on, Deck Director 1.5 can also:

- switch **any profile** on a connected deck, without [adopting](adopting) it
- open **folders**, which a message couldn't do before
- see **exactly what each deck is showing**, with no Deck Director key on the page

It's optional. With it off, or on Stream Deck 7, Deck Director works as it always has with adopted profiles.

## Turning it on

You need **Stream Deck 8** or later and **Deck Director 1.5.0** or later.

1. In Stream Deck, open **Preferences** and choose the **AI** tab.
2. Under **Server**, turn on **HTTP server**. Leave the port as it is. You don't need to connect any of the AI apps, or turn on MCP Deck.

   ![Stream Deck's Preferences, AI tab, with HTTP server turned on](assets/stream-deck-http-server.png)

3. Open the [Deck Director Console](console). Within about 15 seconds its second badge says **Stream Deck server running**:

   ![The Console's badges: Deck Director answering, and Stream Deck server running on port 29001](assets/console-status.png)

Each profile that isn't adopted now shows **Via server**, and can be switched:

![A deck in the Console: two adopted profiles, and one that isn't adopted, marked Via server](assets/console-deck.png)

Deck Director only reads this setting. It never turns the server on or off.

{: .note }
> **Before you turn it on:** the server has no password, so any program on this PC can use it to change your profiles while it's on. Deck Director only asks it which decks there are and what they're showing, and tells it to switch. Starting a connection also sends Elgato one fixed sentence saying what the connection is for, with nothing about you or your profiles.

## Opening a folder

Use the folder key's title as the page:

| Message | Opens |
|---|---|
| `profile:My C172; page:Taxi` | The folder called Taxi |
| `profile:My C172; page:Taxi/FPL` | The folder FPL inside Taxi |
| `page:FPL` | FPL inside the folder showing now, when several folders have one |

The Console's [message builder](console#opening-a-folder) can write and try these for you:

![A message that opens the folder FPL inside the folder Taxi, and Deck Director's reply](assets/console-folder.png)

A page with the same name comes first. An arrow or other symbol at the end of a title (`FPL ▸`) can be left out. `page:back` and `page:previous` work across folders and profiles.

## Should I still adopt?

| | Adopted | Via the server |
|---|---|---|
| Stream Deck version | 7.1 or later | 8 or later, with the server on |
| Setting up | A switch per profile; Stream Deck restarts | One switch in Stream Deck, for every profile |
| How many | Up to 50 | Any number |
| Profiles belonging to other plugins | No | Yes |
| Folders | No | Yes, in adopted profiles too |
| Speed, measured on a Stream Deck + XL | About 0.03 seconds | About 0.1 to 0.15 seconds |

You can use both. Adopting is still worthwhile for the profiles you switch most: it's quicker, and it works with the server off. Adopted profiles are always switched the usual way, even when the server is on; only their folders need the server.

## Leaving it alone

To have Deck Director ignore the server even when it's on, add `"useServer": false` to `%LOCALAPPDATA%\DeckDirector\config.json` and restart Stream Deck.
