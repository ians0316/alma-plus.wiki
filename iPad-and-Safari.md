# iPad and Safari

Alma+ works in **Safari on iPad** (and iPhone and Mac) on the Alma website, through the free **Userscripts** app. There's no app to build and nothing to re-install.

## Set it up
1. Install **Userscripts** from the App Store (free).
2. Open **Settings → Apps → Safari → Extensions → Userscripts**, turn it on, and allow it on `getalma.com` (or All Websites).
3. Open the Userscripts app once and choose a folder for scripts (iCloud Drive is fine).
4. In Safari, open the [Alma+ Safari script](https://raw.githubusercontent.com/ians0316/alma-plus/main/ipad/alma-plus.user.js). Tap the puzzle icon in the address bar → **Userscripts** → **Install**.
5. Open Alma. You'll see the Alma+ icon in Alma's top bar.

If step 4 doesn't show **Install**: download `alma-plus.user.js` from the [latest release](https://github.com/ians0316/alma-plus/releases/latest) and save it into the Userscripts folder in the Files app.

## What works
| Feature | Safari on iPad |
|---|---|
| Your own tasks, backup and restore | ✅ |
| Today dashboard, New & Updated Assignments, Recently Updated Grades | ✅ |
| Calendar dots, official school calendar, Google Calendar buttons, .ics export | ✅ |
| Class tabs, Gradebook, Grade Calculator, update times, GPA | ✅ |
| Attached files, links, My notes | ✅ |
| My Classes and extra tabs, top bar search and mail | ✅ |
| Settings | ✅ the Alma+ icon in Alma's top bar |
| Night-before reminder, new grade alerts | ✅ pop up inside Alma when you open it |
| Send tasks to Notion & Google Calendar | ❌ needs [[Alma Sync]] on a Mac |

## Good to know
- **iPad notifications:** Safari scripts can't send them, so reminders and grade alerts appear in the top right of Alma when you open it (the reminder shows if you open Alma within 3 hours after reminder time). For real notifications any time, use [[Alma Sync]]'s Google Calendar alerts.
- **Home Screen web apps don't work.** A page added with "Add to Home Screen" opens without Safari extensions, so Alma+ can't load there. Use a Safari tab instead: press and hold the Alma tab → **Pin Tab**, or add Alma to your Safari **Favorites**.
- **Your data is separate from Chrome.** Tasks start empty on the iPad. To move them: **Back up tasks** on the Mac, AirDrop the `.json` file, then **Restore tasks** on the iPad.
- **Updates:** Userscripts checks for a new version of the script; you can also re-install it from the link above.
