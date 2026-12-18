# Our Calendar — a private family calendar for two

One self-contained HTML file. No build step. No account. No cost.

Open `index.html` in a phone browser. That is the whole app.

## What it does

- One shared calendar for Mike and Michelle. Month view (Sunday to Saturday), the day's list under it, one colour per person.
- Tap **+ Add** to add an event. Before saving, choose **what others see**:
  - **Full details** — invited people see the title and place.
  - **Busy only** — invited people see only “Busy” and the time. No title or place is saved at all.
  - **Private** — only the two of you see it. It is never put in a shared link.
- The passcode opens the family view on the phone. Each person picks their own name when they unlock, so a busy-only event shows only “Busy” to the other spouse too.
- **People and invites** (the two-people icon):
  - Invite someone. The app makes a link for them. Send it by text or any chat app.
  - A guest opens the link. They see full-detail events and “Busy” blocks. They never see private events, and the link holds no titles or places for busy-only events.
  - A guest taps **+ Busy time** to add when they are busy. There is no title box, so they cannot share what they are doing by mistake.
  - The guest taps **Send my busy times** and sends the reply link back. Open that link (or paste it under People and invites) on the family phone to add their busy times with one tap.
  - People who were not invited get no link, so they see nothing.
- **Settings** (gear): family name, change passcode, switch who is using the phone, export and import a backup file, lock, erase.

## Live sync between Mike's phone and Michelle's phone

- The calendar starts in **local mode** with the line “Live: not connected”. Nothing goes to the internet. Links and backups still work.
- Tap **Connect** next to that line and type a family passcode (4 to 8 digits). The first phone sets the passcode in the shared row. The other phone taps **Connect** and types the same passcode once.
- The phone remembers the passcode. After that it shows “Live: connected”.
- When connected, saving, editing or deleting an event sends the whole events list to the shared row. Each phone checks the row on load and every 30 seconds, and redraws when it changed. A failed save shows a message and is retried.
- **Stop live** stops sync on that phone. Events stay on the phone. The shared row is not deleted.
- The shared row is `family-calendar` in the `workshop_ledger` table of the Supabase project. It holds the passcode hash, the events list and the time of the last change. No other rows are touched.
- The last save wins if both phones save at the same moment.

## Privacy

- In local mode all events stay in this browser on this phone.
- In live mode the whole events list, including private events and busy-only titles, is stored in the shared row. It is sent over HTTPS to the Supabase project. The page uses only the publishable client key. The page has no analytics and no external fonts or scripts.
- Invite links carry the data inside the link itself (after the `#`). That data is only the guest view: full events, and time-only blocks for busy-only events and guest busy times. Private events are left out. Guest links never use the live row.
- The page asks search engines not to index it and sends no referrer.
- Limits you should know:
  - The passcode and the per-person choice are a lock on the screen, not encryption. Anyone with the phone unlocked can open the browser storage.
  - The live passcode is a simple check for family use, not strong security. Anyone with the public page key who finds the row can read the events list.
  - A link works for anyone who has it. It is a snapshot: it shows the calendar as it was when the link was made. Make a fresh link after changing what you want a guest to see. An old link cannot show new events, but it cannot be taken back either.
  - The file is public code. There is no family data in it.

## Try it on your phone

1. Open the live link: https://michaellearns30-ship-it.github.io/family-calendar/
2. Add it to your home screen (Chrome menu → Add to Home screen).
3. On Mike's phone: type a family name, pick who you are, choose a passcode. Add events. Tap **Connect** and choose a family passcode (the one you both will use for live sync).
4. On Michelle's phone: open the same link, set up the calendar with the same family name, pick Michelle, and choose a passcode. Tap **Connect** and type the same family passcode. The events appear.
5. Make a change on one phone. Refresh the other phone, or wait up to 30 seconds.
6. Tap the people icon → invite a friend → copy the link → open it on another phone or in a private tab.

## Checks

`node test/privacy.test.mjs` checks the sharing rules: a guest link has no private events, no busy-only titles or places, and no guest titles; replies keep only valid times; imports store busy times with no title; the page asks search engines to stay out, loads no external scripts or styles, and contacts only the shared family store.
