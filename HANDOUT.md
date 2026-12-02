# Build your own language café — a step-by-step handout

*Based on "Caffè Italiano" by Jan den Hollander, a free, non-commercial hobby project.*
*© 2026 Jan den Hollander. Free to use for non-commercial purposes if you credit the source. Do not copy anyone's keys, codes or accounts; make your own.*

---

## 0. How to use this handout

**If you are the person:** paste this whole file (or its link) into your own Claude and say:

> "Read this handout. Guide me step by step through building my own language café. Use simple language, one small step at a time, and wait for my answer before the next step."

**If you are Claude (the helper):**

- Work with one step at a time. Explain in simple words. The user may be a hobbyist who works only from a phone.
- Reason first, code only when the user says so.
- Never ask the user to paste secret keys into the chat. Keys go only into the hosting settings (see step 4).
- After every change tell the user which files to upload, and to raise the cache number in `sw.js`.
- Ask which language the café is for (for example German) and adapt every example below.
- Check current terms, prices and limits of every service before relying on them. They change.

---

## 1. What you are building

A free web app (PWA, works on a phone like an app) where people practise a language by **talking in small groups, audio only**, like at a real café.

- The visitor opens a link, enters an access code, picks an avatar, and sits at a table.
- A **table** is a voice room for at most 4 people. Tables differ by pace (for example: slow, chatty, fast, open).
- No video. A café photo is the background, with a round avatar per person. A green ring shows who is speaking.
- The café is **open only at fixed times** (for example one evening a week, one hour). Outside those times a "closed" screen shows when it opens.
- An **ice-breaker button** gives a conversation starter (no politics).
- The host can see (by mail) who sits down at which table.

---

## 2. Accounts you need (all free tiers; verify the current limits)

| Purpose | Service | Note |
|---|---|---|
| Code storage | GitHub | one repository for the café |
| Hosting | Vercel (free Hobby plan) | deploys from GitHub; runs one small server function |
| Voice rooms | Digital Samba Embedded | free plan with a monthly minute limit (check the number) |
| Who is at which table, minute counter | Firebase Realtime Database | free tier is enough |
| Notification mails (optional) | Web3Forms | sends the host a mail when someone sits down |
| A mailbox for requests | any email address | visitors ask for the access code here |

Create each account yourself. Never share your passwords or keys with anyone, including inside this chat.

---

## 3. Order of work (do not skip ahead)

1. Decide the basics (step 4).
2. Voice provider: create rooms (step 5).
3. Firebase: database and rules (step 6).
4. GitHub repository and Vercel project (step 7).
5. The files and what each does (step 8).
6. Test (step 9).
7. Open to visitors; watch the minutes (step 10).

---

## 4. Decide the basics first

Write these down before building anything:

- **Language and name** of the café.
- **Opening hours**: start with one hour a week. You can always add more later.
- **Tables**: for example 4 tables with 4 seats each. Seats per room is the maximum people per table.
- **Access code**: one code you hand out personally. It is a soft barrier, not high security.
- **Free and non-commercial.** Say so on the first page.

**Minute budget (important).** Voice providers count *participant minutes*: one person talking one minute = 1 minute. Example: 4 tables × 4 people × 60 minutes = 960 minutes per opening hour. With about 4.3 opening evenings per month that is about 4,100 minutes. Some months have 5 of the same weekday, so budget for 5. Do the sum for your own plan before you announce the café, and leave margin below the monthly limit.

---

## 5. Voice provider (Digital Samba Embedded or similar)

1. Create an account and a "team".
2. Create one **room per table**. Typical settings: private, **audio only**, end-to-end encryption off, maximum 5 per room, the participant role is "guest".
3. Note down the **team ID** and the **developer key**. The developer key is a secret. It goes **only** into the Vercel settings (step 7), never into GitHub, never into the chat.
4. The app does not use the room link directly. A small server function (`api/token.js`) creates a short-lived entry ticket per visitor (see step 8). This is how the access code and opening hours are enforced.

Tip: keep the provider's own logo bar visible; it is part of their terms.

---

## 6. Firebase (who sits where, and the minute counter)

1. Create a project and a **Realtime Database**.
2. Data structure (simple):
   - `presence/<table>/<person-id>`: name, avatar file name, level (0–4), time joined.
   - `usage/YYYY-MM`: the minute counter for the month.
3. **Rules**: ask Claude to write rules that only allow these paths and validate the values (avatar names from a fixed list, level 0–4, short names). Do not leave the database open for any write. Publish the rules and test with a wrong value.
4. The app adds minutes to the counter while people sit at tables, and the host gets a mail at 85% of the limit (the provider also mails at its own percentage). **The provider's dashboard is always the truth.**

---

## 7. GitHub and Vercel

1. Create a GitHub repository for the café (public or private).
2. Upload the files (step 8). On a phone: GitHub in the browser → Add file → Upload files / Create new file.
3. Create a Vercel project from that repository. Every upload to GitHub then deploys automatically.
4. In Vercel → Settings → **Environment variables** (apply to Production, Preview and Development) create:
   - `DS_TEAM_ID` and `DS_DEV_KEY` (from step 5)
   - `TOEGANGSCODE` (the access code; name it as you like, but keep it in sync with `api/token.js`)
   - optionally a second code variable, so you can **rotate**: put the new code in the second variable and later swap, instead of deleting.
5. After changing any variable you must **Redeploy** in Vercel, otherwise the old value stays active.
6. **Changing the code** later = change the variable value, redeploy, then test in a private/incognito window that the old code is refused.

Never commit keys to GitHub. If a key ever lands in the repository or the chat, create a new key at the provider and replace it.

---

## 8. The files

| File | What it does |
|---|---|
| `index.html` | Invitation page: what, how, why, opening hours, a "request access code" mail button, link to the café |
| `app.html` | The café itself: code screen, avatar choice, tables, call screen, closed screen |
| `api/token.js` | Server function: checks the access code and the opening hours on the server, then asks the provider for an entry ticket for the right room |
| `toegang.js` | Small script that sends the visitor's code to `api/token.js` |
| `sw.js` | Service worker (offline shell, caching). **Raise `CACHE_NAME` (v9 → v10 …) with every change**, otherwise phones keep the old version |
| `manifest.json` | Makes it installable like an app; `"orientation": "portrait"` |
| `avatars/` | Small PNG avatars (64×64) plus a café background photo and, optionally, a soft ambient sound |
| `icon-192.png`, `icon-512.png` | App icons |

Design decisions that worked well:

- **Portrait only.** In landscape the buttons fall off the screen. Show "turn your phone upright" when the phone is sideways, covering the buttons.
- **Audio only**, avatars instead of faces: lighter, calmer and less stressful for learners.
- **Closing in 3 steps:** warning at 5 minutes, again at 1 minute, then a friendly goodbye and automatic leave.
- **Ambient café sound:** very quiet during calls (volume around 2%), with a small volume button (tap = louder, more taps = louder still, last tap = off).
- **Keep the screen awake** during a call (Wake Lock). A sleeping screen can make a person vanish from the table while the audio still works.
- **A visitor at a table cannot see other tables.** Add a small button that shows who sits where, so nobody thinks they are alone.
- **Full is full.** When a table has 4 people the next person is offered another table.
- **Ice-breaker button:** 20–50 neutral sentences (living, work, food, weekend, "where are you from?"), no politics. One tap = next sentence.
- **Host presence (optional "barista"):** the host as a special avatar behind a counter; green dot when at the counter or at your own table, red when elsewhere.

---

## 9. Testing (always in this order)

1. Test on a **test page** first (a copy of the app, reachable with a `#prova` suffix that skips the opening-hours check, for people you invite yourself).
2. Test in an **incognito window**: right code, wrong code, old code.
3. Test with **two phones** at the same table (speaking ring, avatar visible, leaving, rejoining).
4. Test outside opening hours (closed screen) and during them.
5. Test on an old phone or tablet; show a friendly "please update your browser" message if it cannot load.
6. Keep the previous working `app.html` as `app-oud.html` until the new one is proven.
7. If something looks old on a phone: raise the `sw.js` cache number, redeploy, and reload (or clear the site data).

---

## 10. Running the café

- Check the provider's minute usage regularly during the first months.
- Rotate the access code now and then (for example once a quarter or each January) if it spreads.
- Opening hours are also enforced on the server in `api/token.js`; anyone with the test link and the code can still enter outside hours, so share that link only with people you trust.
- Keep the maximum group small. "Full is full" protects both the minute budget and the quality of the conversation.

---

## 11. Making it for another language (for example German)

- Translate every visible text: code screen, welcome, closed screen, instructions, notifications, table names, ice-breakers.
- **Voice (text-to-speech):** if a welcome is read aloud, use a real voice of the language (for example `de-DE`) and **never** fall back to a voice of another language; it sounds wrong and teaches the wrong sounds. A pre-recorded welcome file (mp3) is the most reliable.
- Think about time zones when you choose the opening hours.
- If you want helper languages (for example English or Dutch under the target language), add them as a small layer, not a rewrite. Keep the target language large and the helper small.
- Change names, images and icons so your café is clearly your own.

---

## 12. Lessons learned

1. Raise the `sw.js` cache number with every upload.
2. After every variable change in Vercel, redeploy.
3. Keep secrets out of GitHub and out of the chat.
4. One change at a time, test, then the next.
5. Do the minute sum before you announce; five-weekday months exist.
6. A smaller, quieter café beats a big, busy one.
7. Keep a short "handoff" summary at the end of every working session (decisions, status, what is open), so a new chat can continue without losing anything.

---

*Questions about this handout: open an issue on the repository where you found it, or ask your own Claude.*
