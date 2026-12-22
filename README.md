# Headroom

**A small floating cloud for Windows that catches stray thoughts while you work, so you can stay on the thing in front of you.** Press a hotkey, type the thought, press Enter. Look at it at the break.

### [Download for Windows](https://github.com/gmiqbal/ParkThatThought/releases/latest/download/ParkThatThought-Setup.exe) &nbsp;·&nbsp; [Get the Android app](https://github.com/gmiqbal/ParkThatThought/releases/download/android/Headroom.apk) (early version)

Free and open source. Windows 10 or 11, about 40 MB, no admin rights. No sign-up: connecting Google is optional.

<img src="docs/list.png" width="860" alt="The Headroom list in dark and light, side by side, with tagged notes, steps, deadlines and a focus round running">

## What it does

| | |
|---|---|
| **Catch thoughts** | [Quick note](#park-a-thought) from any app · [a list with steps, stars and deadlines](#the-list) · [links between notes](#links-and-shorthands) · [files, screenshots and links](#files-screenshots-and-links) · [search everything you ever parked](#thought-history) |
| **Plan the day** | [Google Calendar in a three-day view](#your-calendar) · [weather by the hour](#weather) · [next meeting on screen, with Join](#next-meeting-always-in-view) · [camera and mic check](#camera-check) · [reminders](#reminders) |
| **Protect focus** | [Focus timer on the cloud](#focus-rounds) · [app blocker](#block-distracting-apps) · [check-ins](#check-ins) · [noise or your own music](#background-sound) · [your stats](#your-stats) |
| **Look after yourself** | [I feel off](#i-feel-off), for when something is wrong and you can't name it · [water and eye breaks](#water-and-eye-breaks) |
| **On your phone** | [Android app](#android-app) with the same notes, steps, stars and reminders · [sync through your own Google Drive](#sync-through-your-google-drive) |

**On this page:** [Who it's for](#who-its-for) · [The tour](#the-tour) · [Install](#install) · [Keys and clicks](#keys-and-clicks) · [Privacy](#privacy) · [Updating](#updating) · [Uninstall](#uninstall) · [Questions](#questions) · [Run from source](#run-from-source) · [Support](#support) · [License](#license)

## Who it's for

- **People with ADHD or time blindness.** The thought gets caught before it pulls you away, and the timer and next meeting stay in view.
- **Anyone who works in focus sessions:** students, researchers, programmers, writers.
- **People who share a screen or an office.** The cloud shows only a number, the quick note never shows your other notes, and the app is hidden from screen shares and screenshots.

It isn't a full task manager. It's the place a thought goes so you can keep working.

**Why I made it.** I was in grad school, juggling courses, a research project, chores and hobbies. While I worked on one thing, thoughts about the others kept showing up. Acting on one might take five minutes, but getting my focus back took much longer. I wanted a place to drop the thought in two seconds and trust it would be there at the break. Everything else grew from that idea.

## The tour

### Park a thought

Press **Ctrl+Alt+P** in any app, type, press **Enter**. You're back where you were. End it with `@3pm` and you get a reminder. The box never shows your other notes.

Add a tag if it helps: **urgent**, **distraction** (it came from outside), **itch** (feels urgent, can wait), **lift**, **drain**, **idea**, or one of your own.

<img src="docs/demo.gif" width="560" alt="A thought is typed in the quick note box, parked with a 3:00 PM reminder, then shown in the list">

<img src="docs/quick-note.png" width="480" alt="The quick note box with a thought typed in and the urgent tag picked">

### The list

Click the cloud or press **Ctrl+Alt+L**. Each thought ends as **Done**, **Later** or **Let go**. **Ctrl+Z** undoes, and nothing is ever hard deleted.

**Steps.** Hover a note and press **+** to break it down. Enter adds the next step, and steps can go three levels deep. Drag them, or use **Alt+Right** and **Alt+Left** to move them in and out.

<img src="docs/steps.png" width="420" alt="A note called Conference talk split into steps, some done, with deadlines and a focus round running on one step">

**Starred.** Star what matters today and it shows in a Starred tab, whichever list it lives in.

<img src="docs/starred.png" width="420" alt="The Starred tab gathering four notes from Inbox, Work, Study and Home, each showing where it came from">

**Deadlines.** The calendar button on a note sets Today, Tomorrow, Next week or any day. It turns red once it's due.

**Focus on a note.** Press **▶** on a note to start a focus round on it. The note keeps count of its rounds and time.

### Links and shorthands

**Links.** Type `[[` in a note to pick another note and link to it. Click the link to open that note. Web links open in your browser.

**Shorthands.** Give a note a short key, such as `dd`. Then type `dd.write email` anywhere you add a thought, and "write email" lands as a step under that note. Set one by right-clicking a note, or in **Settings > Controls > Shorthands**.

### Files, screenshots and links

Drag a file, link or piece of text onto the cloud and let go. For a screenshot, press **Win+Shift+S**, then **Ctrl+V** in the quick note. Pictures you copy from apps such as WhatsApp paste in as pictures.

<img src="docs/drop-cloud.png" width="450" alt="After a PDF is dropped on the cloud, a bubble asks whether to keep the file and its name, just the file, or just the name">

<img src="docs/drop-shelf.png" width="420" alt="Files and a picture kept on notes in the list, shown as small tiles under each note">

Files are copied into the app, so the note still works if the original moves. (Folders are linked, not copied.) Drag a file back out, or use its copy button to paste it into a chat or email.

### Thought history

Every thought you park is kept. **Browse history** searches by date, tag and what became of it.

<img src="docs/history.png" width="560" alt="The history window: past thoughts with search, dates, type and outcome">

The sparkle button copies your last 7 days, 30 days or everything as a question you can paste into any AI chat, to look for patterns. Nothing is sent until you paste it.

<img src="docs/ai.png" width="480" alt="The sparkle menu open over the list, with choices to copy 7 days, 30 days or everything for an AI chat">

### Your calendar

Connect Google Calendar and press **Ctrl+Alt+C** for a three-day view in your own event colors.

<img src="docs/calendar-bar.png" width="690" alt="Three days of events side by side with the weather and the meeting bar">

- **Add:** click **+**, then type a time like `4:10 pm` or a length like `1h 20m`. Pick the calendar, color and up to five reminders.
- **Change:** drag an event to move it. Click it to edit, copy or delete it, or to copy its meeting link.
- **Instant meet** opens a new Google Meet in one click.
- Move up to a year back or ahead. All-day events sit in a strip on top.
- Events marked **Free** show in the view but don't count as your next meeting.
- If one calendar fails to load, the app names it and the rest still update.

### Weather

Type your city in **Settings > Calendar** and the three-day view shows the high and low, rain chance, UV, sunrise and sunset. Hover an hour for its details. It comes from [Open-Meteo](https://open-meteo.com/), needs no account, and stays off until you type a city.

### Next meeting, always in view

A small bar shows the current or next meeting with a countdown. Keep it on the taskbar, let it float, or shrink it to a pill under the cloud (**Settings > Calendar > Meeting bar > Placement > Under cloud**).

<img src="docs/meeting-pill.png" width="146" alt="A small pill under the cloud: in 8 minutes, 11:00 AM, with a Join button">

**Join** appears 10 minutes before. A quiet note also comes up 30, 10 and 5 minutes before. It makes no sound and doesn't take your keyboard.

<img src="docs/meeting-heads-up.png" width="367" alt="A heads-up beside the cloud: Team planning in 10 minutes, at 11:00 AM">

### Camera check

See yourself, test your mic with a five-second recording and test your speaker before you join. Click the camera button, or right-click the cloud and pick **Camera check...**. It can also take a daily photo and turn the photos into a timelapse video.

### Reminders

Click the bell on a note, or press **Alt+R** while you type, and write `20m`, `in 1 hour` or `at 3:30 pm`. Reminders can repeat daily, on weekdays, weekly, on days you choose, or monthly. The card waits until you stop typing before it appears, and you can snooze it.

<img src="docs/reminder.png" width="556" alt="A reminder card for a note, with snooze choices, Done and Stop reminder">

### Focus rounds

Press **Focus**, or type an exact length such as `7:20`. The time runs around the outline of the cloud, so you can see how much is left without reading a number.

<img src="docs/focus-round.png" width="484" alt="A 25-minute focus round starting: a card asks what you are working on, and the cloud counts down inside a glowing ring">

At the end, a card lists the apps you used. Mark the ones that were a distraction, and it works out your real focus time.

<img src="docs/session-card.png" width="485" alt="The end-of-round card: 50 minutes focused, 5 thoughts parked, and the apps used, with one marked as distracting">

### Block distracting apps

Pick apps from a list, choose 25, 50, 90 minutes or any length, and they stay closed. You can also block them in every focus round. If you need one, press and hold the cloud to open it for 3, 5 or 10 minutes. While your mic or camera is in use, nothing gets closed.

<img src="docs/app-blocker.png" width="640" alt="App blocker settings with Steam and Discord ticked and blocking on in every focus round">

### Check-ins

Every 45 minutes by default, a small card asks how it's going. Answer with one number key. It stays quiet in calls, full screen apps and presentations. Change the timing, pause it, or shrink it to a dot.

<img src="docs/check-in.png" width="499" alt="A check-in card: lunch starts in 1h 38m, want a focus round before then?">

### Background sound

Brown, pink and white noise, each with its own volume, or a folder of your own music. It can play only while you focus.

<img src="docs/sound.png" width="420" alt="The sound menu open during a focus round, with brown noise playing at medium volume">

### Your stats

When you focus best, your longest run, what became of your thoughts, and how often you tried to open a blocked app. It's all worked out on your PC.

<img src="docs/stats.png" width="640" alt="Your stats: thoughts parked, hours focused, a calendar of active days and the best hours to focus">

### I feel off

Something is wrong, but you can't say what. Press **Ctrl+Alt+H**, or right-click the cloud and pick **I feel off**.

1. Pick what fits: your body, the feeling, what's pulling at you, what set it off.
2. Breathe for 30 seconds, or skip it.
3. Write down what's on your mind and pick one thing. The rest goes to your list.

<img src="docs/feel-off.png" width="700" alt="The I feel off window with tags picked for body, feeling, pull and cause, and a one-line summary underneath">

You get a small plan: look after your body first, then 5, 10 or 15 minutes of work. **Start** runs it. Later it asks if you feel better.

<img src="docs/feel-plan.png" width="700" alt="A four-step plan ending in a 10-minute work block, with Do it anyway and Start buttons">

These check-ins stay on your PC. This is a way to get unstuck, not medical care.

### Water and eye breaks

A small icon peeks out to remind you to rest your eyes every 20 minutes and drink water every 40. Clicks pass straight through it.

<img src="docs/peek.png" width="165" alt="A small cup peeking out from behind the cloud with the words Sip of water?">

### Android app

The same notes on your phone: tabs, steps, stars, tags, deadlines, photos and reminders with an alarm. A floating bubble opens the list over any app. Hold it to add a thought. There's a focus timer too.

**This is an early version (0.8).** It isn't on the Play Store, so you install it yourself. It needs Android 11 or newer.

1. On your phone, open the [Android app download](https://github.com/gmiqbal/ParkThatThought/releases/download/android/Headroom.apk) (about 25 MB).
2. Android asks you to allow installs from your browser. Allow it and open the file.
3. Sign in with the same Google account you connected on the PC.

It checks GitHub for its own updates. The calendar, app blocker and I feel off are on Windows only for now.

### Sync through your Google Drive

Pressing **Connect with Google** in **Settings > Calendar** turns on the calendar and note sync together. Your notes, tabs, settings and the photos on your notes (up to 20 MB each) are copied to a hidden app folder in **your own** Google Drive. That is how your phone and a second PC get them. The app can't see your other Drive files.

The files on your PC stay the main copy, so everything works offline. Other attached files, camera check photos, music and thought history stay on each PC.

**Google shows a "Google hasn't verified this app" page** when you sign in, because its review of Headroom isn't finished. To go on, click **Advanced**, then the **Go to** link. To stop syncing, press **Disconnect** in **Settings > Calendar**.

### Make it yours

Light, dark or follow Windows. Change the cloud's shape, style and size, and every hotkey.

<img src="docs/settings-appearance.png" width="640" alt="Appearance settings with light and dark themes, colors and cloud shapes">

### An older video

This two-minute intro was made when the app was called Park That Thought. The look has changed and the newer features aren't in it, but the idea is the same.

https://github.com/user-attachments/assets/a64c7b7c-dccb-46dc-8da6-4e4af4c51c2d

## Install

1. **[Download the installer](https://github.com/gmiqbal/ParkThatThought/releases/latest/download/ParkThatThought-Setup.exe)** and open it.
2. If Windows shows a blue box, **"Windows protected your PC"**, click **More info**, then **Run anyway**.
3. The cloud appears on the right edge of your screen, and a short tour starts.

You don't need admin rights or Python. It adds a Start menu entry and a desktop icon, and starts with Windows. If you can't find the cloud, double-click the desktop icon.

**Why the blue box?** Windows shows it for apps that aren't signed with a paid yearly certificate, and this free app doesn't have one. You can check it yourself:

- All of the app's code is in one file, [parking_lot.py](parking_lot.py).
- The installer is built from this code and attached to each [release](https://github.com/gmiqbal/ParkThatThought/releases).
- It installs only in your user folder and never asks for admin rights.

If you'd rather not run it, [run it from source](#run-from-source).

## Keys and clicks

You can change the hotkeys in **Settings > Controls**.

| Do this | What happens |
|---|---|
| **Ctrl+Alt+P** | Quick note |
| **Ctrl+Alt+L**, or click the cloud | Open the list |
| **Ctrl+Alt+C** | Open the calendar |
| **Ctrl+Alt+H** | I feel off |
| Scribble the mouse left and right | Open the list |
| Drag something onto the cloud | Save it as a note |
| Right-click the cloud | Everything else, settings included |
| Press and hold the cloud | Open a blocked app for a few minutes |
| **Alt+R** while typing a note | Add a reminder |
| **Alt+Right** / **Alt+Left** on a step | Move it in or out |
| `[[` in a note | Link to another note |
| **Ctrl+Z** | Undo |

## Privacy

There are no ads and no tracking, and I don't run a server, so your notes never come to me. **Unless you connect Google, your notes stay on your PC.**

This is what the app talks to, and when:

| Service | What it gets | When |
|---|---|---|
| **GitHub** | A check for a newer version, and the download | Every few hours. You can turn it off |
| **Google Calendar** | Requests to read your events, and the events you add, change or delete | Only if you connect Google |
| **Google Drive** | A copy of your notes, tabs, settings and note photos, in a hidden app folder in your own Drive | Only if you connect Google |
| **Open-Meteo** | The city you typed and its location | Only if you type a city |
| **ntfy.sh** | "Break's over" and "Focus session done" messages, without your notes | Only if you turn on phone alerts |

- **One exception for phone alerts.** If you also set up the optional phone page (a script in your own Google account), its reminders go through ntfy.sh with the note's title. Anyone who knows your ntfy topic name can read those messages, so keep the name private.
- **Google sign-in** is stored encrypted for your Windows account. **Disconnect** removes it from the PC. Copies already in Drive stay there until you delete them in Google Drive's settings, under **Manage apps**.
- **Calendar events** are kept in memory only and never written to disk.
- **I feel off** check-ins and camera check photos never leave your PC.
- **Screen shares and screenshots** don't show the app, unless you switch that off.

Your data is in `%LOCALAPPDATA%\ParkThatThought\parking_lot_data`. More in the [privacy policy](https://gmiqbal.github.io/ParkThatThought/privacy.html).

## Updating

The app checks for a new version every few hours. It installs it while you're away from the PC, never during a focus round. To update now, right-click the cloud and pick **Restart / update**. To turn this off, go to **Settings > About > Update automatically**.

## Uninstall

Go to **Windows Settings > Apps > Installed apps > Headroom > Uninstall**. Your notes stay in case you come back. To delete them too, press **Win+R**, paste `%LOCALAPPDATA%\ParkThatThought`, press Enter and delete that folder.

## Questions

**Is it really free?** Yes, all of it. It may ask once in a while if you'd like to buy me a coffee. Pick **Don't ask again** and it stops.

**Do I need a Google account?** No. You only need one for the calendar, for sync and for the Android app.

**Does it work on a Mac or Linux?** Not properly. It runs from source, but some parts only work on Windows.

**I installed it and nothing appears.** Double-click the desktop icon. If there's still no cloud, look for `error.log` in `%LOCALAPPDATA%\ParkThatThought\parking_lot_data` and [open an issue](https://github.com/gmiqbal/ParkThatThought/issues) with what it says.

**My antivirus complains.** New unsigned apps sometimes set off false alarms. Please [open an issue](https://github.com/gmiqbal/ParkThatThought/issues) with the name of the antivirus and the message.

**A hotkey does nothing.** Another app is probably using it. Pick a different one in **Settings > Controls**.

**Why do the files say ParkThatThought?** That was the app's name until version 1.7.3. Your notes and settings carried over.

## Run from source

You need Python and Git.

```
git clone https://github.com/gmiqbal/ParkThatThought.git
cd ParkThatThought
pip install -r requirements.txt
python parking_lot.py
```

Run `git pull` to update. Run this way, your notes are kept beside the script. It uses PySide6 for the windows and pynput for the hotkeys.

## Support

If it helps you, a coffee or a star on this page helps me keep going. Bugs and ideas go in [issues](https://github.com/gmiqbal/ParkThatThought/issues).

[![Buy me a coffee](https://img.shields.io/badge/Buy%20me%20a%20coffee-FFDD00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/gmiqbal)

## License

[MIT](LICENSE). Made by G M Iqbal Mahmud.

The installer includes Qt for Python and pynput (LGPL v3) and FFmpeg (LGPL 2.1 or later). The full texts are in **Settings > About > Open source parts > View**.
