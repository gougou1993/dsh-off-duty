# Off-duty Bell (dsh-off-duty)

A cheerful plugin that reminds you when it's time to clock off — and keeps a check-in calendar so you can watch your streak grow. Work hard, leave on time.

## Installation

### Option 1: Search & install in dsh-market (recommended)

If you already have the **dsh-market** plugin installed and configured, this is the easiest way:

1. Open DSH's **Plugins** page and go to **dsh-market** (the **Discover** tab).
2. Type the plugin name **Off-duty Bell** (or `dsh-off-duty`) in the search box.
3. Find the matching card, click **Install**, and confirm the source shown in the dialog.
4. Once installed, open its entry from the left sidebar.

> If the Discover tab has no plugin index yet, add one first: **Plugins** page → **Experimental plugins** → turn on **Custom plugin index** → **Discover** tab (next to **Installed**) → **Add index source**, then enter:
> ```
> https://gougou1993.github.io/gougou1993-dsh-plugin-index-repo/index.json
> ```
> An index source belongs to the current profile. Only use URLs you trust; the confirmation dialog shows the version's source (npm package and registry).

### Option 2: Command line (CLI / source environment)

If you run DSH from the command line, install it as a bundle into a profile (pnpm does the work under the hood):

```sh
dsh plugin --profile desktop add @oakzhong/dsh-off-duty
```

- Replace `desktop` with your profile name.
- For a specific version: `dsh plugin --profile desktop add @oakzhong/dsh-off-duty@1.0.11`.
- Then start with `dsh --profile desktop`; uninstall with `dsh plugin --profile desktop remove @oakzhong/dsh-off-duty`.

> Requires Node.js 24.22.3+ and DSH 0.2.x. The package declares `dsh.bundle`, so installation adds it to the profile's bundle list automatically.

## What you can do

- **Timed reminder**: set your off-work time (e.g. 18:00); as long as the plugin is enabled, a reminder pops up on time — no need to keep the panel open.
- **Weekdays only**: optionally remind Monday–Friday, stay quiet on weekends.
- **Custom messages**: write your own reminder lines (one per line); they rotate in order at a configurable interval.
- **Effects & sounds**: three animations (slide / fade / typewriter), two display modes (banner / full-screen overlay), and 6 sound presets (with preview).
- **Check-in calendar**: click **Clock off** to log the day with a confetti burst; forgot one? Backfill it on the calendar with a "make-up" marker.
- **Streak stats**: current streak, this month's check-ins and total count at a glance.
- **Preview anytime**: use **Test reminder** to see the effect without waiting for the clock.

## Getting started

1. Open **Off-duty Bell** from the DSH left sidebar.
2. Set your off-work time (HH:mm), optionally enable **Weekdays only**.
3. Edit the reminder messages, pick an animation and a sound, then click **Save settings**.
4. The reminder pops up on time; click **Clock off** to log your day.

> Settings and check-ins are stored locally — refreshing or restarting DSH won't lose them.

## Reminder settings

- **Messages**: a multi-line text box, one message per line; they rotate in order at an interval of 1–60 seconds. A few defaults are included ("Are you ready? Go go go! Off work?" etc.) and can be edited freely.
- **Animation**: slide in from left / fade in-out / typewriter.
- **Display**: top-right banner / full-screen overlay.
- **Sounds**: chord / bell / chime / marimba / electronic / off — 6 presets, no external audio files; click **Preview** to try one.
- **Just 5 more minutes**: dismiss the reminder to be reminded again in 15 minutes.

## Check-ins & backfill

- Click **Clock off** to log the day with a confetti animation.
- **Backfill**: if you forgot a day, click a past unchecked date on the calendar to backfill it (with confirmation). Backfilled days show a "make-up" badge and an orange dashed border, distinct from normal check-ins; hover to see the exact time. They count toward streak, monthly and total stats just like normal ones.
- The calendar shows the current month, with checked days highlighted and today outlined.

## Tips

- **Test reminder** / **Preview** show the animation immediately — no waiting.
- Reminders fire once a day; after you check in, no more reminders that day.
- Want to pause? Toggle reminders off with one click.
