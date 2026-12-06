# Campus Unleashed Hackathon: Team 1

Our work for the **Campus Unleashed** hackathon at NHL Stenden (theme *"Student Life, Fixed"*).
The repository has two parts:

| Part | Folder | What it is |
|---|---|---|
| 🦋 **Project** | [`Project_solution/`](Project_solution/) | **Mothlight**, our browser extension (Chrome + Firefox) |
| 🚩 **Hacking challenges** | [`Team 1/Challenges/TW-4ZWW/`](Team%201/Challenges/TW-4ZWW/) | 20 CTF challenges with our solve scripts |

The event briefs (PDF leaflets) are in [`Team 1/Project/`](Team%201/Project/) and [`Team 1/Challenges/`](Team%201/Challenges/).

---

## 🦋 Mothlight: the project

**See the real cost of your time online and your AI use: in minutes, and in the energy, carbon and water behind it.**

- ⏱️ **Active time per website.** Only the focused tab counts, and counting stops when you're idle or the screen is locked.
- ☕ **Break reminders** after 1 h of active screen time (you can change this).
- 🤖 **AI use detection** for ChatGPT, Claude, Gemini, Perplexity, DeepSeek, Grok and more. It counts prompts and never reads them.
- 🌍 **Footprint** in Wh, g CO₂e and mL of water, based on published figures per service ([sources](Project_solution/docs/SOURCES.md)).
- 📊 **Popup and full dashboard** with trends, a daily "receipt", focus sessions, goals and streaks.
- 🔒 **100% local.** No account, no server and zero network requests.

### Quick start
```bash
cd Project_solution
npm install
npm run build      # → dist/chrome and dist/firefox
npm test           # headless tests of the background + content scripts
```
- **Chrome:** open `chrome://extensions`, turn on Developer mode, click **Load unpacked** and pick `dist/chrome`.
- **Firefox:** open `about:debugging#/runtime/this-firefox`, click **Load Temporary Add-on** and pick `dist/firefox/manifest.json`.

👉 Full documentation (features, permissions, architecture, limitations, AI declaration): **[Project_solution/README.md](Project_solution/README.md)**

**Tech:** TypeScript, esbuild, Manifest V3 (service worker on Chrome, event page on Firefox), plus tests with jsdom and a simulated browser.

---

## 🚩 Hacking challenges (team code `TW-4ZWW`)

There are 20 challenges, from Easy to Boss. Each folder has a `challenge.txt` with the task, the challenge files, and our solution (`script.py`, `solution.py`, `solution.sql` or `solution.txt`).

| # | Challenge | Category | Level | Pts |
|---|---|---|---|---|
| 01 | Needle in a Haystack | Misc | Easy | 100 |
| 02 | Layers | Encoding | Easy | 100 |
| 03 | View Source | Web | Easy | 100 |
| 04 | Photo Secret | Forensics | Easy | 100 |
| 05 | Wrong Extension | Forensics | Easy | 100 |
| 06 | Office Secrets | Forensics | Easy | 100 |
| 07 | Admin Panel | Web | Medium | 150 |
| 08 | Heavy Photo | Forensics | Medium | 150 |
| 09 | Sensor Log | Data | Medium | 150 |
| 10 | Old Database | Data | Medium | 150 |
| 11 | Suspicious Mail | Forensics | Medium | 150 |
| 12 | Network Capture | Network | Medium | 150 |
| 13 | Broken QR | Misc | Medium | 150 |
| 14 | Sound Picture | Forensics | Medium | 150 |
| 15 | Vault Program | Reversing | Hard | 250 |
| 16 | Repeating Key | Crypto | Hard | 250 |
| 17 | Deleted Branch | Forensics | Hard | 250 |
| 18 | Lazy Randomness | Crypto | Very hard | 300 |
| 19 | Russian Doll | Forensics | Very hard | 300 |
| 20 | Tiny Machine | Reversing | Boss | 400 |

- Flags look like `TW{...}`. Check them offline with `flag_checker.html`.
- Final answers go in `answers.txt`, one line per challenge.
- Organiser instructions: [`README.txt`](Team%201/Challenges/TW-4ZWW/README.txt)

Run a solve script from inside its folder, e.g.:
```bash
cd "Team 1/Challenges/TW-4ZWW/01_needle_in_a_haystack"
python3 script.py
```

---

## Repository layout
```
.
├── README.md                  ← you are here
├── Project_solution/          Mothlight browser extension (source, build, tests, docs)
└── Team 1/
    ├── Project/               project brief (PDF)
    └── Challenges/
        ├── Hacking Challenges Leaflet.pdf
        └── TW-4ZWW/           20 CTF challenges + solutions, flag checker, answers
```

## AI use
AI tools were allowed at this event. For the project, see the
[AI declaration](Project_solution/README.md#ai-declaration).
