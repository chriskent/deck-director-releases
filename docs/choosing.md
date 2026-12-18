---
title: Choosing the deck, profile and page
nav_order: 6
---

# Choosing the deck, profile and page

One message can name all three, in any order, separated by `;`. Leave out what you don't need.

| Message | Switches |
|---|---|
| `page:AVN` | The deck last used, in the profile it's showing |
| `device:Stream Deck + XL; page:AVN` | That deck, in the profile it's showing |
| `profile:C172 AP Panel; page:AVN` | That profile, on the first connected deck of the type it was made for |
| `device:<deck>; profile:<name>; page:AVN` | Exactly that deck and profile |

**device**
: The deck's name as shown in Stream Deck, or its id. Virtual Stream Deck and Stream Deck Mobile count as decks. Name the deck when you have more than one and a message must always go to the same one.

**profile**
: The profile's name as shown in Stream Deck. It must be [adopted](adopting) (or Stream Deck 8's [server](stream-deck-server) turned on) and made for that type of deck. Decks of different types can each have a profile with the same name: the one for the deck you named is used, or for the deck last used if you didn't name one. On one type of deck, keep names different.

**page**
: Anything from [Messages](messages): a name, number, `+1`, `back`, `home` and so on.
  With Stream Deck 8's [server](stream-deck-server) on, also a folder: `page:Taxi/FPL`.

Keys and names aren't case-sensitive. Names can contain spaces and `:` but not `;`.

## How Deck Director knows which profile is showing

With Stream Deck 8's [server](stream-deck-server) on, it asks Stream Deck. The rest of this section is for when it's off.

Stream Deck doesn't tell plugins which profile is on a deck. Deck Director finds out from its own keys: when a Set Home Page or Go To Page key comes into view, it knows that profile is showing. If none has appeared since its last switch, it assumes the profile it switched to last. It remembers both across restarts: Stream Deck reopens each deck where it left off, and the first Deck Director key to appear corrects it if something changed. That's why page 1 of each profile you control should have a Set Home Page key.

## The Deck Director keys

**Set Home Page**
: Put it on R1C1 of page 1. That page becomes the profile's home (`page:home` goes there), and pressing it goes home and restarts the breadcrumb.

**Go To Page**
: A key that switches pages by itself, no other app needed. Its settings:
  - **Device**: leave it as *This deck*, or pick another deck for the key to control.
  - **Profile**: leave it as *This profile* (or *Whatever it's showing* for another deck), or pick a profile to jump into, such as a second profile of panels. Adopted profiles are listed; with Stream Deck 8's [server](stream-deck-server) on, so are the deck's others. `back` then returns to the page you pressed it on.
  - **Page**: the chosen profile's pages, plus next, previous, back, home, first, last or a custom value. With the server on, its folders are listed too.

**Adopt Profile**
: Shows whether the profile it's on is adopted and how many of the 50 adoption slots are in use, and adopts or releases it. You don't need it for profiles switched through Stream Deck 8's server. See [Adopting profiles](adopting#what-the-key-shows).
