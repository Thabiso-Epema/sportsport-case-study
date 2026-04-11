# SportsPort — Tournament Management for Amateur Badminton

A Flutter + Firebase app that replaces the Google Sheets workflow used to run amateur badminton tournaments in Chiang Mai. Built by a player who got tired of refreshing a spreadsheet between matches.

SportsPort gives tournament organizers a full management dashboard on the web and gives players a real-time mobile experience — live standings, match schedules, and personal tracking — all from a single codebase.

<img src="screenshots/Flow B - Progress.png" alt="Tournament progress — organizer dashboard (web)" width="100%">

---

## The problem

Amateur badminton tournaments in Chiang Mai are run on Google Sheets. Sign-ups come through Google Forms, the organizer manually builds brackets in a spreadsheet, and match results are typed in by hand. Players check standings on their phones, but Google Sheets wasn't designed for mobile navigation — refreshing is unreliable, finding your specific match means scrolling through tabs, and there are no estimated start times that update as the tournament runs ahead of schedule or falls behind.

The current approach works, and organizers here have made it work well. SportsPort doesn't try to replace what's working — it connects to the existing workflow (you still sign up via Google Forms, and the registration spreadsheet imports directly) and builds on top of it: live standings on every phone, real-time match tracking, and dynamic scheduling that adapts as the day unfolds.

## The users

**Tournament organizers** need to set up brackets, manage registrations, enter match results quickly during the event, and report outcomes afterward. They work from a laptop or desktop.

**Players** want to know when their next match is, what court to go to, and where they stand — from their phone, updated live, without asking anyone.

I play in these tournaments regularly, so I didn't have to guess what players need — I've been the one refreshing a spreadsheet between matches. One tournament organizer in Chiang Mai has already expressed great interest in using SportsPort for their next event, and I expect more to follow. I've imported two complete past tournaments into the app to validate the system end-to-end with real data.

## What it does

- **Spreadsheet import** — tournament organizers import their Google Forms registration spreadsheet directly into the player registry. No manual re-entry.
- **Multiple tournament formats** — Group + Knockout (the most common), Swiss + Knockout, or straight Knockout. Configurable scoring rules, automatic progression between stages.
- **Live match management** — start matches, enter results, and see standings update instantly across all connected devices. Color coding distinguishes in-progress matches from just-completed ones.
- **Dynamic time estimation** — the app estimates remaining tournament duration based on actual match pacing, not fixed assumptions.
- **Player search, follow, and personal tracking** — players can search for themselves, follow their own progress, and see only the matches and standings that matter to them.
- **Admin delegation** — the tournament creator can upgrade any follower to Admin, giving them nearly full management access (everything except settings). This lets the organizer assign helpers to run the tournament together on the day.
- **Zero-friction entry** — no app install or account required to browse tournaments and view live standings. QR codes at the venue get players in with a single scan. More on the thinking behind this in [Interesting decisions](#3-minimizing-the-adoption-barrier) below.
- **Multi-language support** — English, Thai, and Chinese, reflecting the Chiang Mai player community.

<img src="screenshots/Flow A - Setup.png" alt="Tournament setup — organizer view (web)" width="100%">

<img src="screenshots/Flow B - Matches.png" alt="Live match management — organizer view (web)" width="100%">

## Real-tournament validation

To make sure SportsPort handles the messy reality of actual tournaments — not just clean test data — I imported two complete past Chiang Mai tournaments. Real divisions, real players, real match results, real edge cases.

## Tech stack

| Layer | Technology |
|---|---|
| **Frontend** | Flutter (single codebase → Android, iOS, web) |
| **State management** | Riverpod |
| **Routing** | GoRouter with deep linking |
| **Backend** | Firebase (Auth, Firestore, Cloud Functions, FCM) |
| **Hosting** | Firebase Hosting (web app + landing page at [sportsportapp.com](https://sportsportapp.com)) |
| **Other** | PDF generation, QR codes, CSV/Excel import, analytics, App Check |
| **Localization** | Flutter intl (English, Thai, Chinese) |

## Three interesting decisions

### 1. Two surfaces, one codebase

Tournament organizers run events from a desktop — they need a dense, efficient layout where they can see brackets, enter scores, and manage divisions without scrolling. Players are on their phones during the tournament — they need a fast, polished, finger-friendly interface for checking their next match and live standings.

Flutter ships both from one codebase, but the UI for each had to be designed for its actual use context. I built two distinct user surfaces from a shared logic layer — instead of forcing a single responsive layout to handle both jobs. The alternative was a compromise layout that would have been too cramped on mobile and too sparse on desktop. The result is that the organizer and the player each get an interface designed for how they actually use the app.

<img src="screenshots/Flow B - Standings.png" alt="Standings — organizer view (web)" width="100%">

<p align="center">
<img src="screenshots/Flow C - Standings.png" alt="Standings — player view (mobile)" width="300">
</p>

### 2. Whole-tournament-at-a-glance alongside the interactive UI

In the app, tournament data is necessarily spread across multiple pages — matches, standings, settings, brackets. That's how an interactive tournament tool works. But organizers coming from spreadsheets are used to a single document where they can see the entire tournament plan at once.

Rather than just shipping the modern multi-page UI, I preserved that "whole tournament on one view" expectation in two ways: a **Map view** that visually lays out every group, match, and bracket on a single scrollable canvas, and a **PDF export** that generates a printable tournament document. Both exist specifically because I watched organizers instinctively look for "the one page that shows everything" — and the interactive UI alone doesn't satisfy that need.

<img src="screenshots/Flow B - Map.png" alt="Map view — the whole tournament at a glance (web)" width="100%">

### 3. Minimizing the adoption barrier

The biggest risk for a tournament app isn't missing features — it's that nobody bothers to use it. If the first step is "download the app and create an account," most players at a casual badminton tournament won't do it. So I designed every layer of the entry path to be as small as possible:

- **No app install required.** The web app works on any phone browser. QR codes printed at the venue get players in with a single scan.
- **No account required to browse.** Players can view tournaments, check standings, and follow matches without signing up. Accounts are only needed for actions like following a player or creating a tournament.
- **Registration stays on Google Forms.** Organizers don't have to convince players to sign up through a new system — the existing signup process stays exactly the same, and the spreadsheet imports directly.
- **Account creation is minimal.** When an account is needed, it's email-only. No email verification required for most use cases.

The alternative was a more traditional "sign up first, then use the app" flow, which would have been simpler to build (one auth gate at the front) but would have killed adoption in a community where most players are casual and won't install anything for a Saturday tournament.

## Status

- **Web app:** live at [sportsportapp.com](https://sportsportapp.com)
- **Android:** closed testing in progress on Google Play (identity verification pending)
- **iOS:** Apple Developer enrollment in progress
- **Real-world validation:** two complete past tournaments imported and verified end-to-end
- **Interest:** at least one tournament organizer in Chiang Mai planning to use SportsPort for their next event

## Demo videos

Three short videos walking through the app with real tournament data:

- **Setting up a tournament (organizer, web):** [Watch on YouTube](https://youtu.be/9euVIUTMIzY)
- **Running a live tournament (organizer, web):** [Watch on YouTube](https://youtu.be/wM7_kwxWsIE)
- **Player experience (mobile):** [Watch on YouTube](https://youtu.be/X768HlMo1NU)

<p align="center">
<img src="screenshots/Flow C - Followed.png" alt="Followed page — player's personalized view (mobile)" width="300">&nbsp;&nbsp;&nbsp;<img src="screenshots/Flow C - Knockout.png" alt="Knockout bracket with highlighted team path (mobile)" width="300">&nbsp;&nbsp;&nbsp;<img src="screenshots/Flow C - Matches.png" alt="Player matches (mobile)" width="300">
</p>

## Contact

- **GitHub:** [github.com/carefulCamel61097](https://github.com/carefulCamel61097)
- **Email:** [sportsport.app.cnx@gmail.com](mailto:sportsport.app.cnx@gmail.com)
- **LinkedIn:** [YOUR_LINKEDIN]
- **Web app:** [sportsport.web.app](https://sportsport.web.app)
- **Landing page:** [sportsportapp.com](https://sportsportapp.com)
