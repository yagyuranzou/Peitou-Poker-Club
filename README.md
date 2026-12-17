# Peitou Poker ASCII Club (PPAC)

*A little club inside the UNFILTERED world.*  
*UNFILTERED 世界裡的一間小俱樂部。*

Peitou Poker ASCII Club is a browser-based clubhouse experience set within **UNFILTERED**. It brings together a café counter, listening bar, lounge, and Texas Hold’em room in an intimate retro-digital space.

Peitou Poker ASCII Club（PPAC）是 **UNFILTERED** 世界中的一款瀏覽器俱樂部體驗，融合咖啡吧台、聆聽酒吧、休息室與德州撲克室，構成一個親密而復古的數位空間。

PPAC is designed as a place to spend time—not a conventional poker lobby. Visitors can explore, encounter regulars, chat, listen, and join a poker table.

PPAC 的定位是一個可以停留與探索的場所，而非傳統的撲克大廳。訪客可以在俱樂部中閒逛、偶遇常客、聊天、聆聽音樂，或加入牌桌。

> **No real-money gambling.** Chips are virtual and have no monetary value.  
> **不涉及真實金錢賭博。** 遊戲籌碼為虛擬籌碼，不具任何貨幣價值。

## The Club｜俱樂部

The atmosphere blends a long-running Tokyo backstreet café, a listening bar, and an underground poker room. The club is imagined as a world already in motion. Characters inhabit different spaces rather than appearing in a public staff directory. Visitors discover them through encounters, conversation, and play.

俱樂部的氛圍融合東京巷弄裡的老咖啡館、聆聽酒吧與地下撲克室。這是一個持續運作中的世界。角色分散於不同空間，不以公開名冊的形式呈現；訪客透過偶遇、對話與遊戲逐漸認識他們。

### Spaces｜空間

- **The Counter** — café counter, announcements, and casual conversation.  
  **吧台** — 咖啡吧台、公告與日常閒聊。
- **Listening Room** — records, audio equipment, and listening-bar atmosphere.  
  **聆聽室** — 黑膠唱片、音響設備與聆聽酒吧氛圍。
- **The Lounge** — a place to sit, observe, and talk.  
  **休息室** — 坐下休息、觀察與交談的空間。
- **Poker Room** — the Texas Hold’em table.  
  **撲克室** — 德州撲克牌桌。
- **Backroom** — secluded space for special encounters and events.  
  **密室** — 隱蔽的特殊偶遇與事件空間。
- **Smoking Area** — an outdoor corner for brief conversations.  
  **吸菸區** — 俱樂部門外，適合短暫交談的角落。

## Characters｜角色

The club’s regulars belong to **PeiTou**, UNFILTERED’s original seven-member group. Their in-game personalities and poker behaviors are creatively interpreted for the PPAC world.

俱樂部的常客隸屬於 **PeiTou**，這是 UNFILTERED 原創的七人組織。遊戲中的性格與撲克行為，是為 PPAC 世界重新創作與詮釋的設定。

- **Ranzou.Y** — *Kidou / The Chaotic Variable*  
  **Ranzou.Y** — *鬼道／混沌變數*
- **TKSE** — *The Housekeeper*  
  **TKSE** — *掌局者*
- **K-USG** — *The Floating Point*  
  **K-USG** — *浮點*
- **ERIC** — *The Blue Monday*  
  **ERIC** — *憂鬱星期一*
- **Occult** — *The Dream Reader*  
  **Occult** — *夢境讀者*
- **LY#13** — *The Mainstream Outlaw*  
  **LY#13** — *主流叛徒*
- **C** — *The Art Critic*  
  **C** — *藝術評論家*

Additional characters may appear through hidden encounters and special events; they are not presented in a public directory.

其他角色可能透過隱藏偶遇與特殊事件登場，不會以公開人物名冊的方式呈現。

## Texas Hold’em｜德州撲克

The poker experience centers on one visitor playing against club regulars.

遊戲以一位訪客與俱樂部常客進行德州撲克對局為核心。

### Prototype Settings｜原型設定

- Visitor name: `PLAYER 1`  
  訪客名稱：`PLAYER 1`
- Starting stack: `5,000 CHIPS`  
  起始籌碼：`5,000 CHIPS`
- Small blind: `25`  
  小盲注：`25`
- Big blind: `50`  
  大盲注：`50`
- NPC table: currently designed around three opponents  
  NPC 牌桌：目前以三位對手為設計基礎

The intended flow includes Pre-Flop, Flop, Turn, River, and Showdown. Player actions include Fold, Check, Call, Bet, Raise, and All-In.

預定的牌局流程包含 Pre-Flop（翻牌前）、Flop（翻牌）、Turn（轉牌）、River（河牌）與 Showdown（攤牌）。玩家可採取 Fold（棄牌）、Check（過牌）、Call（跟注）、Bet（下注）、Raise（加注）與 All-In（全下）等行動。

The project aims to support standard hand rankings and kicker comparison, rotating dealer and blinds, split pots, and side pots. Poker mechanics and NPC decision-making are still being developed; this is a prototype, not a finished poker engine.

本專案目標包含標準牌型與踢腳牌比較、莊家與盲注輪替、平分底池及邊池處理。撲克規則與 NPC 決策仍在開發中；目前為原型，尚非完整的撲克引擎。

## Run Locally｜在本機執行

For the current prototype:

目前原型可依以下方式執行：

1. Clone or download this repository.  
   複製（Clone）或下載此儲存庫。
2. Open the project's main HTML file in a modern browser.  
   使用現代瀏覽器開啟專案的主要 HTML 檔案。

The entry point and setup may evolve during development. Some interactions and poker rules may not yet work as intended.

隨著開發進行，入口檔案與執行方式可能有所調整。部分互動與撲克規則目前可能尚未如預期運作。

## Project Principles｜專案原則

- A clubhouse world, not a conventional game menu.  
  這是一個俱樂部世界，而非傳統遊戲選單。
- Characters are discovered through interaction, not a staff roster.  
  角色透過互動逐步被認識，而不是透過工作人員名冊介紹。
- Character personalities should influence poker behavior.  
  角色性格應實際影響其撲克行為。
- Virtual chips only; no real-money gambling.  
  僅使用虛擬籌碼，不涉及真實金錢賭博。
- Lightweight browser-native implementation.  
  採用輕量、原生於瀏覽器的實作方式。
- Prioritize functional interactions before decorative expansion.  
  優先確保互動功能，再逐步擴充裝飾與視覺內容。

## Credits｜製作資訊

**Project｜專案：** Peitou Poker ASCII Club (PPAC)  
**World / Parent Brand｜世界觀／母品牌：** UNFILTERED  
**Developer｜開發者：** Ranzou.Y

---

*A little club inside the UNFILTERED world.*  
*UNFILTERED 世界裡的一間小俱樂部。*
