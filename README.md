# Our Calendar — a private family calendar for two

One self-contained HTML file. No build step. No account. No server. No cost.

Open `index.html` in a phone browser. That is the whole app.

Or use the live link: https://michaellearns30-ship-it.github.io/family-calendar/

## What it does

- One shared calendar for Mike and Michelle. Month view, the day's list under it, one colour per person.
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

## Privacy

- All events stay in this browser on this phone. The app makes no network calls. It has no analytics and no external fonts or scripts.
- Invite links carry the data inside the link itself (after the `#`). That data is only the guest view: full events, and time-only blocks for busy-only events and guest busy times. Private events are left out.
- The page asks search engines not to index it and sends no referrer.
- Limits you should know:
  - The passcode and the per-person choice are a lock on the screen, not encryption. Anyone with the phone unlocked can open the browser storage.
  - A link works for anyone who has it. It is a snapshot: it shows the calendar as it was when the link was made. Make a fresh link after changing what you want a guest to see. An old link cannot show new events, but it cannot be taken back either.
  - The file is public code. There is no family data in it.

## Sharing without a server

Each phone keeps its own copy. The two phones stay in step with links and backups:

1. Mike adds events on his phone.
2. Mike sends an invite link to Michelle, or exports a backup file and sends it to her.
3. Michelle opens the link as a guest and sends her busy times back, or imports the backup to get the full family view on her phone.

This works today with zero setup. Live two-way sync between phones needs a small hosted store, see “Next step”.

## Next step for live sync

Live sync needs one tiny free service that stores a small record per household and applies the busy-only rule before sending anything to a guest. Options: a free Cloudflare Worker with KV, or the Supabase project Mike already has. Both need an account or key, so this version does not use them.

## Checks

`node test/privacy.test.mjs` checks the sharing rules: a guest link has no private events, no busy-only titles or places, and no guest titles; replies keep only valid times; imports store busy times with no title; the file has no external URLs or network calls.
