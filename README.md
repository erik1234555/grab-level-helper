# GRAB Level Helper — a Claude skill

A skill that turns **Claude** into a helper for **GRAB** level creators. It explains the in-game editor and the
[GRAB Tools web editor](https://grabvr.tools/editor), answers your questions, and helps you find and fix problems
in **your own** levels.

> **⚠️ BETA / work in progress.** Some things may not work yet or may be out of date. GRAB and the web editor keep
> updating (for example, the Christmas 2026 textures aren't in the web editor yet). Code blocks (GASM) are now covered too!

## ✋ A helper, not a level builder
GRAB moderators said that **using AI to build a whole level for you breaks GRAB's rules**, and GRAB's EULA doesn't allow
training AI on GRAB data without the developer's permission. So this skill is made to **help you build your own levels**:

| ✅ It helps with | ❌ It won't |
|---|---|
| "How do I make a door that opens with a button?" | Build a complete level for you to publish |
| "Why don't my triggers work?" (finds the bug in your level) | Mass-generate levels |
| "How much complexity does this cost?" | Scrape or download other people's levels |
| Tips on your design (gaps, colors, signs, verification) | |
| Small examples of one mechanic to learn from | |

If the GRAB team's rules change, this project will follow them.

## What Claude knows with this skill
- How the in-game editor and grabvr.tools work: menus, the code box, templates, saving
- Every block type, material, shape and flag, with the real JSON names and option numbers
- Complexity limits and costs, the 20 see-through block limit, the 3 overlapping lights limit
- How triggers really work (invisible in-game, sources, objectIDs, "start active"), animations, sounds, lights,
  gravity modes (fling, Monkey Movement), clouds and stars
- What each grabvr.tools tool does and costs (pixel art, 3D models, MIDI, video, text, SVG)
- Design tips from studying official levels and lobbies, plus lessons from real VR playtests
- Facts from the [GRAB Wiki](https://wiki.grab-tools.live)

## Download
**🔒 Not available yet.** We're waiting for permission from the GRAB team before sharing the skill files.
This page shows what the skill does in the meantime. Watch or star the repo to see when it's released!

Once it's out, you'll be able to ask Claude things like *"how do I make a crumbling bridge in GRAB?"* or
*"my GRAB level's music button does nothing, can you check it?"*

## Credits
- **gorillalos_ffgg** (GRAB VR name; Discord: teto knight/Gorillalos_ffgg, @popop1111111): idea, taught Claude, VR playtesting
- **Claude** (Anthropic): research, writing and testing

Built on the tools by **.index / twhlynch** ([grabvr.tools](https://grabvr.tools)) and knowledge from the GRAB Wiki community.
GRAB is made by **SlinDev**. This is a fan-made helper and is not affiliated with SlinDev or GRAB Tools.

## Contributing
Found something wrong or learned something new? Open an issue or pull request, or message gorillalos_ffgg on Discord.
