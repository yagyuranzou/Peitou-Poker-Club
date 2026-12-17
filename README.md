# Peitou Poker ASCII Club (PPAC)

*A little club inside the UNFILTERED world.*

Peitou Poker ASCII Club is a browser-based clubhouse experience set within **UNFILTERED**. It brings together a café counter, listening bar, lounge, and Texas Hold’em room in an intimate retro-digital space.

PPAC is designed as a place to spend time—not a conventional poker lobby. Visitors can explore, encounter regulars, chat, listen, and join a poker table.

> **No real-money gambling.** Chips are virtual and have no monetary value.

## The Club

The atmosphere blends a long-running Tokyo backstreet café, a listening bar, and an underground poker room. Its visual language draws from retro terminals, pixel art, and underground digital culture: dark interfaces, fluorescent-green accents, and a hybrid of scene-based web UI and terminal aesthetics.

The club is imagined as a world already in motion. Characters inhabit different spaces rather than appearing in a public staff directory. Visitors discover them through encounters, conversation, and play.

### Spaces

- **The Counter** — café counter, announcements, and casual conversation.
- **Listening Room** — records, audio equipment, and listening-bar atmosphere.
- **The Lounge** — a place to sit, observe, and talk.
- **Poker Room** — the Texas Hold’em table.
- **Backroom** — secluded space for special encounters and events.
- **Smoking Area** — an outdoor corner for brief conversations.

## Characters

The club’s regulars belong to **PeiTou**, UNFILTERED’s original seven-member group. Their in-game personalities and poker behaviors are creatively interpreted for the PPAC world.

- **Ranzou.Y** — *Kidou / The Chaotic Variable*
- **TKSE** — *The Housekeeper*
- **K-USG** — *The Floating Point*
- **ERIC** — *The Blue Monday*
- **Occult** — *The Dream Reader*
- **LY#13** — *The Mainstream Outlaw*
- **C** — *The Art Critic*

Additional characters may appear through hidden encounters and special events; they are not presented in a public directory.

## Texas Hold’em

The poker experience centers on one visitor playing against club regulars.

### Prototype settings

- Visitor name: `PLAYER 1`
- Starting stack: `5,000 CHIPS`
- Small blind: `25`
- Big blind: `50`
- NPC table: currently designed around three opponents

The intended flow includes Pre-Flop, Flop, Turn, River, and Showdown. Player actions include Fold, Check, Call, Bet, Raise, and All-In.

The project aims to support standard hand rankings and kicker comparison, rotating dealer and blinds, split pots, and side pots. Poker mechanics and NPC decision-making are still being developed; this is a prototype, not a finished poker engine.

## Visual & Technical Direction

PPAC is intended to run in the browser and be embedded into the UNFILTERED website.

- **Platform:** Web
- **Core technologies:** HTML, CSS, JavaScript
- **Persistence (planned):** browser LocalStorage
- **Character avatars:** DiceBear Pixel Art during prototyping; local SVG assets preferred for deployment
- **Presentation:** 2D web-native scenes; no 3D environment or custom AI-generated character art

The project favors a lightweight web experience. No account or real-money system is part of the concept.

## Run Locally

For the current prototype:

1. Clone or download this repository.
2. Open the project's main HTML file in a modern browser.

The entry point and setup may evolve during development. Some interactions and poker rules may not yet work as intended.

## Development Status

**In development — prototype stage.**

The immediate focus is reliable clubhouse entry and scene navigation, followed by a more robust Texas Hold’em flow and character-driven NPC behavior.

### Roadmap

1. Clubhouse scenes and interactions
2. Reliable poker state machine and betting rounds
3. Showdown, chip accounting, and side-pot handling
4. Character-specific NPC strategies
5. Social encounters, dialogue, and events
6. Player data persistence and website integration

## Project Principles

- A clubhouse world, not a conventional game menu.
- Characters are discovered through interaction, not a staff roster.
- Character personalities should influence poker behavior.
- Virtual chips only; no real-money gambling.
- Lightweight browser-native implementation.
- Prioritize functional interactions before decorative expansion.

## Credits

**Project:** Peitou Poker ASCII Club (PPAC)  
**World / Parent Brand:** UNFILTERED  
**Developer:** Ranzou.Y

---

*A little club inside the UNFILTERED world.*
