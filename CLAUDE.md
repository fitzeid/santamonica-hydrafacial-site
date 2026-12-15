# Handoff: Locked In / Shadow / Urgent apps

This repo holds three phone web apps in `discipline/`. They are single-file HTML/CSS/JS with no build step.
Work happens on branch `claude/gamified-productivity-cards-p4bho3`.
Note: this repo is PUBLIC. Keep personal details and secrets out of commits.

## Live site (Vercel project "locked-in")
- https://locked-in-fitz1.vercel.app: **Locked In**, the day app (`discipline/index.html`)
- https://locked-in-fitz1.vercel.app/night/: **Shadow**, the night app (`discipline/night/index.html`)
- https://locked-in-fitz1.vercel.app/urgent/: **Urgent**, the to-do page (`discipline/urgent/index.html`)
- Images are in `discipline/img/` (webp). The `discipline/` folder is deployed as the site root.

## Design rules (the user is strict about these)
- Full-bleed photo cards, no gaps or borders between them, sharp corners, black background, Archivo font (wide 125%, weight 800 for headings).
- Minimal and sleek. Little writing outside the cards. Nothing should look "AI-made".
- Floating circle nav buttons at bottom center.
- Guided flows: one step per screen, big Done button. The user wants press-Done-and-follow, keep steps tiny.
- Keep replies short and plain. The user is not technical.

## Day app (Locked In)
- Tasks in order: run 5:15 (needs Garmin screenshot), calisthenics 5:45, gym 6:15, ab finisher 7:15, read 7:30, contrast 8:00, meditate 8:20, journal 8:55, deep work 9:15, bullet journal 10:45.
- Program starts `START='2026-12-10'`.
- Gym cycle: A, rest, B, rest.
- Gym, abs and cali are guided step sessions with progressive overload (+1 rep a week, double progression for weights).
- The sheet is locked during a session; "Hold to leave" exits.
- Habits page "Don't." (✕ button): Lust (id `porn`), Doom scroll, Vape, Alcohol, Saying more than necessary. Data is in `S.hab`.
- Dashboard: charts plus backup export.
- State lives in localStorage `lockedin.v2`; screenshots are in IndexedDB `lockedin`/`shots`.

## Shadow (night app)
- Intro: a 5-minute countdown ("Unwind and set up the candles…"). Holding "Emergency · hold to skip" for 3 s skips it.
- Do cards: Hot Shower 10, Stoic Journaling 10, Stoic Meditation 30, Stretch + Affirmations 10, Word of God + Prayer 10.
- Don't page ("Are you proud of yourself?") shares `S.hab` with the day app (same localStorage key).

## Urgent page
- Swipe-through step cards: NBK (new card), Burgan (reset online access, move all money to NBK, keep the account), KIB (ask about the closing fee, move the money, close).
- The round + button adds custom tasks.
- State lives in localStorage `urgent.v1`.

## Cloud sync (Supabase project `hqbahcvrrkmajfqdihhc`)
- The client calls SECURITY DEFINER RPCs with the publishable key: `li_pull`, `li_push`, `li_push_shot`, `li_shot_days`, `li_pull_shot`, `li_del_shot`.
- Tables have RLS on with no direct access: `vault`, `shots`, `vault_history` (daily snapshots).
- Each device's sync key is in localStorage `lockedin.syncKey`. It is secret; never print or commit one.
- `li_push` stamps `data.updatedAt = p_updated_at`.
  - Both apps stamp pulled data and stop after 2 pulls in a row.
  - This fixed a reload loop on 2026-12-09.
- Other open tabs re-render in place on the `storage` event instead of reloading.

## Deploying (Vercel, no git integration)
1. Upload each changed file:
   `curl -X POST "https://api.vercel.com/v2/files?teamId=team_LE6ghOYahCUAg0WZvMKvBKPr" -H "x-vercel-digest: <sha1>" --data-binary @file`
   (auth through whatever Vercel token or connector you have).
2. Create a production deployment for project `prj_lfDvBdNcEZ7oGkl7tbumpFJGUQw6` (name `locked-in`), with:
   - framework, build, install and output settings all null;
   - the FULL file list (every html file and every file in img/) as `{file, sha, size}`, with paths relative to `discipline/`.
3. Test locally first:
   - `cd discipline && python3 -m http.server 8765`;
   - then use Playwright with an iPhone viewport.
