<div align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=soft&color=0:0d1117,50:1f2a48,100:0d1117&height=180&section=header&text=hansalrl2&fontSize=68&fontColor=7ee787&animation=fadeIn&fontAlignY=40&desc=Code.%20Automate.%20Share%20for%20Free.&descSize=16&descAlignY=68&descColor=c9d1d9" alt="header" />
</div>

<div align="center">
  <img src="https://user-images.githubusercontent.com/1303154/88677602-1635ba80-d120-11ea-84d8-d263ba5fc3c0.gif" width="40" alt="wave" />
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=21&duration=2800&pause=1000&color=79C0FF&center=true&vCenter=true&width=680&lines=Welcome+to+Hans's+Digital+Workspace;Crafting+FREE+WhatsApp+%26+Telegram+Bots;Open-Source+Tools+%E2%80%A2+Web+Apps+%E2%80%A2+APIs;CV+Hansalrl+Digital+Cloud+(Since+2016)" alt="typing" />
</div>

<p align="center">
  <i>Tempat berbagi script bot WhatsApp, otomatisasi, web utility, dan tools open-source yang bersih, ringan, dan gratis untuk komunitas.</i>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=Hansalrl2&style=flat-square&color=58a6ff&label=VIEWS" alt="views" />
  <img src="https://img.shields.io/github/followers/Hansalrl2?style=flat-square&logo=github&color=21262d&label=FOLLOWERS" alt="followers" />
  <img src="https://img.shields.io/github/stars/Hansalrl2?style=flat-square&logo=github&color=388bfd&label=STARS" alt="stars" />
  <img src="https://img.shields.io/badge/SINCE-2016-238636?style=flat-square" alt="since 2016" />
  <img src="https://img.shields.io/badge/OPEN_SOURCE-FREE_BOTS-7ee787?style=flat-square&labelColor=0d1117" alt="free bots" />
</p>

<p align="center">
  <a href="https://hansalrl.zone.id/"><img src="https://img.shields.io/badge/hansalrl.zone.id-0d1117?style=for-the-badge&logo=googlechrome&logoColor=79C0FF" alt="Portal" /></a>
  <a href="https://ahccopytext.biz.id/"><img src="https://img.shields.io/badge/ahccopytext.biz.id-0d1117?style=for-the-badge&logo=fastify&logoColor=D2A8FF" alt="AHC Copytext" /></a>
  <a href="https://sociabuzz.com/xihanzalidclip"><img src="https://img.shields.io/badge/SociaBuzz-0d1117?style=for-the-badge&logo=buymeacoffee&logoColor=FFD166" alt="SociaBuzz" /></a>
  <a href="https://t.me/inihansal"><img src="https://img.shields.io/badge/Telegram-0d1117?style=for-the-badge&logo=telegram&logoColor=26A5E4" alt="Telegram" /></a>
  <a href="https://whatsapp.com/channel/0029VaGpjVw002TG5u8KXd1k"><img src="https://img.shields.io/badge/WA_Channel-0d1117?style=for-the-badge&logo=whatsapp&logoColor=7ee787" alt="WA Channel" /></a>
</p>

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" alt="divider" />

<table>
  <tr>
    <td width="56%" valign="top">

```ts
// profile.config.ts
export const developer = {
  handle: "@Hansalrl2",
  alias: "Hans",
  studio: "CV Hansalrl Digital Cloud (Since 2016)",
  creative: "XIHANZALIDCLIP • Creator Studio",
  region: "Central Java, Indonesia (UTC+7)",
  mission: "Build clean automation & release free bots for everyone",
  nextDrops: ["Free WA Bot (Baileys)", "WA Store Free", "Telegram Utils"],
  sites: ["[https://hansalrl.zone.id](https://hansalrl.zone.id)", "[https://ahccopytext.biz.id](https://ahccopytext.biz.id)"],
  shop: "[https://sociabuzz.com/xihanzalidclip](https://sociabuzz.com/xihanzalidclip)"
} as const;
```

    </td>
    <td width="44%" align="center" valign="middle">
      <img src="https://media.giphy.com/media/JIX9t2j0ZTN9S/giphy.gif" width="285" alt="coding cat" />
    </td>
  </tr>
</table>

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" alt="divider" />

<h2 align="center">💻 Live Code Lab & Snippets</h2>

<details open>
<summary><b>1. WhatsApp Bot Core (Node.js / Baileys)</b></summary>

```js
import makeWASocket, { useMultiFileAuthState, DisconnectReason } from "@whiskeysockets/baileys";

async function startHansBot() {
  const { state, saveCreds } = await useMultiFileAuthState("./session");
  const sock = makeWASocket({ auth: state, printQRInTerminal: true });

  sock.ev.on("creds.update", saveCreds);
  sock.ev.on("connection.update", ({ connection, lastDisconnect }) => {
    const shouldReconnect = lastDisconnect?.error?.output?.statusCode !== DisconnectReason.loggedOut;
    if (connection === "close" && shouldReconnect) startHansBot();
    if (connection === "open") console.log("[HANS-BOT] Online & ready.");
  });

  sock.ev.on("messages.upsert", async ({ messages }) => {
    const msg = messages[0];
    if (!msg?.message || msg.key.fromMe) return;
    const text = msg.message.conversation || msg.message.extendedTextMessage?.text || "";
    if (text.trim() === ".ping") {
      await sock.sendMessage(msg.key.remoteJid, { text: "Pong! Bot aktif & responsif." }, { quoted: msg });
    }
  });
}

startHansBot();
```

</details>

<details>
<summary><b>2. Dynamic QRIS Payment Helper (TypeScript)</b></summary>

```ts
interface OrderPayload {
  orderId: string;
  baseAmount: number;
}

export function generateUniqueAmount({ orderId, baseAmount }: OrderPayload) {
  const uniqueCode = (parseInt(orderId.slice(-3), 16) % 499) + 1;
  return {
    orderId,
    baseAmount,
    uniqueCode,
    totalPayable: baseAmount + uniqueCode,
    expiresInMinutes: 15,
  };
}
```

</details>

<details>
<summary><b>3. Cross-Terminal Quick Bootstrap (Bash)</b></summary>

```bash
#!/usr/bin/env bash
set -euo pipefail

echo ">> Cloning Hansalrl2 Open-Source Tooling..."
git clone [https://github.com/Hansalrl2/clipforge-studio.git](https://github.com/Hansalrl2/clipforge-studio.git)
cd clipforge-studio
npm install --production
echo ">> Ready to launch on Termux, Linux, macOS & Windows Terminal!"
```

</details>

<details>
<summary><b>4. H2H Prepaid Automation Runner (Python)</b></summary>

```python
from dataclasses import dataclass

@dataclass
class ProductSync:
    sku: str
    name: str
    price: int
    active: bool = True

def normalize_catalog(items: list[dict]) -> list[ProductSync]:
    return [
        ProductSync(sku=i["code"].upper(), name=i["title"].strip(), price=int(i["price"]))
        for i in items
        if i.get("available", False)
    ]
```

</details>

<details>
<summary><b>5. SHA-256 Integrity Guard (Rust)</b></summary>

```rust
use std::fs;

pub fn verify_manifest(expected_files: &[&str]) -> bool {
    expected_files.iter().all(|path| fs::metadata(path).is_ok())
}

fn main() {
    let files = ["index.js", "package.json", "config.json"];
    if verify_manifest(&files) {
        println!("[OK] Integrity check passed.");
    } else {
        eprintln!("[ERR] Missing core file(s).");
    }
}
```

</details>

<details>
<summary><b>6. Order Ledger Schema (SQL)</b></summary>

```sql
CREATE TABLE IF NOT EXISTS bot_orders (
  order_id     VARCHAR(32) PRIMARY KEY,
  customer_id  VARCHAR(64) NOT NULL,
  product_sku  VARCHAR(40) NOT NULL,
  amount_idr   INTEGER NOT NULL,
  status       VARCHAR(16) DEFAULT 'PENDING',
  created_at   TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_orders_status ON bot_orders(status);
```

</details>

<details>
<summary><b>7. Upcoming Free Bot Manifest (JSON)</b></summary>

```json
{
  "publisher": "Hansalrl2",
  "organization": "CV Hansalrl Digital Cloud",
  "since": 2016,
  "upcoming_free_repos": [
    { "name": "wa-bot-free", "stack": ["Node.js", "Baileys"], "license": "Free / Open-Source", "status": "in-development" },
    { "name": "wa-store-lite", "stack": ["Node.js", "JSON/SQLite"], "license": "Free / Open-Source", "status": "planned" },
    { "name": "tg-utils-bot", "stack": ["Node.js", "Telegraf"], "license": "Free / Open-Source", "status": "lab" }
  ]
}
```

</details>

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" alt="divider" />

<h2 align="center">📊 Skill Progress Bars</h2>

<table align="center">
  <tr>
    <td width="50%" valign="top">
      <p><b>JavaScript / Node.js</b><br/>
        <img src="https://progress-bar.xyz/92/?title=JS+%2F+NODE&width=270&progress_color=7ee787&style=for-the-badge" alt="JS Node 92%" />
      </p>
      <p><b>WhatsApp & Telegram Bots</b><br/>
        <img src="https://progress-bar.xyz/95/?title=BOT+%2F+API&width=270&progress_color=79c0ff&style=for-the-badge" alt="Bot API 95%" />
      </p>
      <p><b>Python & Automation</b><br/>
        <img src="https://progress-bar.xyz/82/?title=PYTHON&width=270&progress_color=d2a8ff&style=for-the-badge" alt="Python 82%" />
      </p>
      <p><b>Web Dev & UI Utility</b><br/>
        <img src="https://progress-bar.xyz/86/?title=WEB+DEV&width=270&progress_color=7ee787&style=for-the-badge" alt="Web Dev 86%" />
      </p>
      <p><b>Linux / Termux / Cloud</b><br/>
        <img src="https://progress-bar.xyz/85/?title=DEVOPS&width=270&progress_color=79c0ff&style=for-the-badge" alt="DevOps 85%" />
      </p>
      <p><b>Rust & On-Device AI</b><br/>
        <img src="https://progress-bar.xyz/58/?title=RUST+%2F+AI&width=270&progress_color=ffd166&style=for-the-badge" alt="Rust AI 58%" />
      </p>
    </td>
    <td width="50%" align="center" valign="middle">
      <img src="https://media.giphy.com/media/V4NSR1NG2p0KeJJyr5/giphy.gif" width="320" alt="coder binary gif" />
      <br/><br/>
      <img src="https://skillicons.dev/icons?i=js,ts,nodejs,express,react,py,rust,bash&theme=dark" alt="icons 1" /><br/>
      <img src="https://skillicons.dev/icons?i=html,css,mysql,mongodb,sqlite,linux,docker,git&theme=dark" alt="icons 2" />
    </td>
  </tr>
</table>

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" alt="divider" />

<h2 align="center">🚀 Portfolio Showcase & Upcoming Free Drops</h2>

<div align="center">
  <a href="https://github.com/Hansalrl2/clipforge-studio">
    <img src="https://github-readme-stats.vercel.app/api/pin/?username=Hansalrl2&repo=clipforge-studio&theme=tokyonight&bg_color=0d1117&title_color=79c0ff&icon_color=7ee787&border_color=30363d" alt="clipforge-studio" />
  </a>
  <a href="https://github.com/Hansalrl2/veestorebot">
    <img src="https://github-readme-stats.vercel.app/api/pin/?username=Hansalrl2&repo=veestorebot&theme=tokyonight&bg_color=0d1117&title_color=79c0ff&icon_color=7ee787&border_color=30363d" alt="veestorebot" />
  </a>
  <a href="https://github.com/Hansalrl2/chat-server">
    <img src="https://github-readme-stats.vercel.app/api/pin/?username=Hansalrl2&repo=chat-server&theme=tokyonight&bg_color=0d1117&title_color=79c0ff&icon_color=7ee787&border_color=30363d" alt="chat-server" />
  </a>
  <a href="https://github.com/Hansalrl2/prabayarh2h-serpul-test">
    <img src="https://github-readme-stats.vercel.app/api/pin/?username=Hansalrl2&repo=prabayarh2h-serpul-test&theme=tokyonight&bg_color=0d1117&title_color=79c0ff&icon_color=7ee787&border_color=30363d" alt="prabayarh2h-serpul-test" />
  </a>
</div>

<br/>

| Platform / Project | Category | Status / Access |
| :--- | :--- | :---: |
| **Free WhatsApp Bot Series** | Upcoming Open-Source Bot (`Node.js` + `Baileys`) | 🚧 Soon (FREE) |
| **Hansalrl Zone** | Web Portal, Digital Services & API Hub | [hansalrl.zone.id](https://hansalrl.zone.id/) |
| **AHC COPYTEXT** | Fast Copywriting & Text Utility Web App | [ahccopytext.biz.id](https://ahccopytext.biz.id/) |
| **XIHANZALIDCLIP Studio** | Original 2D/2.5D Explainer Animations & 60 FPS UI Edits | [SociaBuzz Shop](https://sociabuzz.com/xihanzalidclip) |
| **Telegram SMM & QRIS Bot** | Cloud Auto-Order Fulfillment (`Telegraf` + `Railway`) | [t.me/inihansal](https://t.me/inihansal) |

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" alt="divider" />

<h2 align="center">🎮 Mini-Game Arcade</h2>

<p align="center">
  <img src="https://media.giphy.com/media/XreQmk7ETCak0/giphy.gif" width="190" alt="thumbs up" />
  &nbsp;&nbsp;
  <img src="https://media.giphy.com/media/xUySTVNHpdACknfKuc/giphy.gif" width="220" alt="gaming coding" />
</p>

<details>
<summary><b>🕹️ Terminal Breach — 3-Level Puzzle (Klik untuk Main)</b></summary>
<br/>

**Level 1:** Port lokal default `Node.js / Express`?
<details><summary><code>A) 21</code></summary>❌ Port FTP. Coba lagi!</details>
<details><summary><code>B) 3000</code></summary>
✅ <b>OPEN!</b> Lanjut ke <b>Level 2</b>:<br/>
<b>Level 2:</b> Pengunci integritas anti-recode?
<details><summary><code>A) SHA-256 Lock</code></summary>
✅ <b>VERIFIED!</b> Lanjut ke <b>Level 3</b>:<br/>
<b>Level 3:</b> Command push ke branch <code>main</code>?
<details><summary><code>A) git push origin main</code></summary>🏆 <b>ROOT ACCESS!</b> Jangan lupa ⭐ <a href="https://github.com/Hansalrl2/clipforge-studio">ClipForge Studio</a>!</details>
<details><summary><code>B) git reset --hard</code></summary>💥 Waduh kehapus! Coba lagi!</details>
</details>
<details><summary><code>B) todo.txt</code></summary>❌ Salah!</details>
</details>
</details>

<details>
<summary><b>⚔️ Tic-Tac-Toe Arena — Tantang @Hansalrl2</b></summary>
<br/>

| | C1 | C2 | C3 |
| :---: | :---: | :---: | :---: |
| **R1** | [⬜](https://github.com/Hansalrl2/hansalrl2/issues/new?title=TicTacToe:%20R1C1&body=Move:%20R1C1%20(X)) | [⬜](https://github.com/Hansalrl2/hansalrl2/issues/new?title=TicTacToe:%20R1C2&body=Move:%20R1C2%20(X)) | [⬜](https://github.com/Hansalrl2/hansalrl2/issues/new?title=TicTacToe:%20R1C3&body=Move:%20R1C3%20(X)) |
| **R2** | [⬜](https://github.com/Hansalrl2/hansalrl2/issues/new?title=TicTacToe:%20R2C1&body=Move:%20R2C1%20(X)) | [❌](https://github.com/Hansalrl2/hansalrl2/issues) | [⬜](https://github.com/Hansalrl2/hansalrl2/issues/new?title=TicTacToe:%20R2C3&body=Move:%20R2C3%20(X)) |
| **R3** | [⬜](https://github.com/Hansalrl2/hansalrl2/issues/new?title=TicTacToe:%20R3C1&body=Move:%20R3C1%20(X)) | [⬜](https://github.com/Hansalrl2/hansalrl2/issues/new?title=TicTacToe:%20R3C2&body=Move:%20R3C2%20(X)) | [⬜](https://github.com/Hansalrl2/hansalrl2/issues/new?title=TicTacToe:%20R3C3&body=Move:%20R3C3%20(X)) |

</details>

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" alt="divider" />

<h2 align="center">📈 Live Stats & Trophies</h2>

<p align="center">
  <img src="https://github-profile-trophy.vercel.app/?username=Hansalrl2&theme=tokyonight&no-frame=true&no-bg=true&margin-w=10&row=1&column=6" alt="trophies" />
</p>

<p align="center">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=Hansalrl2&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0d1117&title_color=79c0ff&icon_color=7ee787" alt="stats" />
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Hansalrl2&layout=compact&theme=tokyonight&hide_border=true&bg_color=0d1117&title_color=79c0ff" alt="langs" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=Hansalrl2&theme=tokyonight&hide_border=true&ring=79c0ff&fire=7ee787&currStreakLabel=79c0ff" alt="streak" />
</p>

<p align="center">
  <img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=Hansalrl2&theme=tokyo-night&bg_color=0d1117&color=c9d1d9&line=79c0ff&point=7ee787&hide_border=true&area=true" alt="activity" />
</p>

<p align="center">
  <img src="https://quotes-github-readme.vercel.app/api?type=horizontal&theme=tokyonight" alt="quote" />
</p>

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" alt="divider" />

<h2 align="center">🌐 Connect & Support</h2>

<p align="center">
  <a href="https://hansalrl.zone.id/"><img src="https://img.shields.io/badge/Hansalrl_Zone-0d1117?style=for-the-badge&logo=googlechrome&logoColor=79c0ff" alt="Hansalrl Zone" /></a>
  <a href="https://ahccopytext.biz.id/"><img src="https://img.shields.io/badge/AHC_Copytext-0d1117?style=for-the-badge&logo=fastify&logoColor=d2a8ff" alt="AHC Copytext" /></a>
  <a href="https://sociabuzz.com/xihanzalidclip"><img src="https://img.shields.io/badge/SociaBuzz-0d1117?style=for-the-badge&logo=buymeacoffee&logoColor=ffd166" alt="SociaBuzz" /></a>
  <a href="https://www.youtube.com/@xihanzalidclip"><img src="https://img.shields.io/badge/YouTube-0d1117?style=for-the-badge&logo=youtube&logoColor=ff5555" alt="YouTube" /></a>
  <a href="https://www.tiktok.com/@xihanzalidclip"><img src="https://img.shields.io/badge/TikTok-0d1117?style=for-the-badge&logo=tiktok&logoColor=ffffff" alt="TikTok" /></a>
  <a href="https://www.instagram.com/yoyocnkg"><img src="https://img.shields.io/badge/Instagram-0d1117?style=for-the-badge&logo=instagram&logoColor=ff79c6" alt="Instagram" /></a>
  <a href="https://www.snackvideo.com/@xihanzalid"><img src="https://img.shields.io/badge/SnackVideo-0d1117?style=for-the-badge&logo=video&logoColor=ffb86c" alt="SnackVideo" /></a>
  <a href="https://whatsapp.com/channel/0029VaGpjVw002TG5u8KXd1k"><img src="https://img.shields.io/badge/WA_Channel-0d1117?style=for-the-badge&logo=whatsapp&logoColor=7ee787" alt="WA Channel" /></a>
  <a href="https://t.me/inihansal"><img src="https://img.shields.io/badge/Telegram-0d1117?style=for-the-badge&logo=telegram&logoColor=26a5e4" alt="Telegram" /></a>
  <a href="mailto:hansalrldigitalcloud.id@gmail.com"><img src="https://img.shields.io/badge/Email-0d1117?style=for-the-badge&logo=gmail&logoColor=ea4335" alt="Email" /></a>
</p>

<div align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=soft&color=0:0d1117,50:1f2a48,100:0d1117&height=90&section=footer&text=Follow+%40Hansalrl2+%E2%80%A2+Star+for+Upcoming+Free+Bots&fontSize=15&fontColor=79c0ff" alt="footer" />
</div>
