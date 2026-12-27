<p align="center"><img src="./docs/home/hero.webp" width="100%" alt="A whale swims past the great window of an aquarium hall under the sea, all in pixel art"></p>

<h1 align="center">Make a pixel-art game, even if you can't draw.</h1>

<p align="center">Tell your AI agent what you imagine. It makes the people, pets, places and clothes, ready to put into your game.</p>

<p align="center"><a href="#start-in-three-steps"><b>Start in three steps</b></a> &nbsp;·&nbsp; <a href="#what-it-can-make">What it can make</a> &nbsp;·&nbsp; <a href="./docs/TECHNICAL.md">Technical guide</a> &nbsp;·&nbsp; <a href="./README.zh.md">中文</a></p>

---

<p align="center"><img src="./docs/home/street.webp" width="100%" alt="People stroll along a street of small shops, past a golden statue on the corner"></p>

<p align="center"><b>Build a whole street, and let people live in it.</b><br>They walk, sit down and wave. This street is from the author's own game.</p>

## You say it, you get it

<table>
<tr><td width="50%"><img src="./docs/home/say_tea.webp" width="100%" alt="A girl in a red scarf drinks tea"></td><td><b>“Let this girl sit down and drink a cup of tea.”</b><br><br>One picture, about US$0.03.</td></tr>
<tr><td width="50%"><img src="./docs/home/say_restyle.webp" width="100%" alt="A schoolgirl becomes a neon hacker who walks"></td><td><b>“Turn her into a neon hacker, and let her walk.”</b><br><br>New clothes, new hair, same clean pixels.</td></tr>
<tr><td width="50%"><img src="./docs/home/say_bookbox.webp" width="100%" alt="A small book box in the morning, at sunset and at night"></td><td><b>“A little book box for my street: morning, sunset, night.”</b><br><br>Made by code, free.</td></tr>
</table>

## What it can make

<table>
<tr>
<td width="50%"><img src="./docs/home/characters.webp" width="100%" alt="Three characters walking"><br><b>Characters</b><br>Walk, run, wait, wave, in up to 8 directions.</td>
<td width="50%"><img src="./docs/home/pets.webp" width="100%" alt="A dog, a cat and a piglet walking"><br><b>Pets</b><br>Dogs, cats, piglets, foxes, or your own.</td>
</tr>
<tr>
<td width="50%"><img src="./docs/home/places.webp" width="100%" alt="A water mill from morning to night"><br><b>Places</b><br>Morning, sunset and night, with moving water.</td>
<td width="50%"><img src="./docs/home/things.webp" width="100%" alt="A market corner with a stall, a lamp and a duck"><br><b>Things</b><br>Furniture, stalls, plants, birds and fish.</td>
</tr>
<tr>
<td width="50%"><img src="./docs/home/outfits.webp" width="100%" alt="Three figures change their clothes while walking"><br><b>Outfits</b><br>One body, clothes that change.</td>
<td width="50%"><img src="./docs/home/furniture.webp" width="100%" alt="People on a sofa and chairs"><br><b>People and furniture</b><br>They sit on the chair, not in the air.</td>
</tr>
</table>

## Start in three steps

**1. Install it** in the AI agent you use (Claude Code, Cursor, Codex, Antigravity and others):

```bash
npx skills add cayden970207/nb3-pixel-craft
```

**2. Say what you want.** Copy one of these:

> Use nb3-pixel-character-craft. Make a café barista with a green apron who walks in 8 directions. Tell me the price first.

> Use nb3-pixel-scene-craft. Show me the water mill, then turn it into a fishing village with a bridge.

> Use nb3-pixel-paperdoll-craft. Dress a figure from the samples and let it drink tea.

**3. Put it into your game.** You get picture sheets for [Godot, Unity, Phaser and RPG Maker](./references/engine-import-guide.md).

**What does it cost?** The kit is free. Pictures are painted by Nano Banana 3, at your own account:

| | About |
|---|---|
| A character who walks in 8 directions | US$0.15 |
| One action, such as drinking tea | US$0.03 |
| One new piece of clothing | US$0.05 |
| The sample place, furniture and figures made by code | free |

Your agent has to tell you the price before it orders anything. <a href="./docs/TECHNICAL.md#-installation--安装为-agent-skill">Other ways to install</a>

## In a real game

<p align="center"><img src="./skills/nb3-pixel-paperdoll-craft/samples/in_a_game.gif" width="600" alt="A wardrobe in a game: every tap changes one piece of clothing"></p>

<p align="center">The paper doll in the author's own game: tap a piece, and she wears it. The aquarium and the street at the top of this page are from the same game.<br><i>All three are here to look at. Their art is not part of this repository.</i></p>

## Four skills, one home

| Skill | For |
|---|---|
| [`nb3-pixel-character-craft`](./SKILL.md) | characters, pets, everyday actions |
| [`nb3-pixel-scene-craft`](./skills/nb3-pixel-scene-craft/SKILL.md) | whole places with light, water and ground to walk on |
| [`nb3-pixel-prop-craft`](./skills/nb3-pixel-prop-craft/SKILL.md) | furniture, plants, small animals |
| [`nb3-pixel-paperdoll-craft`](./skills/nb3-pixel-paperdoll-craft/SKILL.md) | clothes that change, [people and furniture](./skills/nb3-pixel-paperdoll-craft/references/figures-and-objects.md) |

Your agent finds the right one by itself. Sizes, commands and all the details are in the [technical guide](./docs/TECHNICAL.md).

*This repository used to be called `nb3-pixel-character-craft`. Old links still work, and nothing you installed has to change.*

## License

Pictures are [CC0](./LICENSE): use them in your game, free, no credit needed. Code and text are MIT. Three pictures are only to look at, all rights reserved: `docs/home/hero.webp`, `docs/home/street.webp` and `skills/nb3-pixel-paperdoll-craft/samples/in_a_game.gif`.
