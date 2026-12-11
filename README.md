<p align="center">
  <img src="screenshots/01-board.jpg" alt="The Wyrdholt notice board with three contracts pinned to it" width="100%">
</p>

<h1 align="center">Silverword</h1>

<p align="center">
  <b>A daily monster hunt where your weapon is a word.</b><br>
  <a href="https://silverword.vercel.app"><b>Play it at silverword.vercel.app</b></a>
</p>

---

Every day a village notice board posts three contracts, easy to hard. Take one, face the beast, and strike with answers to everyday questions like *"Name a fruit."* The twist: **the rarer your answer, the deeper the cut.** An answer most hunters give only grazes the beast. One almost nobody thought of takes its head.

Everyone gets the same board each day, so every answer is measured against everyone else who hunted.

> This repository is a showcase. The game's source code is private.

## A day on the hunt

**Read the board.** The paper tells you the danger: a scrawled scrap is easy work, a merchant's handbill is harder, a noble's sealed decree is deadly.

<img src="screenshots/02-notice.jpg" alt="A contract opened: the decree on the left, reward and strikes on the right" width="100%">

**Fight.** Each strike is a question with a 20-second timer. Answer in time, or the beast strikes first. Easy contracts give 3 strikes, medium 4, hard 5.

<img src="screenshots/06-hunt.jpg" alt="A hunt against the Singing Bruxa: the question on the left, the beast on the right" width="100%">

**Rarer answers cut deeper.** Damage depends on how few of today's hunters gave the same answer:

| Tier | Share of hunters | Bonus damage |
|---|---|---|
| Graze | over 25% | +5 |
| Cut | 10–25% | +15 |
| Slash | 4–10% | +30 |
| Rend | 1–4% | +50 |
| Beheading | under 1% | +75 |

Answers are matched forgivingly, so typos and close spellings still land.

**Come back tomorrow.** Hunting on consecutive days builds a streak that makes every kill pay a little more, with gifts at 7, 30 and 100 days.

<img src="screenshots/07-streak.jpg" alt="The 'days on the hunt' streak screen with a burning ember and the week's days lit" width="100%">

## Beyond the board

<table>
  <tr>
    <td width="50%"><img src="screenshots/03-map.jpg" alt="The painted valley map with signposts to each place"></td>
    <td width="50%"><img src="screenshots/05-forge.jpg" alt="Holt's Forge: the sword leaning on the wall beside the sharpen and runes menu"></td>
  </tr>
  <tr>
    <td><b>The valley.</b> A painted map of the places around Wyrdholt. More open as you level up.</td>
    <td><b>Holt's Forge.</b> Sharpen your sword through ten ranks, or carve a rune that bites harder into one kind of beast.</td>
  </tr>
  <tr>
    <td><img src="screenshots/04-tavern.jpg" alt="The Drowned Lantern tavern menu"></td>
    <td><img src="screenshots/00-how-to.jpg" alt="The how to hunt guide"></td>
  </tr>
  <tr>
    <td><b>The Drowned Lantern.</b> Buy supplies for the hunt, take a harder night contract, or play Hunters' Wager, a daily guessing game.</td>
    <td><b>One page of rules.</b> Everything a new hunter needs before the first strike.</td>
  </tr>
</table>

## On a phone

<p>
  <img src="screenshots/08-phone-board.jpg" alt="The board on a phone" width="32%">
  <img src="screenshots/09-phone-forge.jpg" alt="The forge on a phone" width="32%">
</p>

The whole game works on phones, with layouts made for small screens rather than shrunk down.

## What's inside

- **Daily, shared board.** The same contracts and questions for everyone each day, with a new board at midnight UTC.
- **Answer matching** that tolerates typos, swapped letters and alternative spellings.
- **Live rarity scoring.** Each answer is scored against everything hunters have answered for that question.
- **Progression:** crowns, XP and levels, profile borders, a forge with sword ranks and runes, items, and daily streaks.
- **Guest play with no sign-up,** plus Google sign-in that keeps a guest's progress.
- **Original art, music and sound,** with scenes, sound effects and animations made for the game.

## Built with

- [Next.js](https://nextjs.org) and React, in TypeScript
- PostgreSQL on [Neon](https://neon.tech), with Kysely
- [Better Auth](https://better-auth.com) for guest and Google accounts
- Hosted on [Vercel](https://vercel.com)

## Credits

Music and sound sources are CC0 (public domain), from [OpenGameArt](https://opengameart.org) and [Freesound](https://freesound.org).

## Disclaimer

Silverword is an unofficial, non-commercial fan game. It is not affiliated with or endorsed by CD PROJEKT RED or Andrzej Sapkowski. All art in the game is original.

© Iliya. All rights reserved.
