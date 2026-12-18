---
title: Troubleshooting
nav_order: 10
---

# Troubleshooting

## No reply at all

- Open the [Deck Director Console](console). Its status pill says whether Deck Director is answering, and why not.
- Check Stream Deck is running and Deck Director is installed.
- Send `ping` over the other protocol. A reply saying `tcp not listening` or `udp not listening` gives the reason.
- Check the port: `41555`, or whatever `%LOCALAPPDATA%\DeckDirector\config.json` says.

## The port changed in 1.0

Test builds before 1.0 used port 50555. Windows can reserve ports from 49152 upwards at each restart (Hyper-V, WSL and Docker do this), which stopped 50555 working on some PCs. A settings file nobody edited moves to 41555 by itself, but keys and scripts that send to 50555 need changing to 41555.

## "error no connected Stream Deck + XL"

Just after Stream Deck restarts, messages can get this for a few seconds while the deck reconnects.

## "Deck Director doesn't know what that deck is showing yet"

Seen in a Go To Page key's settings when its **Device** is another deck, or as a reply to a message without `profile:`. Deck Director learns what a deck is showing when one of its keys appears there, or when it switches that deck itself. On that deck, show a page with a Deck Director key on it (such as Set Home Page), then reopen the key's settings. Or turn on Stream Deck 8's [server](stream-deck-server), so Deck Director can see what every connected deck is showing.

Before 1.1.2 this was forgotten every time Stream Deck or the PC restarted. Update to the [latest release](https://github.com/chriskent/deck-director-releases/releases/latest) and it's remembered.

If the settings say the deck is showing a profile that isn't adopted, a Smart Profile or a manual pick has moved it to another profile: [adopt](adopting) that one, or go back to an adopted profile.

## "that needs Stream Deck's HTTP server" or "isn't adopted"

The message names a folder, or a profile that isn't adopted. Turn on Stream Deck 8's [server](stream-deck-server), or adopt the profile. If it says the server is *on but not answering*, restart Stream Deck.

## "Stream Deck accepted the switch but isn't showing the page"

Stream Deck said yes but the deck didn't move. Try the message again; if it keeps happening, restart Stream Deck.

## A profile shows as unsupported

The adopt tool says *"… is for a 20G…, which Deck Director doesn't support yet"*, or lists the profile as *unsupported*. The profile was made on a deck Deck Director doesn't recognise. Open the [Deck Director Console](console#each-deck), note the deck's model number, and compare it with [Supported decks](decks#model-numbers).

Before 1.2.3 newer Stream Deck XLs (`20GAT9902`) showed this, and before 1.3.0 the 15-key Stream Deck, Neo and Mini did, so first update to the [latest release](https://github.com/chriskent/deck-director-releases/releases/latest). If your deck is still unsupported, [say so in Discussions](https://github.com/chriskent/deck-director-releases/discussions) with its model number.

## "error unknown page …" or the wrong profile

- The [Deck Director Console](console) shows every deck, what it's showing, and which profiles are adopted.
- Send `list` to see the profiles and pages Deck Director can switch, and what each deck is showing.
- The profile must be [adopted](adopting), or Stream Deck 8's [server](stream-deck-server) turned on.
- Put a Set Home Page key on page 1 of each profile, so Deck Director knows which profile is showing.
- Don't switch to a duplicated copy of an adopted profile: see [Adopting profiles](adopting#dont-duplicate-an-adopted-profile).

## The log

Every message and its reply is logged, in the newest file ending `.0.log`:

```
%APPDATA%\Elgato\StreamDeck\Plugins\uk.co.mxdesign.deckdirector.sdPlugin\logs
```

## Updates

About a minute after Stream Deck starts, and once a day after that, Deck Director asks GitHub whether there's a newer release. Nothing about you or your PC is sent. If there is one, `ping` and the test tool's `list` say so; download it from [Releases](https://github.com/chriskent/deck-director-releases/releases/latest) and double-click to install over the old one. Your adopted profiles and settings are kept.

To turn the check off, add `"updateCheck": false` to `%LOCALAPPDATA%\DeckDirector\config.json`.
