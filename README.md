# Screen-Free Life

**Attention Studio · Personal Productivity Collection**
Take control of your time. Protect your attention. Build better routines.

Screen-Free Life helps you plan enjoyable offline activities and make good use of your free time. It isn’t about rejecting technology. It’s about a healthy balance between time on screens and time away from them. The app is one file, `screen-free-life.html`, which you open in your web browser. It needs no installation, account or internet connection.

---

## Getting started

1. Save `screen-free-life.html` somewhere easy to find, for example your Documents folder.
2. Double-click it. It opens in your default browser.
3. The welcome guide offers the **starter activity library**: 36 activities across nine categories, each with materials. It also asks how many offline activities you’d like each week. You can load **sample data** to see the app in use. Sample entries are labelled “Sample” and can be removed in one click.
4. Bookmark the page so you open the same file each time. Your data belongs to this file in this browser (see “Your data and backups” below).

Supported browsers: recent versions of Chrome, Edge, Firefox and Safari on desktop, tablet or phone.

---

## User guide

### Dashboard
- **Today’s plan**, with a tick to mark each activity done.
- **This week’s goals**: offline activities and time offline compared with your weekly targets.
- **Coming up**: the next 7 days.
- **Reading**: books in progress, with page progress.
- **Active challenges**, with a tick for today.
- **Recently completed** activities.

### Activity Library
A searchable catalogue in nine categories:
- Outdoor activities
- Creative activities
- Reading
- Personal development
- Social activities
- Home activities
- Physical activities
- Relaxation
- Learning

Each activity has a name, description, estimated duration, category, indoor or outdoor, solo or group, and any materials needed.
- Filter by category, place, company or length. Search names, descriptions and materials.
- **Plan it** adds an activity to your planner, already filled in.
- Add, edit and delete activities. Deleted starter activities can be restored.

### Weekly Planner
A seven-day view of the week:
- **Select a day** by its heading, or use **+ Add** in any column.
- Each plan has an activity (from the library or typed in), a day, a **preferred time**, an **estimated duration**, a category, **notes**, and an optional hobby it counts towards.
- **Tick** a plan to mark it complete. When editing, you can record how long it actually took.
- **Reschedule** in the edit dialog with **Next day**, **Next week** or **Today**, or choose any date. On a computer you can also drag a plan to another day. Moves can be undone.
- **Remove** a plan, with undo.
- **Copy last week’s plan** when a week is empty.
- **Weekly overview**: plans, plans done, time offline, the share of due plans completed, and a bar showing planned time by category.

### Screen-Free Challenges
Optional, short experiments. Tick off each day you manage it.
- Suggestions: **phone-free morning**, **reading every day**, **outdoor time**, **screen-free evening**, **weekend offline activities** (Saturdays and Sundays only) and **creative activity week**.
- **Custom challenges** of 7, 14, 21, 30 or any number of days, every day or weekends only, with an optional number of days needed to complete it.
- Tick or untick any past day. Missed days never restart a challenge. Run several at once, end one early, edit or delete.

### Reading List
- Add books with **title**, **author**, **status**, **total pages**, **start and finish dates**, a **rating** (1–5 stars) and **notes**.
- Statuses: Reading, **Wishlist**, Finished, Paused, Not finishing. Wishlist books have a **Start reading** button.
- **I’m on page** updates your progress and records the pages read that day. Reaching the last page offers to mark the book finished.
- Filter by status and search titles and authors. The header shows books in progress, books finished this year, pages read in the last 30 days, and the wishlist size.

### Hobbies
For each hobby: name, category, **personal goal**, optional **weekly time goal** and **notes**.
- **Log time** for a session (date, minutes, note), or link planned activities to the hobby. Completed planner items count automatically.
- Each card shows **time invested**, the last 30 days, the **last session date** and progress towards the weekly goal.

### Insights
For the last 4 weeks, 12 weeks or 6 months:
- **Offline activities completed** and **time invested**, both per week and compared with your goals.
- **Weekly planning completion**: the share of due plans you completed.
- **Reading progress**: pages per week, and books finished.
- **Most popular categories** and **challenge progress**.
- **Time by hobby**.

These describe your own records. They don’t measure wellbeing, and less screen time doesn’t by itself guarantee any change in mental health.

### Settings
- **Weekly goals**: activities and minutes per week.
- **Categories**: add, rename, change the icon, or delete. Items move to the category you choose.
- Theme (light, dark or match your device), five colour palettes (white, light pink, light purple, light sage and light teal), page tips and the welcome guide.
- Backup and restore, sample data, and reset.

---

## Feature summary

- 36 starter activities in nine categories, with materials, place and company; search and filters; add, edit and delete
- Seven-day planner with times, durations, notes, completion, skipping, rescheduling by dialog or drag, removal and undo
- Weekly overview with goal progress and category mix; copy last week
- Six suggested screen-free challenges plus custom ones, including weekend-only challenges
- Reading list with statuses, wishlist, pages and daily page tracking, dates, star ratings and notes
- Hobby tracker with time invested from logs and linked plans, last session, goals and notes
- Insights: completed activities, time, planning completion, reading, categories, challenges, hobbies
- Weekly goals and custom categories
- Light and dark themes, responsive from phone to desktop, full keyboard support, screen-reader labels
- Optional, clearly labelled sample data; JSON backup and restore (replace or merge); reset with typed confirmation
- Works offline from a single file. No accounts, tracking, analytics or network requests.

---

## Your data and backups

**Where it’s stored.** Everything you enter is saved inside your browser on this device, in the browser’s built-in database (IndexedDB). If that isn’t available, the app uses the browser’s local storage instead. Settings → Your data shows which one is in use. Nothing is ever sent over the internet.

**When data can be lost.**
- Clearing your browser’s history or site data can delete it.
- Private or incognito windows delete it when closed.
- Another browser, another device or another user profile won’t see it.
- Moving or renaming the HTML file may make some browsers treat it as a new app with no data.
- If the browser blocks storage entirely, a warning appears at the top of every page. Your changes then last only until you close the tab.

**Back up regularly.** Go to Settings → **Export backup**. A file named like `attention-studio-screen-free-life-backup-2026-12-09.json` is saved to your downloads folder. Keep it somewhere safe. The app reminds you if your last backup was more than two weeks ago.

**Restoring or moving to another device.** Open Screen-Free Life on the new browser or device, go to Settings → **Import backup** and choose your file. You’ll see what it contains before anything changes. Then pick:
- **Replace**: your current data is replaced with the backup.
- **Merge**: the backup is added to what’s there. Where the same record is in both, the most recently edited version is kept.

Files from other apps, including other Attention Studio apps, and damaged files are rejected without changing anything.

**Starting over.** Settings → **Reset all data** deletes everything after you type “Screen-Free Life” to confirm.
