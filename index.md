---
title: Day Kit privacy policy
---

# Privacy Policy — Day Kit

**Applies to:** Day Kit (`com.daykit.app.ai`), the AI build of Daykit, including all ten tools it
contains — Tasks, Notes, Lists, Focus, Habits, Journal, Spend, Bills, Meals and Countdown — their
home screen widgets, Gemini Nano planning, hand-off, its AppFunctions, and the optional on-device
Gemma model.

**This is the separate AI build.** The standard build (`com.daykit.app`) has no internet
permission at all and is covered by its own policy. The only difference between the two, as far
as this policy is concerned, is described under "The one network request" below.

**Last updated:** 11 November 2026

## The short version

Day Kit does not collect, transmit or share any personal data. There are no accounts, no
servers of ours, no analytics, no advertising and no third-party trackers. Everything you type
stays on your phone, including everything you type into the "Add anything" box — and everything
you say into a microphone, which is heard by the model on the phone and then deleted.

This build does have internet access, for exactly one purpose: downloading the optional language
model file when you ask it to. That request asks a public host for a file. It sends nothing about
you, and it never happens unless you tap Install.

## Gemini Nano, on your phone

On phones that have it (recent Pixel and Galaxy flagships), "Add anything" and "Plan with Gemini
Nano" are read by Gemini Nano through Android's AICore system service. AICore runs the model on the
device; Day Kit sends it your sentence and, for a hand-off, the screen text, and gets the answer
back on the phone. Day Kit itself makes no network request for this, and AICore only serves Day
Kit while it is on screen. If you allowed calendar access, "Plan with Gemini Nano" also gives Nano
the titles and times of your next seven days of events so it can pick a free time — read on the
phone, never stored by Day Kit and never sent anywhere. Calendar access is asked for only the first
time you ask it to schedule something, and Day Kit works without it.

## Hand-off and the accessibility service

Hand-off is off until you switch on "Day Kit hand-off" in Android's accessibility settings, after
Day Kit has shown you what it reads and you have agreed. When you then tap the accessibility button
or the "Hand off" shortcut, Day Kit reads the text on the screen of the app in front, once. It
asks Android for no accessibility events, so nothing is read in the background, and password fields
are never read. The text is held in memory while the hand-off sheet is open and used on the phone to
suggest tasks, bills and notes. It is not sent anywhere, not logged and not stored; only an item you
choose to save is kept, like anything else you type into a tool.

## The Gemini app (AppFunctions)

Day Kit offers four functions to Android's AppFunctions system: add a task, add a note, show what is
due on a day, and search your kit. Only system-trusted agents such as Google's Gemini app can call
them, and only after you connect Day Kit in that app and mention it ("@Day Kit …"). Then the agent
receives the result it asked for — for example today's tasks — and handles it under
[Google's privacy policy](https://policies.google.com/privacy). Day Kit adds only the task or note
the agent asked for, and a tool you switched off is never read or written.

## What Day Kit stores, and where

Each tool keeps its data in its own file inside the app's private internal storage, which only
Day Kit can read. A tool you have not enabled creates no file at all.

| Tool | What is stored |
| --- | --- |
| Tasks | Task titles, notes, due dates and times, priorities, repeat rules, completion times |
| Notes | Note titles, note bodies, colours, pin and archive state, edit timestamps |
| Lists | List names and the items on them, and which items you have ticked off |
| Focus | Timer settings and a log of completed focus sessions and breaks |
| Habits | Habit names, weekly targets, optional reminder times, and which days you ticked off |
| Journal | Whatever you write in a day's entry, the mood you choose, and the date of each entry |
| Spend | Expense amounts, categories, optional notes, dates, your monthly budget and currency |
| Bills | Bill names, amounts, billing cycles, due dates, payment history, reminder settings |
| Meals | What you plan to eat and on which day. Plans more than two months old are deleted automatically |
| Countdown | Event names, their dates, whether they repeat, and how much warning you asked for |

Day Kit also stores which tools you chose to show, whether the "Add anything" box is shown, and
which suggestions you hid, and — so the
walkthrough and the tips do not reappear — which of those you have already seen, which guides you
have opened, and whether you marked a guide helpful. That last answer stays on the device; Day Kit
has no way to send it anywhere. That is the whole list.

This data never leaves the device. Nothing in the table above is ever transmitted, and there is
no code path in the app that could transmit it.

If you install the language model, the model file itself is stored in the app's private storage
(about 2.0-3.7 GB depending on which one you choose). It is a fixed file, identical for every
user; it does not learn, adapt or record anything, and removing it in Settings → Assistant
deletes it.

## The "Add anything" box and the on-device model

The box at the top of the home screen takes a sentence and offers to turn it into a task, bill,
expense, list, habit, meal, note, journal entry or countdown.

**The sentence is read on your phone.** If you have not installed the model, a set of rules that
ship inside the app reads it. If you have, the model reads it — still on your phone, in this
app's own process, with no network involved. There is no API call, no server-side inference and
no remote logging in either case. That is the whole reason the model is a multi-gigabyte download
rather than a web request.

What you type is held in memory only while the box is open. It is not logged, not kept as a
history and not stored anywhere; if you close the box without saving, nothing is written at all.
When you do tap Save, what gets stored is the ordinary task, bill or expense it created, exactly
as if you had typed it into that tool yourself.

## Voice typing and the microphone

Every text field in Day Kit has a microphone. Nothing is recorded until you tap it.

- **When it records:** from the moment you tap the microphone until you tap it again, and never
  for more than thirty seconds. There is no wake word, no background listening, and nothing runs
  while the app is closed.
- **Where the audio goes:** into the app's memory, then into a single temporary file in the app's
  private cache, which the on-device model reads to write down what you said.
- **How long it is kept:** only until the words are written down. The file is deleted immediately
  afterwards, whether transcription succeeded or not. No recording is ever stored, and none is
  included in exports or backups.
- **Where it is sent:** nowhere. The model runs on your phone; there is no speech service, no
  cloud recognition and no upload of any kind.
- **Silence:** a recording that is too short or too quiet is discarded before the model sees it,
  so a microphone tapped by accident produces nothing rather than an invented sentence.
- **The words themselves:** go into the text field you were in, where you can edit them. In the
  "Add anything" box they are then filed like anything typed — only after you confirm.

The microphone permission is optional. Refuse it and everything except voice keeps working. The
standard Daykit build has no microphone permission at all.

## The one network request

Settings → Assistant offers to install a Gemma language model. Choosing one downloads a file from
Google's public model host on Hugging Face (`huggingface.co`), which is where Google publishes the
on-device conversions of those models.

- It is an ordinary HTTPS file download. The request carries no account, no identifier of yours
  and no content from the app — only which file is wanted and, if you resume an interrupted
  download, how much of it you already have.
- It happens only when you tap Install, and never in the background.
- Nothing is uploaded at any point.
- The host will see your IP address, as it would for any download; its handling of that is
  covered by [Hugging Face's privacy policy](https://huggingface.co/privacy) and
  [Google's](https://policies.google.com/privacy), not ours.
- Once the file is on your phone the network is not used again. The model works in aeroplane mode,
  and so does the rest of the app.

If you would rather the app had no network permission at all, install the standard Daykit build
instead. It has the same ten tools and the same "Add anything" box, read by the built-in rules.

## Data Day Kit does not collect

No name, email address, phone number, contacts, location, photos, files outside its own storage,
advertising identifier, device identifier, installed-app list, usage analytics or crash telemetry.

## Permissions and why they are requested

| Permission | Why |
| --- | --- |
| `POST_NOTIFICATIONS` | To show the reminders you set up in Tasks, Focus, Habits, Journal, Spend, Bills, Meals or Countdown. Optional — Day Kit is fully usable if you decline. |
| `RECEIVE_BOOT_COMPLETED` | Android clears scheduled alarms when the phone restarts. This lets Day Kit put your reminders back, and lets a home screen widget refresh after a reboot. |
| `WAKE_LOCK` | Declared by the Android library that powers the home screen widgets. It lets a widget finish redrawing. |
| `ACCESS_NETWORK_STATE` | Declared by the same widget library. Day Kit never sets a network condition on a widget update. |
| `INTERNET` | Only to download the optional language model, when you ask for it. See "The one network request" above. |
| `RECORD_AUDIO` | Only while you have tapped a microphone in a text field. Optional, and asked for the first time you tap one. See "Voice typing and the microphone" above. |
| `READ_CALENDAR` | Only for "Plan with Gemini Nano" scheduling, asked for the first time you ask it to schedule something. Read on the phone; never stored or sent. Optional. |
| AICore (`aicore…BIND_SERVICE`) | To use Gemini Nano, which runs on the device. |
| Accessibility service | Hand-off. Off until you switch it on; reads the screen only when you tap. See "Hand-off and the accessibility service" above. |

Only `POST_NOTIFICATIONS`, `RECORD_AUDIO` and `READ_CALENDAR` show a prompt, and each is asked for
only when you first use the feature that needs it. None of these grants access to anything you have
written.

**This build does declare `INTERNET`**, and you should hold us to what it is for. It is used by
one function in the app — the model downloader — and by nothing else. No tool, widget, reminder or
export makes a network request. If that guarantee is not good enough for you, the standard Daykit
build does not declare the permission at all, which means Android itself enforces the promise
rather than us.

## Home screen widgets

Each tool offers a widget, and there is one more that shows your whole kit — one line per tool
you switched on. A widget reads the same on-device files the app does and draws them on your home
screen; some can also tick a task, habit or shopping item off, or start and pause the focus
timer. Nothing about a widget sends data anywhere. Anyone who can see your home screen can see
what a widget shows, so choose what you put there accordingly — the Journal widget in particular
shows the first line of today's entry.

## Saving a copy, including to Google Drive

Settings → Your data can write everything out as one JSON file. You choose where it goes, either
through Android's own save dialog or by handing the file to another app — Google Drive, Gmail, a
file manager.

**Day Kit does not upload anything in either case.** The file is written to your device, and
the app you choose does whatever it does next under your own account. Day Kit never sees a Google
account or a password, and we never receive a copy. A file shared this way is covered by that
app's own privacy policy, not ours.

## Backups

Android's own backup system (Google Backup and device-to-device transfer) is enabled so that your
data survives a phone upgrade. That transfer is performed by Android, not by us, and is governed
by [Google's privacy policy](https://policies.google.com/privacy) and your device backup settings.
You can turn it off in Android Settings → System → Backup. We never receive a copy.

## Deleting your data

Settings → Assistant removes the downloaded model file. Each tool can delete its own data from
its Settings screen. Hiding a tool from the home screen
does *not* delete anything — that is deliberate, so a mis-tap cannot lose your work; use the
tool's own delete action for that. Uninstalling Day Kit removes everything from the device.
Because we never receive your data, there is nothing for us to delete on our side.

## Children

Day Kit is a general-purpose productivity tool, is not directed at children, and collects no
data from anyone, including children.

## Changes to this policy

If this policy ever changes, the updated version will be published at the URL listed on the Play
Store listing, and the "last updated" date above will change.

## Contact

Questions about this policy: open an issue at
[github.com/sandeepvijayarao09/daykit-privacy](https://github.com/sandeepvijayarao09/daykit-privacy/issues).
