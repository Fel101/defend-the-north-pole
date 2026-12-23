# Defend the North Pole

[![Santa's view of the village as Grinch minions attack](images/share.jpg)](https://fel101.github.io/defend-the-north-pole/)

**Play it now, free, in your browser: <https://fel101.github.io/defend-the-north-pole/>**

You are Santa, and you brought a blaster. The Grinch wants all 20 presents in the Toy Vault. Stop his minions before they carry Christmas off into the forest, and try not to hit the elves. They swear back.

> **Strong language.** The elves are foul-mouthed by default. For a family-friendly version, set **Elf language** to **nice** on the title screen.

## Watch the video

[![Watch on YouTube: I Made a Christmas Shooter Where the Elves Hate You](images/video.jpg)](https://www.youtube.com/watch?v=deu-o91JulE)

A four-minute workplace safety video from the elves' union. The swearing is covered up in the video, but not in the game.

## What's in it

- **Endless waves** of thieves, brawlers and slingers. Thieves can only take presents from the front of the vault, so guard it.
- **A Boss Grinch every third wave**, who brings a blizzard with him.
- **Two weapons and a sleigh**: rapid snowballs, exploding peppermint ornaments, and a sleigh strike you earn by knocking out minions.
- **14 upgrades**, one to pick after each wave. Yes, one of them is yellow snow.
- **A village you can wreck**: windows, lanterns, lampposts, fences, snowmen and signs all break, and get patched up between waves.
- **Four elf voices with opinions**, plus the Grinch and Santa.
- **A radar**, a short intro film, and your best score kept on your own device.

| | |
|---|---|
| ![Minions running off with presents](images/action.jpg) | ![An elf complaining about Santa's aim](images/elf.jpg) |
| ![The Boss Grinch in a blizzard](images/boss.jpg) | ![Choosing an upgrade between waves](images/upgrades.jpg) |

## Controls

| | Keyboard and mouse | Xbox | PlayStation | Touch |
|---|---|---|---|---|
| Move | `W` `A` `S` `D` | Left stick | Left stick | Drag with left thumb |
| Look | Mouse | Right stick | Right stick | Left thumb, sideways |
| Sprint | `Shift` | Click left stick | Click left stick | Push the left thumb further |
| Jump | `Space` | A | ✕ | |
| Fire | Left click | RT | R2 | Automatic when a minion is in the middle |
| Peppermint ornament | Right click | LT | L2 | Ornament button |
| Swap weapon | `1` `2` | Y | △ | |
| Turn around | | | | U-turn button: turns to the nearest minion |
| Sleigh strike | `E` | X | □ | Sleigh button |
| Pause | `Esc` | Menu | Options | Pause button |
| Mute | `M` | | | |

On a phone or tablet, the left thumb does everything: it walks, turns and aims. The menu has settings for two-thumb controls, auto-fire, turning speed and aim help.

Controllers work by cable or Bluetooth. Press any button and the on-screen prompts switch over.

## Running slowly?

If the frame rate is very low, graphics acceleration is probably turned off in your browser. In Chrome, open `chrome://settings/system`, turn on **Use graphics acceleration when available**, and press **Relaunch**. Edge has the same switch at `edge://settings/system`.

The game needs a browser with WebGL 2, which any recent Chrome, Edge, Firefox or Safari has.

## Run your own copy

The whole game is one file, [`index.html`](index.html), with no build step and nothing to install. Download it and open it in a browser. You need to be online, because it loads [Three.js](https://threejs.org/) from the jsDelivr CDN. The village, the characters and the sound effects are all generated in code, and the voice clips are stored inside the page.

There are no accounts, ads or tracking. Your settings and best score stay in your browser.

## The voices

Every line was made with **[Fel's Voice Lab](https://github.com/Fel101/fels-voice-lab)**, a local studio for character voices. The characters were designed from written descriptions and spoken by open models (Qwen3-TTS and VoxCPM2) running on a home PC, and the takes were then checked by ear. The voices are AI-generated text to speech. No real person was recorded or copied.

## Credits and licence

- Game by [Fel101](https://github.com/Fel101), built with [Claude Code](https://claude.com/claude-code).
- 3D by [Three.js](https://github.com/mrdoob/three.js) (MIT licence).
- The code is under the [MIT licence](LICENSE).

This is a free, unofficial fan parody. The Grinch is a character created by Dr. Seuss. This project is not affiliated with, endorsed by or sponsored by Dr. Seuss Enterprises, and the licence above does not cover their characters or names.

Found a bug, or an elf who isn't rude enough? [Open an issue](https://github.com/Fel101/defend-the-north-pole/issues).
