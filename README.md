# NCEMS Hub

Version 3.113. Three views at one address: **Wall** (the station TV, cycles on its own), **Desk** (station and office computers) and **Pocket** (phones and iPads). Everyone signs in with their NCEMS Microsoft account because the Hub shows crew information. Clinical reference lives at clinical.northcountryems.org (repo `clinical`).

## Links

- Live (hub): [https://hub.northcountryems.org/](https://hub.northcountryems.org/)
- Clinical (separate since 2.0): [https://clinical.northcountryems.org/](https://clinical.northcountryems.org/)
- Repo: [https://github.com/emaildougb/apps](https://github.com/emaildougb/apps)
- Upload: [https://github.com/emaildougb/apps/upload/main](https://github.com/emaildougb/apps/upload/main)
- Weekly Protocol Review station screen (no sign in, replaces the WWYD PNG): [https://hub.northcountryems.org/This%20Week%20in%20Training/](https://hub.northcountryems.org/This%20Week%20in%20Training/)
- Weekly Protocol Review upload (week.json): [https://github.com/emaildougb/apps/upload/main/This%20Week%20in%20Training](https://github.com/emaildougb/apps/upload/main/This%20Week%20in%20Training)
- Training calendar, printable page (no sign in): [https://hub.northcountryems.org/training.html](https://hub.northcountryems.org/training.html)
- Training calendar data (built by the Training Dept project, don't edit by hand): [https://raw.githubusercontent.com/emaildougb/apps/main/training-events.json](https://raw.githubusercontent.com/emaildougb/apps/main/training-events.json)
- **Christmas Wall settings (edit here):** [https://github.com/emaildougb/apps/edit/main/season/christmas.json](https://github.com/emaildougb/apps/edit/main/season/christmas.json)
- **Christmas Wall pictures (upload here):** [https://github.com/emaildougb/apps/upload/main/season/xmas](https://github.com/emaildougb/apps/upload/main/season/xmas)
- Christmas Wall preview on any computer: [https://hub.northcountryems.org/?wall=1&theme=christmas](https://hub.northcountryems.org/?wall=1&theme=christmas) (put it back to the calendar with `?theme=auto`)

## Change the Christmas Wall (quick)

1. Open the settings link above. GitHub opens `season/christmas.json` for editing (signed in as emaildougb).
2. Change a value (the table below). Keep the quotes and commas exactly as they are.
3. Click **Commit changes**, then **Commit changes** again in the box.
4. The station TVs pick it up within about a minute. Doug, Derek, Dennis and Bryce can also change the Christmas Wall on the Desk (Christmas Wall page in the sidebar), which saves to the same settings.

| Setting | What it does | Choices |
|---|---|---|
| `background` | The picture behind everything | `"season/xmas/tree1.webp"` lit tree, `"season/xmas/tree2.webp"` red ornaments, `"season/xmas/deer.webp"` deer in fog, `""` drawn night forest |
| `backgrounds` and `rotateDaily` | Turn `rotateDaily` to `true` and the Wall uses a different picture from the `backgrounds` list each day | `true` or `false` |
| `darken` | How dark the background picture is, so the names stay readable | `0` (none) to `0.9` |
| `fog` | How much fog | `0` to `200` (above 120 some fog drifts in front of the bottom of the panels) |
| `snow` | How many snowflakes | `0` to `400` (90 now) |
| `flakeSize` | Snowflake size | `0.5` to `2` |
| `wind` | How strong the gusts are (they blow both ways on their own) | `0` to `100` |
| `lights` | The string of lights across the top | `"warm"`, `"multi"`, `"gold"`, `"off"` |
| `corners` | Corner decorations | `"ornaments"`, `"garland"`, `"none"` |
| `groundSnow` | Snowbank along the bottom | `true` or `false` |
| `snowOnPresents` | Icicle snow on top of each station | `true` or `false` |
| `ribbon` | Red ribbon down each present | `true` or `false` |
| `paper` | Wrapping paper per station | `"redgold"`, `"navy"`, `"plaid"`, `"silver"`, `"kraft"`, `"none"`, or a picture like `"season/xmas/mypaper.webp"` |
| `bow` | Bow per station | `"red"`, `"blue"`, `"none"` |

**New background or wrapping paper picture:** open the pictures upload link above, drag the picture in, click **Commit changes**, then put its name in `background` (or `paper`) as `"season/xmas/yourpicture.jpg"`. Use a name with no spaces. Wide pictures work best for backgrounds.

**Dates:** Thanksgiving Nov 20 through Thanksgiving Day, Christmas from the day after Thanksgiving through Dec 28 (both automatic). New Year's Dec 29 to Jan 3 is next.

## Files (upload ALL of these)

- `index.html`: crew-facing hub
- `apps.json`: the button list (edit this to add, remove or rename apps)
- `training-events.json`: the training calendar dates. Built from the Excel master by the Training Dept project, never edited by hand (see How to add a training date)
- `This Week in Training/` folder: the Weekly Protocol Review screen. `index.html` (the page), `week.json` (this week's topic, scenario and form IDs, the only file that changes each week), `qrcode.js` (QR maker, MIT license, Kazuhiko Arase)
- `training.html`: the printable training calendar page, no sign in (reads training-events.json)
- `tools/excel_to_training_json.py`: turns the Event List tab of NCEMS_Training_Calendar.xlsx into training-events.json (for the Training Dept project, not used by the pages)
- `icons/` folder: the small app pictures on the buttons (shifts.png, fng.png, apparatus.png, ir.png, cgstaff.png). On GitHub, drag the whole icons folder in with the other files
- `logo.png`: NCEMS round logo (header)
- `apple-touch-icon.png`: home screen and tab icon
- `icon-512.png`: big icon for Android and the launch screen
- `manifest.json`: app mode settings
- `README.md`: this file

## Page layout (3.2)

- **Sign in first.** Microsoft sign in (NCEMS Hub app registration 54eb93f5), NCEMS accounts only
- **Desk** (computers, 3.2): left sidebar (Today, Schedule, Daily tasks, Training and events, Training videos, Vehicle checks, Weather, Station notes, LMS, Fire District 13; the Soon ones say what's coming), a search box (names on today's and tomorrow's crews, rigs, tasks, apps, pages) and the station picker on top. **Today** shows Crews today (one card per unit, Station 51 on the left, Station 52 on the right, shop number in the corner, open seats in orange), Duty battalion chief (Soon) with the weather, three numbers (vehicles checked today live; crew coverage and training completion show once Open Shifts and the LMS are connected), today's duties with check offs and the BC add box, and Station notes (the posted notice). **All the apps sit in one line along the bottom**
- **Pocket** (phones and iPads, picked automatically): the same panels one at a time with a bottom tab bar (Today, Checks, Duties, Weather, Apps)
- **Wall**: pick **Rotate every** on Desk (5, 10 or 15 seconds, or Custom from 3 to 20; remembered on that computer, default 10), then tap **Wall**. The screen goes full screen and cycles through Today (who's on each unit), Vehicle checks, Duties and Weather (a slide with no data is skipped). **Keys:** left and right arrows change slides, Space pauses, Enter continues. It stays the Wall on that computer after a restart. Esc goes back to Desk. Moving the mouse shows the key help for a few seconds. `?wall=1` turns it on, `?wall=0` off
- **Station** picker in the top bar (51 or 52) sets the weather point and is remembered per device
- **Notice:** chiefs post it from the (i) panel (d.boyce, d.langdon, d.madler, b.shirley see it; the ncems-api Worker is the real gate). Shows on every view and every Wall slide
- **Incident Report** stays a regular app button. Volunteers who don't sign in to the Hub go straight to reports.northcountryems.org

## Training calendar (since 3.11)

- **On the Hub:** Desk sidebar **Training calendar**, phone tab **Training**. Month grid that opens on this month, arrows for other months, Today button, chips to show or hide each type, tap a day for the full title, time and notes, Upcoming (next 10) and a legend. Phones get a list instead of a grid. **Print** prints just the month, landscape, no buttons
- **Printable page, no sign in:** https://hub.northcountryems.org/training.html, same data, NCEMS navy and blue, for the training office and for sharing. `?month=2026-12` opens December 2026, `?print=1` opens the print dialog. Example: https://hub.northcountryems.org/training.html?month=2026-12&print=1
- **Data:** both pages read `training-events.json`. Nobody edits index.html or training.html to change dates
- **Privacy:** training-events.json and training.html can be opened by anyone with the link (like apps.json). Keep notes to scheduling info: who is on duty for a class is fine, nothing personal or medical

## How to add a training date

There is one way to change the calendar, so the Excel master and the live calendar never disagree. The master is OneDrive > Claude > Training > NCEMS_Training_Calendar.xlsx, tab **Event List**. Don't edit training-events.json on GitHub by hand: the next rebuild from the Excel would wipe the change out.

1. In the **Training Dept** Claude project, say what changed in plain words, for example "Add OTEP airway skills on January 14, 0900 to 1100" or "Move the December 29 ACLS to January 5".
2. The project first compares the live training-events.json with the Excel and asks about anything that doesn't match.
3. It updates the Event List in the Excel, then builds a new training-events.json with `tools/excel_to_training_json.py`.
4. Open https://github.com/emaildougb/apps/upload/main
5. Drag in training-events.json (same name, it replaces the old one).
6. Click **Commit changes**.
7. Tell the project "uploaded". It checks the raw file for the change and merge conflict markers, and checks https://hub.northcountryems.org/training.html. The Hub, Wall and printable page update within about a minute (an open screen within 30 minutes, or right away on refresh).

**What the file looks like** (for reference, the Training Dept project writes it):

One day:

```json
{"title":"OTEP: Airway skills","type":"otep","date":"2027-01-14","time":"0900–1100","notes":"Station 51 training room"}
```

A range of days (`days` and `exclude` are optional; leave out `days` for every day in the range). The pages read ranges, but the converter writes one day per Excel row:

```json
{"title":"PEAC Static Station","type":"peac","start":"2026-11-30","end":"2026-12-31","days":["Mon","Tue","Wed","Thu"],"exclude":["2026-12-21","2026-12-22"],"time":"On shift","notes":"Remediation also runs here"}
```

**Fields:** `title` (required), `type`, `date` for one day, or `start` and `end` for a range, `days` (Sun Mon Tue Wed Thu Fri Sat), `exclude` (dates to skip), `time` and `notes` (optional, shown when someone taps the day).

**Types:** acls, pals, peac, advcardiac, otep, pcep, ftep, off, holiday. **A new type** is one line under `"types"` in training-events.json and one line in the TYPES list at the top of `tools/excel_to_training_json.py` (ask the NCEMS APPS project). No page change.

## Weekly Protocol Review (since 3.17)

One file drives everything: `This Week in Training/week.json`. The station screen page, the Hub Wall slide (every station, FD13 too, right after This week in training) and the Desk and phone Training page all read it. QR codes are drawn from the form IDs, so there are no images to make.

Each week, change these lines in week.json and nothing else:

```
"topic": "Pleural Decompression",
"page": "108",                      (use "39-40" for two pages)
"date": "November 16, 2026",
"scenario": [ one sentence per line, last line is the question ],
"blsFormId": "the id= part of the BLS form link",
"alsFormId": "the id= part of the ALS form link",
```

The form ID is everything after `id=` in `https://forms.office.com/Pages/ResponsePage.aspx?id=...`. Scenario lines come from the form's own stem, same facts as the crew email. Screens pick up the new week within 10 to 30 minutes.

Station screen layout: 1920 x 1080 (16:9). All content sits inside 2.00 in (288 px) from the left and right edges so the 4:3 center crop never cuts anything. Add `?guides=1` to the address to see the crop lines.

## Home screen address

Tell everyone to save **https://hub.northcountryems.org/** to their home screen. Never hand out the github.io address. If the hub ever moves hosts, only the DNS record changes and nobody re-saves anything.

## Adding, removing or renaming an app (no index.html change)

1. Open `apps.json` in the repo and click the pencil
2. Copy an existing button line and change `title`, `sub` and `url`
   - `\n` in a title makes a line break (`"NCEMS\nOT"`)
   - `"style": "dark"` for the darker green card
   - `"soon": true` (and no url) for a grey Coming Soon card
   - Every button is listed under `"operations"`. `"style": "red"` makes a red button (Incident Report)
   - `"audience"`: `all` (default), `signedin`, `cgstaff` (command staff only), `admin` (push notice admins)
3. Commit. Every phone picks it up the next time the hub opens or comes back to the front. No re-adding the icon.

If `apps.json` has a typo or can't load, phones keep the last good list, or the buttons built into `index.html`.

## Updating index.html (rare)

1. Bump `HUB_VERSION` near the top of the script (`'1.12'` to `'1.13'`)
2. Upload. Open hubs show a blue "New version available. Tap to refresh" bar. One tap and they're current. No delete and re-add.

## Notices (since v1.14)

1. The notice banner is stored on Doug's Cloudflare Worker: `https://ncems-api.d-boyce.workers.dev/notice`. Anyone can read it; the hub checks every minute and whenever it's reopened
2. Push Notice is in the (i) info panel, shown to `ADMIN_EMAILS` after Microsoft sign-in. The Worker checks the sign-in itself (`NOTICE_ADMINS`, default Doug, Derek, Bryce), so nobody can post a notice by going around the hub
3. Firebase is no longer used (2.1). The usage counter is on the `ncems-checks` Worker

## Changelog

### v3.113 (12/26/2026)
- Training status restyled: progress ring for the featured plan, status pills, coloured tiles, class status pills, and certification groups with coloured accent bars.

### v3.112 (12/26/2026)
- Training status: new Classes sent to you section (Done, Overdue, Due soon, or Due with the date). Reads the class assignments Prodigy has sent to you (Worker 1.30).
- The temporary class sample button from 3.111 is removed.

### v3.111 (12/26/2026)
- TEMPORARY: a Show class sample button on Training status (Doug only) to check Prodigy's class fields. Removed when classes are built.

### v3.110 (12/26/2026)
- Training status: the PCEP card now shows Complete percent and Hours still needed.

### v3.109 (12/26/2026)
- Training status is now a dashboard: a greeting, a large percentage card for the PCEP plan with a progress bar, and smaller tiles for the other plans.
- Certifications with expiration dates are grouped: Expired (red), Within 90 days (yellow), 90 days to 6 months, and Over 6 months. The "in X days" text is gone; each shows its expiration date.

### v3.108 (12/26/2026)
- Training status: shows every training plan with its status (Complete, In progress, or Not started), progress hours, and renewal date. Plans renewing within 30 days are bolded.
- Training status: certifications now show only those with an expiration date, with Active or Expired and the date. Certifications that never expire are left out.

### v3.107 (12/26/2026)
- Desk: new **Training status** view (sidebar, replaces the Soon placeholder). It shows the signed in person's courses due soon (renewals within 90 days or incomplete hours) and certifications expiring within 90 days, read from Prodigy by their NCEMS email. Nothing is typed in, and nobody can look up someone else.
- Reads the new ncems-checks route GET /hub/prodigy (Worker 1.29). Refreshes every 30 minutes, or on reload.
- Wall and Pocket are unchanged.

### v3.106 (12/23/2026)

- New Year's theme runs Dec 29 to Jan 2 (Christmas through Dec 28, festive winter from Jan 3). Fireworks run quietly in the background from 8:00 AM to 5:00 PM Pacific, one rocket every 8 to 14 seconds, and the midnight shows are unchanged.

### v3.105 (12/23/2026)

- New Year's Wall: the countdown box sits just above the top of the pole. The place name is larger (30 pixels), sits just under where the ball lands, and is left-aligned so longer names are not cut off.

### v3.88 (12/23/2026)
- Weekly Protocol Review is a Year-End Review with a holiday message. The review starts back up in January. The Wall slide shows even without form codes.

### v3.104 (12/23/2026)
- Winter operations: Driving and Tire chains are the same size on top, and Station prep runs across the bottom.

### v3.103 (12/23/2026)
- Winter operations: Disabled vehicle calls moved into the Driving in snow and ice card, and Station prep moved up under it.

### v3.102 (12/23/2026)
- Winter operations page fits the screen: smaller text, two columns, station prep moved under tire chains.

### v3.101 (12/23/2026)
- Winter operations page now shows only from mid-November to mid-January (Pacific time). Turning it off from the Admin section still needs a Worker change, not in this build.

### v3.100 (12/23/2026)
- New Wall page: Winter operations, right after the Weekly Protocol Review slide. Driving in snow and ice, tire chains (30 mph, or the chain package limit if lower), disabled vehicle calls, and station prep. Hands-on training note at the top.

### v3.99 (12/23/2026)

- Test Wall: the drop shows the real next destination under the ball and the countdown box at the top. The automatic test waits until the Wall overlay is ready. The countdown box is larger and has a gold frame.

### v3.98 (12/23/2026)

- New Year's Wall: the countdown is a box at the top left and counts down from 59 seconds during the drop. The ball stops at the end of the pole. The place name sits at the bottom, and "Happy New Year" shows above it only from midnight.

### v3.97 (12/23/2026)

- New Year's Wall: while the ball drops, the city name alone shows under it. After it lands, "Happy New Year from" and the city show and stay for a minute. The text is centered under the ball and sits just below it.

### v3.96 (12/23/2026)

- New Year's Wall: the city name sits under the ball on two lines ("Midnight in" before midnight, then "Happy New Year from" and the city). The countdown on the left sits under the name. Both follow the ball as it falls.

### v3.95 (12/23/2026)

- New Year's Wall: a countdown also shows on the left, under the ball.

### v3.94 (12/23/2026)

- New Year's Wall: a smaller ball on the far left, and the city name moves to the bottom of the screen.

### v3.93 (12/23/2026)

- New Year's Wall: fireworks now go off behind the ball for 30 seconds at each midnight, then stop and clear. They used to run all the time, in front of the ball.

### v3.92 (12/23/2026)

- New Year's Wall: every hour, at each zone's midnight (Kiribati to Baker Island, then Pacific), the ball gets 5 minutes of prep (it hangs and the countdown runs), then a 1 minute drop, then the midnight celebration with the place name. The US zone shows under the countdown.
- The Test wall runs a short version: about 10 seconds of prep, then the 60 second drop.

### v3.91 (12/23/2026)

- New Year's countdown: the places are the best known cities for each hour (Paris, Beijing, Rio de Janeiro, and so on). Kiritimati, Azores, Nuuk, American Samoa and Baker Island stay because they are the only zone at that hour.

### v3.90 (12/23/2026)

- Weekly Protocol Review Wall slide: the "THE CALL" label above the year-end message is removed.

### v3.89 (12/23/2026)

- New Year's Wall: the ball and pole are on the far left, in the black margin if the screen is wider than the Wall. The Wall content moves right and is scaled a little to make room.

### v3.87 (12/23/2026)

- New Year's Wall: the countdown now runs to each hour's midnight in turn, from Kiribati through Baker Island, and names the place (for example "Midnight in Auckland, New Zealand").
- When the countdown is at a US time zone, that zone is shown under the countdown (Atlantic, Eastern, Central, Mountain, Pacific, Alaska, Hawaii). The ball still drops at Pacific midnight.

### v3.86 (12/23/2026)

- The New Year's test wall starts the 60 second ball drop by itself when it opens. The Run the ball drop button on the banner still works.

### v3.85 (12/23/2026)

- New Year's Wall: the ball and its pole sit on the left side of the screen. The ball hangs still from the start of the countdown and does not move until midnight. At midnight it drops over 5 seconds to the bottom of the pole and stays there.
- The Test wall ball drop (60 seconds) now ends with the drop at zero, the same as New Year's.
- New Year's has no snowflakes by default (Snow amount is 0). The Snow amount slider in the admin Themes section still works for New Year's if you want flakes back.

### v3.84 (12/23/2026)

- Admin, Themes: the New Year's ball drop button is replaced by **Open a test Wall for this theme**. It opens the Wall for the theme on this page in a new window, with the settings and pictures as they are on the page now (even before Send to the stations). Nothing is saved or sent to the stations.
- The test window has a red banner saying it is a test. New Year's has a Run the ball drop button on the banner (60 seconds). Close the window when done.
- Spring and Summer have no Wall look yet, so the button says so.

### v3.83 (12/23/2026)

- Admin, Themes: each theme has its own photo section, titled with the theme's name. Its photos are only the ones approved for it, so Christmas photos no longer show on Festive winter, Thanksgiving or the others.
- The photo section shows the recommended size (at least 1920 by 1080, landscape, JPEG, PNG or WebP, under 8 MB). An upload smaller than that still goes through, with a note that it may look soft on the TV.
- Add photo uploads straight from the admin page, as before. Press Send to the stations to show a photo on the TVs.

### v3.82 (12/23/2026)

- Thanksgiving now runs the same Wall and Desk look as Christmas, with the same settings: background picture, darkness, fog (up to 200), leaf amount and size, wind, and falling leaves in place of snow.
- Thanksgiving settings: leaf type (mixed, leaf 1, leaf 2, leaf 3), fall branch corner, turkey and cornucopia on or off, leaves on the ground. Lights and the station wraps stay Christmas only.
- The default Thanksgiving background is still the Christmas tree picture until a fall picture is added with Add photo.

### v3.81 (12/23/2026)

- Admin, Themes tab: a box opacity slider (20 to 100 percent, default 50) changes how solid the boxes are on that screen, straight away. It is per screen for now.
- Admin, Themes tab: the themes are laid out by calendar, January to December, three across: Festive winter, Spring, Summer, Thanksgiving, Christmas, New Year's. Pick a theme to see and change its own settings (background, darkness, fog up to 200, snow, lights, corners, paper and bows per station). Each theme keeps its own settings.
- Send to the stations sends the theme you are editing. Nothing is sent until you press it. Undo last send and Reset this theme to its calendar defaults work on that theme only. Reset fills in the defaults on the page; press Send to put them on the TVs.
- Test-on-this-screen theme chips were removed. The screens follow the calendar. The New Year's ball drop test and the box opacity slider are still here.
- Needs ncems-checks 1.28 (per-theme save and undo). Spring and Summer have no dates on the Wall yet, so their settings are stored but not shown.


### v3.80 (12/23/2026)

- Boxes on the Wall and Desk (panels, Wall panels and calendar days) are now 50 percent opaque, on every page. Past calendar days fade a little more.

### v3.79 (12/23/2026)

- Boxes on the Wall and Desk were set to 35 percent opaque (now 50 percent in 3.80).

### v3.78 (12/23/2026)

- Themes: the admin section tab that said Christmas Wall is now **Themes**. Editors pick the look for the screen they are on (Calendar, Christmas, Festive winter, New Year's, Thanksgiving, Off) for testing, and each new theme goes in this section.
- New Year's Wall (Dec 30 to Jan 1, Pacific): Manhattan photo background, a countdown to midnight Jan 1, 2027 at the top right, and a crystal ball that drops down the pole during the last 60 seconds, then a "Happy New Year 2027" banner. Station cards use gold (51) and silver (52) bows on navy paper.
- Festive winter (Jan 2 to Feb 28): the Christmas Wall with the string lights off. Christmas now runs through Dec 29.
- Panels are see-through (about 72 percent opaque) so the background shows through on the Wall and Desk.
- Calendar: past days faded to 35 percent, today at 70 percent so it stands out.
- Admin: "Run the New Year's ball drop now (60 s)" button for testing.
- Pictures: season/newyear/. The Manhattan photo is by Dmitry Avdeev, CC BY-SA 3.0, via Wikimedia Commons (resized). The credit line shows on the New Year's Wall.

### v3.77 (12/18/2026)

- Wall: loads a new Hub version by itself (checked every 15 minutes). No tap needed.

### v3.76 (12/18/2026)

- Wall: an always on refresh circle in the top right, like CG Staff. It spins while the Wall refreshes, and a tap refreshes now.
- Wall: refreshes every feed by itself every 5 minutes, and right away (at most every 2 minutes) when a feed is stuck over 10 minutes or vehicle data failed.
- The circle turns amber with a short message when a feed is stuck or failed, or a new Hub version is waiting (tap to load it, same as before).

### v3.75 (12/16/2026)
- Desk sidebar reordered: Today, Daily Snapshot, Vehicle checks, Schedule, Open shifts, Daily tasks, Training calendar, Training Status, Training videos, Weather, District map, Apps, Admin.

### v3.74 (12/15/2026)
- Tomorrow's tasks removed from the Wall duties page and the Desk duties list. Today's tasks use the full width of the Wall page.

### v3.73 (12/15/2026)
- Station 52 daily list shortened and reordered: most days first (dry mop, vacuum hallway, wet mop, vacuum bedrooms), then the before you leave tasks.

### v3.72 (12/15/2026)
- Wall duties page: today's tasks run in two columns so all nine Station 52 tasks fit on the big screen.

### v3.71 (12/15/2026)
- Station 52 daily duties are built in, the same way Station 51 is. Every day shows the nine cleaning tasks, and Monday adds "Trash goes out tonight."
- An empty saved Station 52 list in Stations falls back to the built in list.

### v3.70 (12/15/2026)
- The payroll timesheet reminder also shows on the Wall, under the neuro coverage, in a larger size with the same red flash.

### v3.69 (12/15/2026)
- Payroll timesheet reminder on the Daily Snapshot (Hub only, not the Wall). Due dates are the 1st and 15th: "due in two days," "due tomorrow," and "due today" show on the two days before and on the due date.
- The reminder flashes red for the first 15 minutes of each hour, then stops.

### v3.68 (12/14/2026)
- Vehicle check flashing: an ambulance not checked yet flashes for the first 5 minutes of each hour from 1pm through 5pm, then stays off for the day. The Stop switch still works.

### v3.67 (12/9/2026)
- Desk training: removed the Training this week and next panel and the Upcoming list. Everyone sees the calendar and the day details.
- Calendar days show every event, not three plus more.
- Doug can click any event on the calendar to open it in the training editor (cancel, time, title, links), then Publish.

### v3.66 (12/8/2026)
- See all and Collapse on the Desk Snapshot now open and close the list in place.
- Snapshot rows inside each group sort Red, Yellow, Green, then not triaged.
- A little more space between Snapshot rows on the Desk.

### v3.65 (12/8/2026)
- Wall Daily Snapshot: the group name sits in the middle of its brace, on the left.

### v3.64 (12/8/2026)
- Removed the COVER tag from the Daily Snapshot (Wall and Desk). Cover logic will come back later.
- Wall Daily Snapshot: tighter spacing between rows and between groups.

### v3.63 (12/8/2026)
- Wall training calendar shows one QR code per class, for the video link (Teams). Exam links stay on the Desk.
- Wall Daily Snapshot: braces are gray at half opacity, and the gaps and group labels are smaller.

### v3.62 (12/8/2026)
- Wall training calendar: today's classes show a QR code under each class link, with the link name below it.

### v3.61 (12/8/2026)
- Wall Daily Snapshot: each group (Operations, Logistics, Training, then the rest) has a small label and a curly brace running down the side of its rows.

### v3.60 (12/8/2026)
- Wall Daily Snapshot uses the same order as the Desk: Operations, Logistics, Training, then everything else. A small label marks each group.

### v3.59 (12/8/2026)
- Daily Snapshot groups the briefing list by CG Staff board: Operations, Logistics, Training, Chief, then anything else. The Snapshot page has a Collapse button that goes back to Today; Today keeps See all.
- A sick call-out for Derek Langdon is left off the Hub (Snapshot and Wall).
- Items that say cover show a COVER tag in the rust color used for Crew 1 labels.
- Training today: each class on the Snapshot shows its link with a Click here arrow and a QR code between the classes (Hub and Desk).

### v3.58 (12/5/2026)
- Admin has a new **Stations** tab: Station 1 (51), Station 2 (52) and Station 3 (FD13). For each one, edit the Daily Tasks (one per line, by day for 51 and 52) and the Adders (who can add tasks for the day), then press **Change** to save it for every screen. Undo last change puts the save before back. Needs ncems-checks 1.24.
- Until the first Change, the Hub keeps the lists built into the page and the usual adder rules. An empty Adders box keeps the usual rule. The BCs and the Chief can always add.
- Mike Wagner and Chuck Andrus now see Admin too, with only Station 3 (FD13 daily tasks and FD13 adders) and an **FD13 notice** tab.

### v3.57 (12/5/2026)
- FD13 side daily tasks now include the Station 51 weekly duties (same building) under the FD13 fire list. They share check offs with Station 51, so a task checked on either side shows done on both.

### v3.56 (12/5/2026)
- Desk Christmas picture now runs all the way to the left edge, under the sidebar menu, which is 80 percent black so the menu still reads clearly.
- The ornament branch in the bottom right corner of the Desk is gone. Just the picture and the lights.

### v3.55 (12/5/2026)
- Desk Christmas look now matches the Wall: the same background picture, fog, string lights and a corner branch, but no falling snow so it doesn't distract anyone working. The picture is darker on the Desk and sits behind the panels, which stay solid. Changing the Christmas Wall picture or fog changes the Desk too.
- The drawn Christmas tree in the Desk corner is gone.
- Vehicle check flashing description now reads only: "Ambulance will have flashing lights if not checked after 1300 hours."

### v3.54 (12/5/2026)
- The Wall shows the Hub version in the bottom left corner, so crews can see at a glance which version a screen is running.

### v3.53 (12/5/2026)
- The Admin button appears right after sign-in for a user who had it last time, instead of waiting for the server check. The server answer still decides every load.

### v3.52 (12/5/2026)
- On the Wall, a new Hub version no longer reloads the page by itself. The Refresh button shows as "New version. Refresh" and reloads the Hub when tapped.

### v3.51 (12/5/2026)
- Removed the duplicate "Admin section" heading on the admin card (the Admin button and the tabs already say it).
- Vehicle check flashing description now reads the agreed wording.

### v3.50 (12/5/2026)
- Admin section (renamed from BC admin, nav and title now say Admin). Intro line removed.
- Admin has two tabs: "Vehicle check flashing button" (a pill switch on the right: on means flashing runs, off stops it for today) and "Christmas Wall".
- Turning the switch back on needs the ncems-checks Worker route /fleet/flash/start, which is not live yet (Worker 1.23).

### v3.49 (12/5/2026)
- Training calendar day cards are 95 percent opaque so the background shows faintly through them.
- Weekly Reviews Completed panel is two thirds the size (600 by 160) and centered under the QR code box.

### v3.48 (12/5/2026)
- What would you do slide: the protocol race panel is centered under the QR code box and renamed "Weekly Reviews Completed".

### v3.47 (12/5/2026)
- Wall Refresh button hides again once a refresh succeeds. It shows only while the Wall is stale or a load failed, even when the cursor is showing.

### v3.46 (12/5/2026)
- Wall protocol race is about 45 percent bigger (900 by 330 panel, was 620 by 240).
- Wall training calendar refreshes every 5 minutes (was 30), so edits show up quickly.

### v3.45 (12/5/2026)
- Wall Refresh button now stays hidden. It appears (amber, always visible) only when the last good load is more than 10 minutes old or the last load failed.

### v3.44 (12/5/2026)
- BC admin page: "Stop flashing for today" button (BCs and the Chief). Stops the 1pm vehicle-check flashing on every Wall for that duty day.
- Needs the ncems-checks Worker route GET /fleet/flash and POST /fleet/flash/stop (patch in the handoff). Until the Worker has it, the flashing keeps going.

### v3.43 (12/5/2026)
- New BC admin page on the Desk (sidebar, shown to the BCs and the Chief only). The Christmas Wall editor moved in from its own page. Future Wall admin tools go here.

### v3.42 (12/5/2026)
- Wall, Vehicle checks: from 13:00, a primary ambulance not checked yet flashes red with both crew names under it, until it is checked. Checked rigs stay plain. No stop button yet (Wall only, per Doug).

### v3.41 (12/5/2026)
- Wall training slide is now a two-week calendar (Sunday this week to Saturday next week), same data as the Hub training calendar. Today outlined, past days dimmed, cancelled classes struck through, up to four classes per day with "+N more".
- Legend on the slide uses the same group colors as the Hub.

### v3.40 (12/5/2026)
- Desk Christmas tree redrawn: layered green tiers with shading, gold garland, glowing star, eight animated lights, and presents at the base.
- Wall flashing for unchecked ambulances: not in this file (checked 3.39 code). Lives in the ncems-checks Worker or notice path; still to locate and turn off from the BC desk.

### v3.39 (12/5/2026)
- Wall: the key hints at the bottom right now sit on a dark, semi-transparent panel so they can be read. A Refresh button (same amber as the Desk update bar) appears at the top right when someone taps or moves the mouse. It reloads every feed and redraws the slide on screen. It does not change slides.

### v3.38 (12/5/2026)
- The protocol review race is now a small stacked area chart (running totals) in the bottom right of the What would you do slide, about a quarter of the old size. EMTs are the white band, paramedics the blue band on top.

### v3.37 (12/5/2026)
- The protocol review race now sits at the bottom of the What would you do slide, and the separate race slide is gone. EMTs are the white line, paramedics the blue line. No numbers on the axes; the totals show in the corner.
- Both lines start at zero. protocol-race.json starts on the day before the first send.

### v3.36 (12/4/2026)
- Wall: protocol review race is now a line graph. Y axis is reviews done, X axis is days. A day with no reviews is a flat pause. EMTs are the white line, paramedics the blue line. Data is protocol-race.json in this repo (one entry per day with reviews, medic and emt counts). Update it after each send.
- Wall slide shows on paramedics vs EMTs when the data file loads.
- Not in this build yet: individual dashboards and station/FD13 Wall views.

### v3.35 (12/4/2026)
- Third call on the crew card now sits on the seat label, the name stays on the main line, and the gray line is gone. Crew 2 residents read CREW 2 - 3rd call (Resident) (Heath Skinner, Connor O'Donnellfield). Naomi Cooper and Kelly O'Loughlin read CREW 2 - 3rd call (Bumpski). Any other Crew 2 third call reads CREW 2 - 3rd call.
- A Crew 1 third call reads CREW 1 - 3rd call and the name no longer repeats the tag.
- Out of station coverage on other seats is unchanged.
- Training calendar, cancelled classes, links and QR codes are unchanged from 3.34.

### v3.34 (12/4/2026)

- Cancelled classes. In the training editor, tick Cancelled on a single event. On a range (like PEAC), pick a day and press Mark that day cancelled. Cancelled items show CANCELLED with a line through them on the calendar and the printable page.
- Links on a class. Under Links, type one per line as Label | https://... Each link shows on the day's details with a QR code, and a Print with QR button prints one page for a phone to scan. Links show on the Hub only (sign in), not on the printable page.

### v3.33 (12/4/2026)

- Training calendar editor (Doug only). On the Desk, under the Training calendar, Doug can add, change and delete events, then press Publish calendar. Publish saves the whole calendar to the ncems-checks Worker (1.21), so the Hub and the printable page update within about a minute. Undo last publish puts back the save before.
- The Hub and the printable page read the calendar from the Worker. training-events.json on GitHub is now only a fallback until the first publish.
- Range events (a start and end) show on the calendar but are still edited in the file.

### v3.32 (12/4/2026)

- On shift: an out of service ambulance is never shown as a unit's rig. Without a claim today, a unit shows the rig its crew checked out yesterday, then its usual rig, skipping any that are out of service.
- Out of service ambulances are listed at the very bottom of On shift, under "Out of service ... not expected today," with the reason.

### v3.31 (12/4/2026)

- Third call in the Crew 2 slot: Crew 2 no longer says Open. It shows "Third call - resident" for Heath Skinner or Connor O'Donnellfield, "Third call - Bumpski" for Naomi Cooper or Kelly O'Loughlin, and "Third call" for any other EMT. No name is shown in that slot.
- Third call in the Crew 1 slot shows the name with "(Crew 1 - third call)".

### v3.30 (12/2/2026)

- On shift: M54 says "Third out" only when a BC, Steve Schutts or Josh Robertson is Crew 1. Any other crew on M54 says "First out" (the crew decides which unit leaves first). M51 and M52 stay "First out".

### v3.29 (12/2/2026)

- On shift card: the rig line no longer says "(last known)". Units with no check yet today show their usual rig with no note. The crews card drops the "· last known" tag the same way.

### v3.28 (12/1/2026)

- Christmas Wall editor on the Desk (sidebar, Christmas Wall). Only Doug, Derek, Dennis and Bryce see it; everyone else sees the settings read only. Backgrounds (tiles and Add photo), rotate daily, darken, fog, snow, flake size, wind, lights, corners, ground snow, snow on presents, ribbon, paper and bow per station. Save to station TVs, Undo last change and Reset to Christmas defaults. The last save shows who and when.
- The Wall and Desk read the saved theme from ncems-checks 1.19 every minute. season/christmas.json is the fallback when nothing is saved.
- Crew cards: a C2 Medic Trainee on the 3rd Call seat fills an empty Crew 2 (M54 is the callback or minimum car), and the trainee shows "(out of station coverage)". This replaces 3.26 and includes the 3.27 change, so 3.27 is not needed.

### v3.26 (12/1/2026)

- Crew cards: anyone on the 3rd Call C1 or C2 seat shows "(out of station coverage)" after their name, on Desk, Wall, Pocket and the schedule. A 3rd Call seat no longer fills an empty Crew 2 with a C2 Medic Trainee.

### v3.25 (11/30/2026)

- New Christmas Wall (Doug's mockup): photo or drawn night forest background, drifting fog, a snowbank along the bottom, crystal snowfall with gusts that blow both ways, warm twinkling lights across the top, ornament branches in the corners. On the Today slide each station is wrapped like a present with its own paper and bow, a snow cap on top and faded edges.
- Dates: Thanksgiving theme Nov 20 through Thanksgiving Day; Christmas from the day after Thanksgiving through Dec 28 (New Year's, Dec 29 to Jan 3, comes later). `?theme=christmas` previews it.
- Settings live in `season/christmas.json` (background, which backgrounds to rotate daily, darken, fog 0 to 200, snow 0 to 400, flake size, wind, lights warm/multi/gold/off, corners ornaments/garland/none, ground snow, snow on presents, ribbon, paper and bow per station). The Wall rereads it every 30 minutes. Pictures live in `season/xmas/`. A missing picture just leaves the drawn night forest.
- Thanksgiving theme and pictures are kept for next year.

### v3.24.3 (11/30/2026)

- The schedule (Desk Schedule and Today crew cards, phone, Wall Today slide, search, FD13 side) switches to today's crews at 06:00 Pacific, the same time as CG Staff, instead of 07:30. Vehicle checks, daily tasks and the duty BC still run on the 07:30 to 07:30 day. crewDay() and crewDate() in index.html.
- Between 06:00 and 07:30 the tomorrow line fills from Derek's board feed when our crews feed doesn't have that day yet.

### v3.24.2 (11/29/2026)

- Crew cards follow Doug's rule: a car is whole with Crew 1 and Crew 2. A C2 Medic Trainee on the list (Kelly O'Loughlin, Lacy Mallare to start) fills an empty Crew 2 from the training or 3rd call seat, never from a PMA seat, and shows as "C2 Medic Trainee". PMAs and other riders show with their own title and never fill. An empty Crew 2 now says Open. Same on M51, M52 and M54.
- Position titles and the trainee list are set in CG Staff 1.41 (Positions) and arrive with GET /fleet/brief as `pos` (ncems-checks 1.18). Until then the Hub uses the defaults above.

### v3.24.1 (11/28/2026)

- Crews (Doug): everyone on the rig shows, training riders too. If Derek's board feed has someone on a unit in a seat other than Crew 1 or Crew 2 (like Kelly O'Loughlin in the TRN seat on M54 on 11/28), the crew card adds a Training line. Training riders never count toward staffed, so M54 still shows 1 of 2 when the EMT seat is empty.

### v3.24 (11/26/2026)

- FD13 weekly units (Engine 50, Brush 51) say Due by Sunday on Monday to Saturday, Done this week once checked. The Desk and Wall show a weekly line with the count, for example "Weekly, due by Sunday, 1 of 2 done".
- FD13 missed checks: a required Pre Shift that was not submitted earlier this week shows on the rig as Missed, for example "Missed 11/22 (B shift)". Engine 51 and Squad 51 show a missed day with no shift label. Cleared when that unit is checked today.
- The Hub loads the FD13 week every day (it used to load it only on Sundays).

### v3.23 (11/25/2026)

- FD13 Apparatus Check panel: the Open problems heading links to the checker (apparatus.fd13.org), where the Open problems tab is.
- FD13 check names on the Hub match Mike's labels: Pre Shift shows as Daily, SCBA as Weekly, Monthly Detailed as Monthly. Weekly and Monthly lines on the rig list now pick up those checks.
- Held for Derek (not in this build): Hub PIN sign-in. The Microsoft sign-in stays live.

### v3.22.10 (11/25/2026)

- Desk sidebar order (Doug): Today, Schedule, Open shifts, Vehicle checks, Daily tasks, Training calendar, Training videos, then Weather, District map, Daily Snapshot, Training Status, Apps.
- Weekly Protocol Review card: removed the "Open the station screen page" link.
- Training calendar filters (Doug): five instead of nine. ALS (ACLS, PALS, Adv Cardiac), ALS/BLS (PEAC), OTEP, PCEP, Holiday (holidays and no training days). Each group has one color on the calendar; events keep their own names. No FTEP filter (new hire orientation comes later, in January).

### v3.22.9 (11/24/2026)

- FD13: Weekly Check and Monthly Check show on each rig's line in the FD13 Apparatus Check panel. They do not change Done or the percent. (Uploaded by Doug from another session; changelog added here.)

### v3.22.8 (11/24/2026)

- FD13: the checker's Pre Shift tab may be named "Daily Check" (Mike's rename). Both names count, so old and new records match. (Uploaded by Doug from another session; changelog added here.)

### v3.22.7 (11/24/2026)

- Training (Doug): the Wall slide is now **Training this week and next**, today through the Saturday after next, with a Next week divider (it used to show only the next 7 days, so near the end of a month it looked like only the rest of the month). The Desk and phone Training page has a new **Training this week and next** card at the top, and the phone list adds the next two weeks. Same on Station 51, Station 52 and FD13 (one shared training-events.json, no station filter).
- Seasonal theme on Desk (Doug): a lighter version. Thanksgiving: small branches in the top corners, the leaf pile along the bottom, a small cornucopia and turkey. Christmas: the string lights across the top and a small tree. Nothing falls and nothing takes clicks. Phones stay plain. Same dates and same look on every station.

### v3.22.6 (11/24/2026)

- Thanksgiving: the drawn turkey is replaced by Doug's turkey photo (season/turkey.webp, background removed, facing left), standing on the leaf pile at the right.

### v3.22.5 (11/24/2026)

- Thanksgiving: the thin amber line across the top of the Wall is gone (Doug).

### v3.22.4 (11/24/2026)

- Thanksgiving: the turkey now faces left (flipped) and stands on top of the leaf pile at the far right.

### v3.22.3 (11/24/2026)

- Thanksgiving: Doug's branch now sits in the top left and top right corners (the right one mirrored), fading toward the middle, instead of one branch at top center. The title and clock stay readable.

### v3.22.2 (11/24/2026)
- Thanksgiving uses Doug's photos (new `season/` folder, backgrounds cut out, WebP): three real oak leaves falling, a branch of fall leaves hanging at the top center, a leaf pile along the bottom, and the wicker cornucopia sitting on it bottom left. The turkey is still the drawn one. Christmas is unchanged until Doug sends pictures
- Files: season/leaf1.webp, leaf2.webp, leaf3.webp, branch.webp, ground.webp, cornucopia.webp (about 100 KB together)

### v3.22.1 (11/24/2026)
- Seasonal decorations brought forward (Doug): falling leaves and snow now drift in front of the panels (sparse, partly see through), and the cornucopia, turkey and tree are about twice the size and overlap the bottom panel corners slightly

### v3.22 (11/24/2026)
- **Seasonal Wall themes** (Wall only, NCEMS and FD13 sides). Switches by date on its own (Pacific time):
  - Thanksgiving, Nov 20 to Nov 30: a few leaves drifting down behind the panels, a warm amber line across the top, a cornucopia in the bottom left margin and a turkey in the bottom right
  - Christmas, Dec 1 to Jan 1: light snowfall behind the panels, string lights across the two top corners (slow twinkle), a small lit tree in the bottom right margin
  - Decorations sit behind the panels or in the outer margins only, so they never cover names, numbers or the clock. Drawn in the page (SVG), no outside images. Screens set to reduce motion show them without movement
  - `?theme=off` turns it off on that screen, `?theme=thanksgiving` or `?theme=christmas` forces one (preview), `?theme=auto` goes back to the calendar. Saved on that computer

### v3.21 (11/22/2026)
- **Vehicle checks count primary ambulances from the schedule.** The main percent is the units with a crew posted today (M51, M52, M54, and M53 in summer), one ambulance each, so three units on the schedule means three rigs for 100% from the start of the day. It no longer changes as crews sign in. Each unit's rig is the first rig its crew checks, then a rig claimed for it, then its usual primary (shown as expected). A rig counts at 75% or more, same as Fleet Health
- Each station shows its own primary count (for example Station 51: M51 on 25A and M54 on 19, 1 of 2)
- **Second number: all ambulances in service** (primaries plus spares like 14 and 18), since every ambulance gets a daily check. Spares show as "Spare · daily check"
- "Also due today" now comes from the Checker's own rotation on the Worker (for example SAR 51 on Sunday) and shows Checked when done
- Desk card, Today tile, Wall slide and the Today summary line all use the new count

### v3.20 (11/19/2026)
- **FD13 required checks match FD13 Apparatus Check 1.6.2.** Shifts A, B, C repeat every day (11/18/2026 is A shift; A green, B blue, C red). Each day has three required checks at 33% each: Engine 51 and Squad 51 (mandatory daily) and the shift rig (Water Tender 51 on A, Engine 52 on B, Water Tender 52 on C). A check counts when a Pre Shift check was submitted for that rig that day
- **Sunday** adds Engine 50 and Brush 51 (Station 132), done if a Pre Shift check was submitted any day Monday to Sunday, for 5 checks. The Hub reads the earlier days of the week from the FD13 Worker (/fire/today?day=) on Sundays only
- Desk card, Wall slide and the Today tile show today's percent with the shift tag in its color, the three checks (done or not yet), and on Sunday the weekly line. All rigs still listed underneath; a required rig with only a non Pre Shift check shows "No Pre Shift yet"

### v3.19.2 (11/19/2026)

- FD13 Apparatus Check card on the FD13 Desk page has no Open button (also in the not connected and loading text). Open the checker from the Apps tab.

### v3.19.1 (11/18/2026)
- Fix: after the Hub sat open about an hour, Microsoft's cached sign in token expired and every Worker (ncems-checks and the FD13 Worker) answered 401 until the page was reloaded. That is why the FD13 tile said not connected. The Hub now asks for a fresh token when the cached one has under 5 minutes left. Nothing else changed

### v3.19 (11/18/2026)
- FD13 Apparatus Check percent now measures the minimum standard: Engine 51 and Squad 51 checked every day (`FD13_REQUIRED` in index.html, FD13 unit ids). Desk Today, the FD13 Apparatus Check page, phones and the FD13 Wall slide show the percent and how many of the required rigs are checked, plus any extra rigs checked
- Other FD13 rigs still list, as Not due until someone checks them. Engine 51 and Squad 51 show Due today until checked
- The Desk Today tile no longer says Open the checker; it shows the percent, or says why the checks aren't loading

### v3.18 (11/18/2026)
- **FD13 Apparatus Check panel, Fire District 13 side only.** Red panel named FD13 Apparatus Check (the FD13 name for Vehicle checks) on Desk, phones and the Wall. Shows each FD13 rig checked today or not, percent done while a check is open, who did the last check, open problems with a photo link, and a top line of how many rigs are checked today. The Wall gets an FD13 Apparatus Check slide in the FD13 rotation only
- Data comes read only from the FD13 Worker (fd13-apparatus 1.3, `GET /fire/today` and `GET /fire/problems`), signed in with the Hub's Microsoft app. Nothing from ncems-checks. Stations 51 and 52 never call the FD13 Worker and show no FD13 content; the NCEMS Vehicle checks code is unchanged
- Until the FD13 Worker answers, the panel says FD13 checks aren't connected yet and links to the checker
- Includes the 3.17.1 phone Add button fix

### v3.17.1 (11/18/2026)
- Fix: on phones, the Add button next to "Add a task for today" on the Daily duties tab ran off the right edge (only chiefs, and anyone on the FD13 side, see that box). The text box now shrinks to fit and the button stays on screen. CSS only, nothing else changed

### v3.17 (11/18/2026)
- **Weekly Protocol Review.** New folder `This Week in Training/` with a station screen page that replaces the What Would You Do? PNG: topic, protocol page, the scenario from the form, and live BLS and ALS QR codes to the forms.office.com response pages. Laid out at 16:9 inside the 2.00 in side margins so it survives the 4:3 crop. No sign in. Updated each week by editing `week.json` only
- **Hub Wall:** new "What would you do?" slide right after This week in training, on every station including FD13, with both QR codes
- **Desk and phones:** Weekly Protocol Review card at the top of the Training page (Desk sidebar Training calendar, phone Training tab). QR codes on Desk (click to open the form), BLS and ALS buttons on phones

### v3.16 (11/17/2026)
- **FD13 daily list.** Minimums every day, from the FD13 Shift Responsibilities slide: fire lounge and bathrooms, fire bay stairs, fire bay, ops office and bathroom, plus "Assist NCEMS crews as needed". Reserve apparatus inspections show on their days: Engine 94 (52) and Water Tender 20 (51) on the 1st and 3rd Monday, Brush 17 (51) and Engine 05 (50) on the 2nd and 4th Monday, Water Tender 72 (52) every other Friday (shows every Friday until we know which week), Rescue 9 (C52) and Rescue 10 (C51) on a 5th Wednesday. Anyone signed in can check them off
- **Anyone paid can add FD13 tasks.** On the Fire District 13 side, anyone signed in with their own @northcountryems.org account can add a task for the day (not the shared station accounts). They can remove their own; chiefs can remove any. Needs ncems-checks 1.13 (`canAddFire`, ids a:fd13:...)
- **FD13 coverage on the District map** (Fire District 13 side): green lines for FD13 response areas 131 (Yacolt) and 132 (southeast to Larch), mustard for the areas with no district on the county map where FD13 is initial response and DNR has primary on wildland fire, a 10 mile ring from Yacolt, and the 79 county hydrants. The map opens framed on FD13. New file `fd13-map.json` (public Clark County GIS shapes and hydrants)

### v3.15.1 (11/17/2026)
- Station picker says **Fire District 13**
- FD13 logo: white background removed (transparent), sharper and bigger (phones top bar 48px, Desk sidebar 42px, Wall headings 96px)
- **Fire danger on the District map:** the WA DNR fire danger areas around the district are drawn on the map, colored by level (Low dashed and faint, Moderate and up filled), hover for the level and any DNR burn ban. Always on the Fire District 13 side; on the NCEMS side only when the danger is Moderate or higher (summer)

### v3.15 (11/17/2026): the FD13 side
- **FD13 in the station picker.** Picking FD13 turns the whole Hub (Wall, Desk, phones) dark oxblood (#7A0A0A on near black), puts the FD13 logo and "FD13 Hub" in the header, and switches the content to the fire department. The picker remembers it on that computer. The station51@ account can switch between Station 51 and FD13 (same building); station52@ stays on 52
- **Schedule and crews:** Engine 51, Engine 52 and Engine 50 from Derek's schedule, every filled seat (Chief 52, EMS 51, Lieutenant, Career FF, FT Firefighter, Resident, Fire AO, volunteers), with times when someone isn't on the full 07:30 to 07:30. Comes from ncems-checks 1.12 `/fleet/fire` (through ncems-schedule-crews 1.3, `/days?fire=1`). The Duty BC card becomes **Chief officer** (whoever is in the Chief 52 seat)
- **Daily Snapshot (FD13):** fire danger and DNR burn ban for our area from the WA DNR public map (Vancouver fire danger area, read at Station 51, refreshed hourly), the FD13 notice, then the CG Staff cards flagged for briefing in the **General, Chief and Fire Dept** groups only
- **FD13 notice:** its own notice, separate from the NCEMS one. Posted from the i panel while on FD13 by Chief Shirley, DC Andrus, the three BCs or Lt Wagner (ncems-checks `/fleet/fire/notice`, kv col fd13)
- **Apps (FD13):** `fire` list in apps.json: FD13 Apparatus Check (apparatus.fd13.org), Incident Report, CG Staff, Facilities & Grounds. No HOSCAP, no Open Shifts
- Open shifts are hidden on the FD13 side (sidebar, Wall, the Today number). Vehicle checks link to apparatus.fd13.org until the FD13 checker shares its checks. Daily tasks say the FD13 list is coming (adding a chief task is off on FD13 for now). Weather, District map, Training calendar, Training videos and Training Status are the same as NCEMS
- New file `fd13-logo.png` (from the FD13-apparatus-checker repo)

### v3.14.2 (11/16/2026)
- **Daily Snapshot never drops off.** The Hub keeps the last good briefing list on the device and shows it right away. If a load fails (phone waking up, TV reconnecting) it keeps what it had and tries again in 1 minute, and again whenever the app comes back to the front. The Wall's Daily Snapshot slide is always first
- **Shorter.** Neuro line reads "Neuro IR at PHSW: covered today" (hours only show when it's part of a day). Each briefing item is the title and the BC's one line. The who and group line is gone

### v3.14.1 (11/16/2026)
- Desk and phone Daily Snapshot now match the Wall: cleaned title plus the BC's short line. Raw card details never show anywhere on the Hub

### v3.14 (11/16/2026)
- **Wall Daily Snapshot shows plain words, not copied text.** Each briefing item shows a cleaned title (source tags like "(10/15-10/17 shift notes)" and RE:/FW: removed) and under it the short line a BC wrote in CG Staff (**Line for the Hub Wall**, CG Staff 1.34). With no line, it shows who has it and the group. The raw card details never show on the Wall. The Desk card shows the line too, or the details when there is no line
- Neuro interventional coverage is **PeaceHealth Southwest (PHSW)**, not Legacy Salmon Creek. November 2026 schedule loaded (no coverage Nov 14, 15, 26, 28 and 29)
- Needs ncems-checks Worker 1.11 (passes the `say` line through)

### v3.13 (11/16/2026)
- **Daily Snapshot.** First slide on the Wall, a card at the top of Desk Today, the top of the phone's Today tab, and the Desk page that used to be Station notes (renamed Daily Snapshot; the posted notice now shows under it as "Posted notice")
- Top line: whether **neuro interventional at PeaceHealth Southwest (PHSW)** is covered today (green covered, red not covered, gray no schedule), with hours or a note when the schedule has one
- Below it: the Shift Ops cards flagged **Mention at shift briefing** in CG Staff (Briefing = Yes, not Completed), with the triage color, details and owner
- How it gets here: a scheduled Claude task reads the PHSW monthly neuro intervention Excel (from the PeaceHealth Transfer Center, forwarded by Chief Shirley) from Doug's email and writes `nir-coverage.json` in the CG Staff SharePoint folder "Neuro IR Coverage (do not delete)". When Doug, Derek, Dennis or Bryce has CG Staff open (1.33 or newer), CG Staff sends the flagged cards and that file to the ncems-checks Worker (1.10, POST /fleet/brief/sync). The Hub reads GET /fleet/brief. Crews never need access to the CG Staff site
- If the list is more than 36 hours old the Hub says so (it refreshes when a BC or the Chief opens CG Staff)

### v3.12.2 (11/16/2026)
- Wall: This week in training shows every rotation now. When nothing is on the calendar this week it says so and lists what's coming up next (up to 5)

### v3.12.1 (11/16/2026)
- Training calendar has one update path now: the Training Dept project updates the Excel master first, then builds training-events.json. The hand edit on GitHub steps are gone from this README so the Excel and the live calendar can't drift apart. The project also compares the live file with the Excel before each build

### v3.12 (11/16/2026)
- **Wall: This week in training.** New slide after Open shifts with today plus the next 6 days from training-events.json (day, type tag, title, time). It is skipped when nothing is on the calendar that week. Up to 8 lines (7 when a notice is up), then "And N more this week on the Hub"

### v3.11 (11/16/2026)
- **Training calendar.** New Desk page (sidebar, replaces Training and events Soon) and phone tab. Month grid, filter chips, tap a day for details, Upcoming, legend, Print (landscape, one month, no buttons). Phones get a list view under 600 px wide
- **Printable page** `training.html` with no sign in, in NCEMS navy and blue, for the training office and sharing. `?month=YYYY-MM` and `?print=1`
- **Data file** `training-events.json`: dates and types live here, so changing training never touches code. Supports one day (`date`) and ranges (`start`, `end`, `days`, `exclude`). New types are one line under `types`

### v3.10 (11/15/2026)
- **Rigs on the crew cards match what each unit is really in.** Medic crews always check their primary ambulance first, so the first rig checked today by someone on a unit's crew is that unit's rig (Desk Today, Schedule, Wall). If nobody on the crew has checked yet, it uses a rig claimed for that unit in the Checker, then the unit's usual rig (marked last known). One rig per unit
- Vehicles checked today and the Vehicle checks list use the same matching, so a rig nobody is in today doesn't count against the percent

### v3.9 (11/15/2026)
- **Duty battalion chief is live** from Derek's board feed (https://ncems-ot.d-langdon.workers.dev/hub/board, Hub ID token). Rule from Doug: if Derek Langdon or Dennis Madler is on the schedule anywhere that duty day (BC row or any medic unit), they are the duty BC. If one of them is on and Doug is too, Doug shows underneath as Training chief. If neither is on, Doug is the duty BC. Duty day rolls over at 07:30. Shows on Desk Today and in the Wall Today subtitle
- **Apps sit at the end of Today** instead of floating over the page, so nothing scrolls under them. New **Apps** page in the sidebar under Training Status
- Top bar: search box is shorter and says Search, so Rotate Custom and Wall stay on one line
- Vehicles checked today counts only rigs a crew is on today. Out of service rigs and spares don't count
- Crew cards no longer say "Open, 1 of 2 staffed" (Desk, Schedule and Wall)
- Daily tasks: says "Crew can log in to check complete". No more name and time on who checked a task off (Desk, phone, Wall, search)
- Weather: the next 24 hours is a line graph (temperature line, chance of rain shaded, dashed line at freezing) on Desk, phone and Wall instead of the boxes
- District map: air quality and earthquakes removed (Derek: too crowded). Added a QR code for the live helicopter map on phones (globe.adsb.lol, free, no app, same feed the map uses), with an Open it here link on Desk

### v3.8 (11/15/2026)
- **Duties per station.** Station 51 and Station 52 each have their own weekly duty list. Station 51 keeps the current checklist and its old check offs. Station 52 starts empty (it says so) until Doug sends its list; chiefs can still add tasks for the day there
- Tasks a chief adds are saved to the station on screen (needs ncems-checks 1.9, ids a:51:... and a:52:...). Older added tasks with no station show on Station 51
- **Station accounts lock the Hub.** Signed in as station51@ the Hub stays on Station 51; station52@ stays on Station 52. The station picker turns into a plain label. Personal accounts keep the picker
- To change a station's weekly list later, edit WEEK51 or WEEK52 near the top of index.html (one line per day)

### v3.7 (11/15/2026)
- **Open shifts are live.** Derek made read only Hub feeds (no names): https://ncems-ot.d-langdon.workers.dev/hub/open-shifts (Crew 1, medic) and https://ncems-c2.d-langdon.workers.dev/hub/open-shifts (Crew 2, EMT), Microsoft ID token, hub.northcountryems.org allowed. The Hub shows the next 7 days
- Desk: Open shifts page lists each open shift (day, unit, crew, hours) with a Sign up in Open Shifts button. Today's middle number is now Open shifts, next 7 days with Crew 1 and Crew 2 counts
- Wall: Open shifts slide right after Today (only when something is open). Phone: the list is on the Today tab
- Refreshes every 5 minutes

### v3.6.3 (11/15/2026)
- Apps in two rows of three on Desk and phones: HOSCAP, Open Shifts, Apparatus Checker on top; Facilities & Grounds, Incident Report, CG Staff underneath. Desk tiles have the logo on the left. During Duty Incident Report shows as Incident Report. HOSCAP button opens HOSCAP (each person signs in with their own login)

### v3.6.2 (11/15/2026)
- District map background switched to Esri's dark gray map (no key). CARTO's free map started showing "API key required". Radar a little lighter so roads show through

### v3.6.1 (11/15/2026)
- Road cameras load right away (they waited for a scroll on some screens). Earthquakes now counted within 40 miles of the district

### v3.6 (11/15/2026)
- **District map** (idea from God's Eye View, godseyeview.ai, kept to our district). Desk sidebar page, phone Weather tab, and two new Wall slides (District map, Roads)
- Layers, all free public feeds: dark map (Esri dark gray canvas, OpenStreetMap data), NOAA weather radar, wildfires and perimeters (NIFC WFIGS, prescribed burns counted separately), earthquakes near Mount St. Helens and the district for 7 days (USGS), air quality at Stations 51 and 52 (Open-Meteo), helicopters in the air within about 60 miles (public ADS-B through ncems-checks 1.8 /fleet/air), four WSDOT road cameras (SR 503 Rock Creek Rd, SR 503 Main St Battle Ground, SR 503 179th St, I-5 Woodland)
- Refresh: helicopters 30 seconds, fires, quakes and air 10 minutes, cameras 2 minutes, radar 5 minutes
- Leaflet 1.9.4 from cdnjs draws the map

### v3.5 (11/15/2026)
- App logos are back. Apps are tiles with the logo on top and the name under it (no descriptions), the same on Desk (one row along the bottom, longer names get a wider tile) and on phones (three across, one grid, no section labels)
- iPhone matches Desk: Today shows the Crews today cards, duty BC and weather, the three numbers and Station notes. Checks, Duties, Weather and Apps tabs use the same panels. Clock hidden, no sideways scrolling

### v3.4 (11/14/2026)
- Desk sidebar: Open shifts page after Schedule. Shows a button to the Open Shifts app until Derek adds the Hub to his feed, then it will list the open shifts

### v3.3 (11/14/2026)
- Rotate and Wall moved to the top bar next to the station picker. Station picker lists FD13 (coming soon)
- Apps along the bottom: bigger, title only (up to two lines, full words), no red line
- Duties added by a chief show the title: BC Boyce, BC Langdon, BC Madler, Chief Shirley, AC Robertson, AC Schutts. Only those six can add or remove tasks (ncems-checks 1.7)
- Wall: no Back to Desk button. Esc goes back to Desk (leaving full screen does too)
- Sidebar: LMS is now Training Status (Soon). Fire District 13 moved to the station picker

### v3.2 (11/14/2026)
- Desk redone to Doug's picture: sidebar pages, search, Crews today cards, Duty BC and weather, three number strip, duties and Station notes side by side
- Apps moved to one line across the bottom of the screen on Desk (Pocket keeps its Apps tab)
- Wall speed picker on Desk: 5, 10, 15 seconds or Custom (3 to 20). Was a fixed 20 seconds
- Wall keys: arrows for next and previous slide, Space to pause, Enter to continue. A Paused label shows at the bottom while paused
- On Desk's Today page the notice shows in Station notes instead of the banner (urgent notices still show the banner). Pocket and the Wall are unchanged

### v3.1
- **On shift today** on Desk and Pocket and a **Today** slide first on the Wall: Station 51 on the left, Station 52 on the right, each unit under the station of the rig its crew claimed (no claim yet: its primary rig, marked last known). Call sign big, First out / Third out / Summer unit with the rig (25A, not M25A), Crew 1, Crew 2, Crew 3, amber "1 of 2 staffed" when short. Tomorrow's crews listed under it on Desk
- Data from the ncems-checks Worker 1.6 /fleet/hub in one call: crews (fleet_crews, copied from Derek's schedule every hour at :17), today's vehicle checks and today's duty check offs
- Duties: check items off on Desk or Pocket (who and when shows on the Wall). BCs and Checker admins (ncems-checks ADMINS and READERS) can add a task for today and remove added ones
- Vehicle checks now live. Rig numbers show without the M (25A, 19)
- Still to come: open shifts (Derek adding the Hub to ncems-ot and ncems-c2) and the duty BC (not in the schedule feed)

### v3.0
- New dark Hub with three views: Wall (station TV slideshow), Desk (computers) and Pocket (phones and iPads, bottom tabs). Built from the Wall, Desk and Pocket mockup
- Microsoft sign in required to see anything, because the Hub now shows crew information
- Live vehicle checks from the ncems-checks Worker /fleet/today, grouped Station 51 and Station 52, gauge of in service rigs checked, out of service with the reason. Weekly Rescue and spare checks (Mon Rescue 2, Tue Rescue 7 and 8, Wed Rescue 3, 4 and 5, Thu Rescue 1, Fri M14 and M12) listed as also due today. Needs the Worker to accept the Hub (see Setup)
- Weather from the National Weather Service for the picked station: now, high and low, a plain sentence about rain and freezing, alerts, next 24 hours
- Day of the week duties from the NCEMS / FD13 Weekly Station Duties checklist (6.2025), rig checks moved to Vehicle checks
- Kept: apps.json buttons, notice posting and banner, usage counter, login hint to other apps, haptics, update check (the Wall reloads itself on a new version)
- Coming next: crews on each unit, open shifts and the week, checking off duties and BC added items (need Worker changes)

### Setup (done 11/14)
- ncems-checks Worker 1.6: CLIENT_IDS includes `54eb93f5-05e0-42ca-a49d-f4df05c3331c`, ORIGINS includes `https://hub.northcountryems.org`. New routes GET /fleet/hub, POST /fleet/duty, /fleet/duty/add, /fleet/duty/remove

### v2.4 (10/24/2026)
- New top bar, the same as CG Staff: white bar, house button on the left goes to the top of the Hub (this is the Hub), NCEMS logo, "NCEMS" in black and the app name in green, North Country EMS in gray, and the i button on the right for details. iPhone status bar set to default so the clock shows on the white bar
- Incident Report button now reads "During Duty Incident Report" with "Service related reporting" under it; Facilities and Grounds reads "Buildings and grounds" (apps.json and the backup buttons)
- Changed index.html, apps.json and README.md

### v2.3
- Haptics: a light tick when you tap a button, link, tab or card, the same way the EP Checker does it. iPhone needs iOS 18 or newer with System Haptics on (Settings, Sounds & Haptics). Android phones vibrate. Nothing else changed

### v2.2
- Operations now holds Open Shifts and Incident Report
- The Apparatus & Reports section is now called Logistics and holds Apparatus Checker and Facilities & Grounds
- Changed apps.json, index.html (backup buttons and HUB_VERSION) and README.md

### v2.1
- Usage counter moved off Firebase to the `ncems-checks` Worker on Doug's NCEMS Cloudflare (281 old visits copied). The hub no longer loads Firebase at all

### v2.0
- New phone icon: NCEMS green and gold split corner to corner with four white tiles, NCEMS across the bottom (matches the Open Shifts icon). `apple-touch-icon.png` is the new icon and `icon-512.png` is the big one Android uses for the icon and the launch screen. Delete the old icon from the home screen and add it again to see it
- The hub is one page with no sign-in. Every button is right there when it opens: Open Shifts, Facilities & Grounds, Apparatus Checker, Incident Report, CG Staff. Each app signs people in itself. No tabs
- The Clinical tab moved to its own site, clinical.northcountryems.org (new repo `clinical`)
- Incident Report is a regular red button next to the Apparatus Checker (the Report tab is gone). No sign-in needed
- CG Staff button shows to everyone now and says "CG Staff only"; the CG Staff app itself only lets the command staff in (CG Staff 1.14 adds a CG Staff only box with a way back)
- Each button has the app's small icon above its name (files in the new `icons` folder: shifts, fng, apparatus, ir, cgstaff). apps.json sets them with `"icon"`
- The only sign-in left on the hub is in the (i) panel, for chiefs posting a notice. If you signed in there before, the hub still remembers you and passes your sign-in along to the other apps
- NCEMS OT button renamed Open Shifts and pointed at shifts.northcountryems.org (Derek renamed the app; the old overtime address forwards there)
- apps.json no longer has the clinical section or clinicalNotice

### v1.16
- CG Staff button now goes to https://cgstaff.northcountryems.org/ instead of the old github.io address (in apps.json and the built in fallback). Because it's a northcountryems.org address now, it also carries the sign in along, so CG Staff opens without typing

### v1.15
- Signing in from Operations now lands you back in Operations instead of the hub home
- Remembers who signed in. Next time it tries a quiet sign in, then goes through Microsoft without the account picker
- Links to other northcountryems.org apps (CG Staff, Facilities and Grounds, Overtime, EP Checker) carry `?login_hint=you@northcountryems.org` so those apps can sign you in without typing. CG Staff 1.9 and Facilities and Grounds 2.14 use it; Overtime needs Derek to add the same

### v1.14
- Security fix from the October 2026 audit: notices moved from Firestore (which anyone could write to) to the Cloudflare Worker, which only accepts posts from signed-in hub admins
- Notice text is cleaned before it shows in the popup, so a notice can't run code on crew phones
- iPhone: the bottom tab bar now runs to the bottom edge when there is no notice (no empty band under it)
- Hub version shows in the (i) panel; panel title now NCEMS Hub
- CG Staff button now also shows for k.reid@northcountryems.org
- Needs Worker 3.1 deployed first (adds `/notice`)

### v1.13
- Removed `admin.html` (old password page with the password in plain text). Push Notice stays in the (i) panel behind Microsoft sign-in for Doug, Derek and Bryce
- Header now reads NCEMS Hub (was NCEMS Field Reference); tab title NCEMS Hub
- Home button (house icon) in the header; tapping the logo or title also goes home (Clinical tab, scrolled to top)
- Clinical tab warning above Intubation: "For clinical reference only. Not to be used for patient care." Text lives in `apps.json` as `clinicalNotice`; set it to "" to hide it once approved
- Playwright smoke test: header, home button, warning from apps.json, hide when empty

### v1.12
- Buttons now come from `apps.json`, so adding or changing an app is a one file edit, no hub code change
- Last good `apps.json` is kept on the phone for no signal; built-in buttons stay as a final fallback
- Self update: the hub checks the live `HUB_VERSION` when it opens and when it comes back to the front, and shows a one tap refresh bar if there's a newer version
- Playwright smoke test: 10/10 (CG Staff shows only for command staff, apps.json edits show up, offline fallback, update bar)

### v1.11
- Operations tab: new BC / Chief section with a CG Staff button (https://emaildougb.github.io/cg-staff/) under Apparatus
- Only shows for command staff accounts in `CG_STAFF_EMAILS` (Doug, Derek, Dennis, Bryce, Chuck, Nick). Everyone else never sees it
- The CG Staff app checks the login again on its own, so the button is not the lock
- Playwright smoke test: button hidden for crew, shown for CG Staff, links correctly

### v1.10
- Operations tab: new Facilities section with a Grounds Tracker button (https://emaildougb.github.io/grounds-tracker/), between Apparatus and BC / Chief
- Grounds Tracker has its own Microsoft sign-in, so the link is protected even outside the 5142 gate
- Playwright smoke test: unlock with 5142, Grounds Tracker button shows and links correctly

### v1.8
- Added a line to the info panel: apps open in a Safari window; for full-screen, add them to the home screen individually
- jsdom smoke test: 5/5 pass

### v1.7
- Notice banner: smaller (38px), white centered text, tap it to expand the full notice in a popup
- Info panel now reads "contact Doug" and the email opens with subject line "NCEMS HUB APP"
- Ops access code (5142) resets every 2 hours, and re-locks when the app returns to foreground past that window
- Added manifest.json for clean standalone app-mode launch from the home screen
- NOTE on app mode: links to other apps open in an iOS Safari sheet, not full-screen — that's an iOS rule the hub can't override. Each app runs full-screen only when added to the home screen on its own.
- jsdom smoke test: 15/15 pass

### v1.6
- Removed swipe. Bottom tab bar now: Clinical (default) | Operations
- Operations tab locked with code 5142 — unlocks once, stays unlocked until the app fully closes
- Operations holds Incident Report, NCEMS OT, WAMBOchecker
- (i) info button top-right of header — credits Doug with a one-line note and a tap-to-email link (d.boyce@northcountryems.org)
- NOTE: 5142 lives in page source — placeholder gate only. Move to Firebase Auth for real protection (planned)
- jsdom smoke test: 20/20 pass

### v1.5
- Clinical + Quick Protocols cards now use the Intubation Guide's button style: tall forest-green gradient cards, big bold uppercase SF Mono titles, press-to-scale, no confirm on tap
- Ops/Apparatus buttons (Incident Report, NCEMS OT, WAMBOchecker) match the same family
- Coming Soon cards use a muted version of the same button shape
- SF Mono set as the hub's base font to match the clinical apps
- jsdom smoke test: 12/12 pass

### v1.4
- NCEMS round logo in header, iOS home-screen icon, and favicon
- Removed all emoji icons (the source of the garbling) — clean text + logo only
- Resized logo to web-friendly PNG (was a 2.5 MB / 3375px JPEG)
- Hardened swipe script for older iOS Safari
- jsdom smoke test: 12/12 pass

### v1.3
- Two swipe pages; clinical big-word cards; Quick Protocols separate section

### v1.2
- Full hub rebuild; admin notice banner; admin.html with login

### v1.1
- Config-driven APPS list; added NCEMS OT

### v1.0
- First build

## Notes

- Hosted in `apps` repo — never touches root URL
- iOS home-screen caching is handled by the update bar (v1.12). Only delete and re-add the icon if the bar never shows
- Each individual app still needs its own back button to `https://emaildougb.github.io/apps/`

Note 11/29/2026: rebuilt GitHub Pages after the account hold was lifted (no code change).
