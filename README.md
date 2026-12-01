# SevaSetu X — An AI family member that cares for India's elders

**Innovate India National Hackathon 2026 (DevHarbour) · Round 2 working prototype**
Neetu Singh · individual participant
Tracks: Healthcare & Medical Technology · Artificial Intelligence · Social Impact

> "We did not build another reminder app. We built a family member who never sleeps."

## The problem
India had 149 M people aged 60+ in 2022, and that number is expected to reach 347 M by 2050. About 1 in 4 elders live alone or only with their spouse (India Ageing Report 2023, UNFPA & IIPS). Reminder apps only remind. Nobody checks that the right pill was taken, and nobody tells the family.

## What works in this prototype

| Round 1 promise | Status in Round 2 |
|---|---|
| One family passcode, three views (Elderly, Family, Caretaker) | ✅ Passcode `1947`, four people, each with their own view |
| **AI Care Agent: Sense → Decide → Act** | ✅ Reads missed doses, BP and sugar, Hindi symptoms, stock, family calls and SOS. Scores the day LOW / WATCH / HIGH, explains every point, then acts: emails the family, shares the doctor link and speaks to Dadi in Hindi |
| Gemini risk review | ✅ "Deep review with Gemini" (needs an API key). Gemini can raise the rating but never lower it below the safety rules |
| Hindi voice companion "Seva Didi" | ✅ Web Speech API (hi-IN) for listening and speaking, Devanagari replies, typed fallback and quick phrases |
| Voice → auto SOS ("मुझे चक्कर आ रहा है") | ✅ Detects emergency words, then runs a 10-second cancellable countdown and alerts the family with location |
| Photo pill verification | ✅ Works fully on-device with a colour match against the prescription. Uses Gemini Vision when a key is added. The wrong pill is stopped and the family is alerted instantly |
| Missed-dose detection + proactive email engine | ✅ 60-minute grace period, then an automatic family alert. Also sends appointment reminders 24 h ahead, low-stock refill alerts and SOS mails, all with an audit trail |
| Family Care Score + weekly leaderboard | ✅ +10 on-time dose, +10 call Dadi, +5 walk, +5 vitals log, plus "This week, X cared the most" |
| Caretaker tools | ✅ Medicines given, daily checklist, BP & sugar log, stock with refill, doctor appointments |
| Doctor share link (no login) | ✅ `#doctor`: prescription, 7-day adherence per medicine, vitals, symptoms and upcoming visits |
| Weekly health report | ✅ Adherence, missed doses, BP and sugar averages, top carer and suggestions, with a copy button |
| Live family sync | ✅ Open two tabs (Dadi + Ramesh) and every action updates live (BroadcastChannel + storage). Cloud sync is the next sprint |
| Impact metrics from the deck | ✅ Shown live: dose adherence %, wrong pills caught, family calls per week, minutes from missed dose to family alert |

Tech: one file, HTML5 + CSS + vanilla JavaScript, with no build step and no server. It uses the Web Speech API, Canvas for on-device pill colour analysis, Gemini API (optional) and localStorage + BroadcastChannel.

## Run it
- **Fastest:** double-click `index.html`, or open it in Chrome.
- **Live link for the judges (recommended):** if you're using GitHub Pages, create a public repo, upload `index.html` + `README.md`, then go to Settings → Pages → Deploy from branch `main` / root. If you're using Netlify, drag the folder onto app.netlify.com/drop.
  The mic, camera and Gemini all work on a normal https link.
- Optional: open the Family view, go to **Settings**, and paste a Gemini API key from aistudio.google.com. This turns on pill vision, deep review and free conversation. The key stays in your browser.

## 3-minute demo script (for the video)
1. **Login (15 s):** passcode 1947. Open tab 1 as **Dadi** and tab 2 as **Ramesh** side by side.
2. **Dadi's screen (45 s):** point out the big Hindi text, one action per screen and the next medicine card. Tap **गलत गोली** (wrong pill). The app shows a red "रुकिए!", speaks it, and Ramesh's tab gets the alert instantly. Then tap **सही गोली** (right pill). It shows a green "सही दवाई है" and the pill-box diary fills with a ✓.
3. **Voice (30 s):** tap "बहुत थकान लग रही है". Seva Didi replies in Hindi, and the agent in Ramesh's tab moves to WATCH.
4. **Agent (45 s):** in Ramesh's tab, tap **Load risky day**. The rating goes HIGH and Sense → Decide → Act shows every reason with its points, the emails it wrote, and the Hindi message to Dadi. Open the **Email engine** and **doctor view**.
5. **SOS (30 s):** on Dadi's tab tap SOS. Show the 10-second countdown, then the red banner on Ramesh's tab. Tap "I'm handling it", and Dadi's screen shows "रमेश ने देख लिया है".
6. **Close (15 s):** show the Family Care Score and the weekly report. "149 million elders today, 347 million by 2050."

## Safety & honesty
- The agent never diagnoses. Rules set a safety floor that AI cannot lower.
- All demo people and data are sample data.
- In the prototype, emails open in the user's mail app. Automatic sending (Resend API) comes next.

## Roadmap
Firebase real-time sync across phones · Resend/WhatsApp automatic alerts · fall detection with phone sensors · auto-refill · Tamil, Bengali and Marathi voice · Next.js on Vercel.
