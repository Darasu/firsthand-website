# Firsthand Stories: current feature set

Reference notes for chat sessions, so Claude knows what Firsthand Stories offers today.
Compiled Dec 10, 2026 from the live website in `public/` (latest commit: #265).
**The website is the source of truth: if this file and a page disagree, the page wins. Update this file when a page changes.**

---

## 1. What Firsthand Stories is

Firsthand Stories records people's life stories in their own voice, sets their photos beside the moments they belong to, and shares the result on a private web page that plays on any phone ("Your story. Told firsthand.").

There are three parts:

| Part | Who it's for | How it's sold |
|---|---|---|
| **Family service** (done for you) | Individuals and families: "for yourself, your spouse or a parent" | One-time packages, $295 to $1,195 |
| **For Organizations** | Churches, senior centers, senior living communities | Yearly subscription, from $2,400 |
| **Firsthand app** | Anyone who wants to run the interview themselves (iPhone, iPad, Mac) | "Coming soon for iPhone and iPad" |

All three produce the same thing: a **private story page** (story site) with chaptered audio, a transcript and photos, plus downloads.

- Based in **Charlotte, NC** (travel is charged beyond 30 miles of Charlotte).
- Contact: call or text (704) 412-8761 · dallas@firsthandstories.app (families) · sales@firsthandstories.app (organizations) · support@firsthandstories.app (app) · privacy@firsthandstories.app
- Website: https://firsthandstories.app

---

## 2. The story page (what everyone receives)

- **Photos on cue:** "Mention the wedding, and there's the wedding." Photos are set beside the moment in the story they belong to.
- **Chapters:** every story or question is its own chapter; skip straight to the good part.
- **Transcript:** every word written out and highlighted as it's spoken. Family members can correct the transcript's wording on the site; corrections are saved and included in the transcript and downloads.
- **Plays anywhere:** any phone, tablet or computer. No app to install, nothing to sign up for (for listeners).
- **Private:** shared only with the people the storyteller chooses. Family members sign in with their email address and a 6-digit emailed code (expires after 10 minutes; a sign-in lasts 30 days). The story's owner manages who can sign in.
- **Display settings remembered in the browser:** whether the transcript is shown beneath the photo, and whether a community's name is shown at the top.
- **Sponsor bar (organizations):** an organization's story pages carry its logo, links and name in a bar across the top.
- **Downloads ("Yours to keep. It plays just fine without us."):**
  - **Audio:** every chapter, in the storyteller's voice
  - **Video slideshow:** their voice over their photos, made for the big screen at family gatherings
  - **Printable booklet / PDF transcript:** every word beside every photo
  - All of it in one file
- **Hosting:** Cloudflare (Workers, D1, R2, Email Sending). A site stays online while its hosting is paid for; the family gets 30 days' email notice before a site comes down. No ads; no cookies apart from the sign-in cookie.

---

## 3. Family service (done for you)

### How it works ("Four steps, and only one of them is yours")
1. **A quick call.** 15 minutes, free. Pick the questions together; family can slip in questions of their own.
2. **A good conversation.** At home or in the storyteller's community, with proper microphones. Skip anything, take breaks, use several sessions.
3. **Edited, never rewritten.** Ums trimmed; every word stays theirs. Nothing goes out until the storyteller approves.
4. **Shared on their terms.** A private page for the people they choose; a printed book optionally.

Recorded in Firsthand's own app: each voice on its own track, each question its own chapter. "All talk. No homework": the team plans, records, scans and edits.

### Packages (regular price / holiday price)

| | **Conversation** "The highlights." | **Life Story** "The whole arc." (Most chosen) | **Heirloom** "The works, bound." |
|---|---|---|---|
| Price | $295 / **$245** | $595 / **$495** | $1,195 / **$995** |
| Interview | Up to 1 hour, one session | Up to 3 hours, up to 3 sessions | Up to 6 hours, as many sessions as it takes |
| Photos | Up to 25, sent digitally | Up to 100, loose prints scanned | Up to 300, albums, slides and negatives too |
| Includes | Chaptered recording and full transcript; questions ahead of time (family can add their own); a private story page | Everything in Conversation + keepsake PDF of stories and photos | Everything in Life Story + a printed hardcover book |

### À la carte
| Item | Price |
|---|---|
| Additional interview hour | $125 |
| Travel beyond 30 miles of Charlotte | $0.70 / mile |
| Digital photos you send | Free |
| Scanning loose prints | $0.45 each |
| Album pages, photographed without removing photos | $1 per page |
| Slides and negatives | $0.65 each |
| Restoration of a faded or damaged photo | $12 each |
| Printed hardcover book / additional copies | Inquire |
| USB drive with audio, photos and transcript | $35 |
| Gift certificate, printed, for any package | (package price) |

### Photo handling
- **Already digital:** send a link (phone, computer, online album).
- **Loose prints:** scanned at the client's home, or dropped off and every one returned.
- **Photo albums:** old albums are glued and fragile, so each page is photographed in place.
- **Slides and negatives:** digitized.

### Holiday sale 2026 (seasonal)
- Up to $200 off every package (prices above); **first 50 prints scanned free**.
- Runs through **December 24, 2026**. Gift certificates bought by Dec 24 hold the holiday price through **March 31, 2027**.
- Ready for the holidays if recorded by mid-December; otherwise give a gift certificate and record in the new year at the holiday price.
- The Holidays link in the top bar hides itself automatically from **Jan 1, 2027** (`data-until` in the HTML). The "Holiday Sale, up to $200 off" sticker on Home and Pricing and the "for the holidays" prices need removing by hand.

### FAQ points (from /holidays/)
- Never too early; more sessions can be recorded later.
- An hour covers the highlights; three hours covers a life. Longer conversations work best in sessions of about an hour.
- Only people the storyteller chooses can hear it; the recording belongs to the family.
- Family can send questions ahead, sit in, or add photos.
- Questions are seen ahead of time and any can be skipped. "It's a conversation, not a performance."

---

## 4. For Organizations

For **churches** (a legacy ministry; keep the church's history in its people's voices), **senior centers** (a program beside classes and clubs) and **senior living** (resident engagement; new caregivers learn who they care for).

### Why organizations do it
- People feel known.
- Families stay close (stories on any phone, no app needed).
- The team knows who they serve: a story page tells a new caregiver, pastor or volunteer more than a file.
- The organization's name on every story (sponsor bar), so every share is a warm introduction.

### Two ways to run it
1. **Your team records:** staff or volunteers get the Firsthand app and a pair of small microphones, are trained in an afternoon and supported as they go. The organization owns the program and the recordings.
2. **Families record on a visit:** a family member sits down with the organization's iPad and the questions are ready. Families can add their own questions and photos ahead of time on a private **prep page**.

### Subscription: from $2,400 a year
One yearly price for the whole organization (not per person), tailored to its size on a free 20-minute call. Includes:
- The Firsthand app for the team's iPads, iPhones and Macs
- Story pages on the web under the organization's name, shared privately with families
- Prep pages for families to send questions and photos ahead of time
- Training and ongoing support

### Roles and privacy for organizations
- Organization staff are **Admins** and **Interviewers**. Admins manage staff, the organization's name and its sponsor bar.
- The organization must make sure each guest knows their interview will be published and agrees.
- The **guest (or their chosen person) owns** their story site and chooses who can see it. Organization staff see it only if the owner shares it with them or shows it on the organization's stories page.
- Organizations don't get guests' or families' email addresses.

---

## 5. The Firsthand app (iPhone, iPad, Mac)

"Interview like a pro. No pro required." For a grandparent, a veteran, a podcast guest, a job candidate. Public page: /app/ ("Coming soon for iPhone and iPad"). Used today by the Firsthand team and by subscribing organizations.

### Interviewing
- **Templates:** Personal History, A Veteran's Story, An Immigration Story, Job Interview, Podcast Guest and more, or write your own. Questions are grouped into sections and stories; skip, reorder or add.
- **Ask, and it's a chapter:** tap each question as it's asked, so every answer is its own chapter.
- **Two mics or one:** two wireless lapel mics on separate tracks (clear even in a busy room), or the iPhone's own microphone. Microphone check in Recording Setup.
- **Multi-session:** pause when a guest tires and pick up another day, with a recap of where you left off. **Schedule Next Session** opens Calendar's event editor.
- **Consent recording:** can record the guest saying their name or agreeing to be recorded; the app reminds you to get consent before recording.
- **Interview details:** names, photos (camera or library), place (Apple Maps search or current location), notes.
- **Tailor to a Resume** (job interviews): drafts questions from a resume with Apple Intelligence, on device.
- **Tailor to the Guest** (podcasts): drafts questions from Wikipedia or a web page you link.

### After the interview
- **On-device transcription** with speaker detection; long pauses and filler words tidied.
- **Timeline:** chapters on the timeline, each voice on its own lane; play, skip and change speed to review before sharing.
- **Exports:** chaptered audio, video slideshow, PDF, text, and an interview file to back up or move to another device.

### Sharing (organization staff and Firsthand staff only; email sign-in with a one-time code)
- **Create Prep Page:** for an interview that hasn't begun. Makes a private-link page where the guest's family can mark questions to skip, write notes under a story, add questions, and add captioned photos. The app pulls these into the interview. Once the interview starts, only photos can still be added. Deleting the interview deletes the page.
- **Publish to Web:** uploads the interview (audio per question, photos, transcript, PDF, guest name, notes, date, place) as a private story site. Optionally enter the guest's email so they become the story's owner.

### Privacy
- No account, no ads, no analytics, no tracking. Everything stays on device and, with **iCloud Sync** (on by default), in the user's own private iCloud.
- Deleted interviews go to **Recently Deleted** for 30 days.

---

## 6. Privacy commitments (story sites)
- For stories Firsthand records itself: the storyteller consents before recording and can stop any time; only the family members they name receive it; nothing is public without separate written permission; a senior living community sees a story only with separate written permission.
- Originals are kept on Firsthand's own devices, iCloud and a backup drive until deletion is requested.
- Deletion: email privacy@firsthandstories.app. The site comes down within 48 hours; every copy, backups included, is deleted within 30 days. The storyteller, or their named family if the storyteller has died or can no longer decide, can ask.
- Cloudflare Web Analytics counts visits to story sites and to firsthandstories.app (no cookies).

---

## 7. The website itself (this repo)

Static site on **Cloudflare Workers** (`wrangler.jsonc`, assets from `public/`). No build step.

| Path | Page | Notes |
|---|---|---|
| `/` | Home | Family-focused. For Your Family / For Your Organization switch at the top. Holiday sticker. |
| `/pricing/` | Pricing | Family packages, holiday prices, à la carte. Points organizations to their subscription. |
| `/holidays/` | Holiday Pricing | Seasonal sale page with FAQ. Not in the sitemap. |
| `/organizations/` | For Organizations | Own top bar (Who It's For, How It Works, Pricing, Contact). **Never links to the family side** (no family Pricing, Holidays or For Your Family links). |
| `/app/` | Firsthand app | App features, support and privacy summary. |
| `/privacy/` | Privacy Policy | Neutral top bar (For Families, For Organizations). Effective Oct 11, 2026; updated Nov 20, 2026. |

Redirects (`public/_redirects`):
- `/stories` → `/` · `/christmas` → `/holidays/` · `/facilities` and `/communities` → `/organizations/` (301)
- `/c` serves `/organizations/` directly (200) for the community flier's QR code, so Web Analytics counts flier visits separately.

Shared files: `site.css` (styles) and `site.js` (logo that shrinks into the top bar, sections that fade in as you scroll, parallax photos, seasonal links that hide by date, and a `[` / `]` / `0` keyboard control for tuning photo strength). `.assetsignore` keeps `.DS_Store` out of deploys.

Naming history: For Organizations was "For Communities" (and before that "Facilities") until #265 on Dec 10, 2026.
