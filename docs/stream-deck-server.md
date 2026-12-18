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

In Stream Deck, open **Preferences > AI** and turn on the **HTTP server**. Deck Director notices within a few seconds. The [Console](console) says whether it's on, and shows **Via server** beside each profile it can now switch.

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

A page with the same name comes first. An arrow or other symbol at the end of a title (`FPL ▸`) can be left out. `page:back` and `page:previous` work across folders and profiles.

## Should I still adopt?

Adopting is still worthwhile for the profiles you switch most. It's quicker, and it works with the server off. Adopted profiles are always switched the usual way, even when the server is on; only their folders need the server.

## Leaving it alone

To have Deck Director ignore the server even when it's on, add `"useServer": false` to `%LOCALAPPDATA%\DeckDirector\config.json` and restart Stream Deck.
