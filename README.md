<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/brand/aster-symbol.svg">
    <img src="assets/brand/aster-symbol-ink.svg" alt="" width="64">
  </picture>
</p>

<h1 align="center">Aster</h1>

<p align="center">
  <b>Quiet, on-device voice dictation for macOS.</b><br>
  Hold a shortcut, speak, and text appears at your cursor.<br>
  No account, no cloud, recordings never stored.
</p>

<p align="center">
  <a href="https://github.com/tharunS123/Aster/releases/latest"><img src="https://img.shields.io/github/v/release/tharunS123/Aster?label=beta&color=111111" alt="Latest beta"></a>
  <img src="https://img.shields.io/badge/macOS-26%2B-111111?logo=apple&logoColor=white" alt="macOS 26 or later">
  <img src="https://img.shields.io/badge/Apple%20silicon-only-111111" alt="Apple silicon only">
  <img src="https://img.shields.io/badge/runs-on%20device-2e7d32" alt="Runs on device">
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/screenshots/onboarding-1-dark.png">
    <img src="assets/screenshots/onboarding-1-light.png" alt="Aster's welcome window: 'Speak. It's written.' Aster turns your voice into text in the app you're already using. Recognition runs on this Mac." width="560">
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/screenshots/pill-listening-dark.png">
    <img src="assets/screenshots/pill-listening-light.png" alt="The listening pill: a red waveform that moves with your voice" width="182">
  </picture>
  &nbsp;&nbsp;&rarr;&nbsp;&nbsp;
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/screenshots/pill-inserted-dark.png">
    <img src="assets/screenshots/pill-inserted-light.png" alt="The inserted pill: a check mark, the dictated text 'Let's move the review to Thursday…', and the word INSERTED" width="314">
  </picture>
</p>

<p align="center"><sub>Hold ⌥ Space and speak; let go and the text lands at your cursor. Real app screens, rendered offscreen with sample data.</sub></p>

<p align="center">
  <a href="#install">Install</a> ·
  <a href="#what-it-does">Features</a> ·
  <a href="#privacy">Privacy</a> ·
  <a href="#known-limitations">Limitations</a> ·
  <a href="#feedback-and-support">Feedback</a> ·
  <a href="https://aster-local.vercel.app/">Website</a>
</p>

> **Public beta.** Aster is signed with its own certificate and is **not notarized** (there is no Apple Developer ID), so macOS needs one extra step the first time you open it. It runs on Apple silicon Macs with macOS 26 or later. It has been tested on the developer's Mac only. Insertion into other apps is reported by the developer and not yet recorded app by app.

This repository holds Aster's downloads, documentation and issue tracker. The source code is kept private; see [LICENSE](LICENSE).

## Install

Requirements: macOS 26 or later on an Apple silicon Mac. Intel Macs are not supported.

1. Download `Aster-<version>.dmg` from the [latest release](https://github.com/tharunS123/Aster/releases/latest), open it, and drag **Aster** to **Applications**.
2. Open Aster. macOS says it can't verify the developer, because the build isn't notarized. Click **Done** (not *Move to Trash*).
3. Open **System Settings › Privacy & Security**, scroll to the message about Aster, and click **Open Anyway**, then confirm.
4. Follow the welcome window: allow the microphone, turn on Aster under Accessibility, and choose your shortcut (**⌥ Space**, hold to talk).
5. In its last step, click **Download (574 MB)** for Whisper turbo, once. Dictation needs it. It's also in **Settings › Models**.

Each release note lists the DMG's SHA-256, so you can check your download with `shasum -a 256 Aster-<version>.dmg`.

### Updating

Aster updates itself. Once a day it asks GitHub whether a new version is out, downloads it, and installs it when you click **Restart to Update** or quit, never while you dictate or record a meeting. Updates keep your Microphone and Accessibility permissions. **Settings › Updates** has the switch and **Check for Updates**.

- **On 0.9.0 or 0.9.1,** quit Aster to install an update. **Restart to Update** freezes in those two versions.
- **On 0.8.5 or earlier,** install the latest version by hand as above, and allow Microphone and Accessibility once more.

### Uninstalling

In Aster, open **Settings › Privacy and data** and click **Uninstall Aster…**. It lists what it will remove, with sizes. Then it deletes everything Aster kept on this Mac, resets Aster's permissions, turns off Launch at login, moves Aster to the Trash and quits.

**Your notes, meetings and dictation history are deleted for good.** To keep a meeting, use **Export** in Meetings first, and copy any note you want.

If you already deleted the app, use the script in the disk image:

1. Open the `Aster-<version>.dmg` you installed from, or download the [latest one](https://github.com/tharunS123/Aster/releases/latest). Older disk images don't have the script.
2. Double-click **Uninstall Aster.command**. macOS blocks it the first time, as it does the app: click **Done**, then **Open Anyway** in **System Settings › Privacy & Security**.
3. Read the list, then type `uninstall` and press Return. Anything else cancels.

macOS can reset Aster's permissions only while Aster is installed or still in the Trash. After that, remove Aster from each list in **System Settings › Privacy & Security** yourself. Neither way can remove macOS's own log entries, usage counts already sent (they're anonymous), or files you exported.

### First run and permissions

The welcome window walks through these steps:

1. **Microphone.** Click *Allow microphone*, then *Allow* in the macOS prompt. Nothing is recorded before you do. This step also has the **Start by sound** switch, which is on; see [below](#start-by-sound).
2. **Accessibility.** This lets Aster type into other apps. Click *Open Accessibility Settings* and turn on **Aster**. Without it, dictation still works, but the text goes to a recovery panel for you to copy.
3. **Shortcut.** The default is **⌥ Space**, *hold to talk*. You can change it or switch to *toggle* mode.
4. **Compose.** Which on-device model writes replies when you ask for one. You can leave it as it is.
5. **What stays on your Mac.** What Aster keeps, reads and sends, with a switch for each.
6. **Try it** in the built-in test field, once Whisper turbo is downloaded.

Meetings use Apple's speech model for the live transcript, which macOS manages.

**Accessibility switched on but not working?** The permission may belong to an older version. Run these, then open Aster and grant access again:

```bash
tccutil reset Accessibility app.aster.Aster
```

```bash
tccutil reset Microphone app.aster.Aster
```

## What it does

- **Dictate anywhere.** Hold ⌥ Space in any app, speak, let go. In toggle mode, press once to start and once to stop. Esc cancels. The Fn key works too: hold it, or press it twice to keep listening.
- **Whisper turbo, on this Mac.** Every dictation is recognized by Whisper large-v3 turbo after a one-time download.
- **You choose how much it changes.** *Cleaned* (the default) removes um, uh and stutters and fixes spacing and capitals, and never rewords. *Verbatim* keeps what you said. *Structured* (beta) lays out spoken lists and email sign-offs.
- **Spoken punctuation, math and numbers.** Say "comma" or "five thirty p.m." in English and Aster writes the mark or the number.
- **Optional formatting, off until you turn it on.** Spoken corrections ("Tuesday, actually Thursday" keeps only Thursday), and matching the cursor's case and spacing.
- **Press Return by voice, on by default.** End with "press enter" and Aster stops, inserts the text and presses Return, so a chat message sends. You can add your own phrases, such as "send it".
- **It tells you what happened.** *Inserted* means Aster read the field back and saw the text. *Sent* means the app took it but wouldn't let Aster check. *Sent, but nothing appeared* means Aster looked and the field hadn't changed. *Sent, but check the text* means Aster couldn't match what it saw to your words, so look before you send again. If the text can't go in (focus moved, a password field, Accessibility off), it's kept for you to copy or insert again.
- **Snippets, vocabulary and learning.** Turn on Snippets, then say "my email" and get your address. Correct a word Aster got wrong and it offers to learn it.
- **Per-app preferences.** Give an app its own language, output mode, style or line breaks. Chat apps join lines so nothing sends early.
- **For developers.** In apps you mark as Technical text, "payment service dot py" becomes `payment_service.py`, and paths, flags and identifiers stay exact.
- **Compose, Transforms and Command Mode.** Speak a request and get a reply, or select text and ask for an edit. They run on Apple's on-device model or a local model on this Mac.
- **Meeting notes.** A local transcript and your own notes. Generated notes cite the transcript lines they came from, and need the local model (about 1.1 GB, in Settings › Models). Tick that everyone was told before you start.
- **Notes and Insights.** Quick notes from any app, and daily word counts kept on this Mac (never the text).

### Start by sound

**On by default.** Snap your fingers while you're away from the keyboard, wait for the start sound, and speak. A second snap inserts the text. After 2 seconds of silence Aster asks *Continue or insert?*

- **The microphone opens only while you're away:** after 1 minute without keyboard or mouse use. It closes when you come back. macOS shows its orange dot while it's open. You can choose **Always** instead.
- **At most about 5 seconds of sound are in memory at a time.** No audio is saved or sent, and nothing is turned into words while Aster waits for a snap.
- **It pauses** during meetings, calls and other apps using the microphone, and while the Mac is locked or asleep. It never uses a Bluetooth microphone.
- **It doesn't start** in known terminals, password managers or password fields.
- **Turn it off** in the menu bar (**Start by Sound**) or in **Settings › General**. If you update from a version without it, Aster shows a notice first and doesn't listen until you answer.

It's new, and how reliably it tells a snap from other sounds isn't known yet.

## Privacy

- **No network while you dictate**, in meetings, or in Compose, Transforms and Command Mode, and none while Aster waits for a snap.
- **Audio is never written to disk.** It stays in memory while a dictation runs or can be retried, in meetings at most 60 seconds per source (longer only if you turn on *Keep audio until the transcript is checked*), and at most about 5 seconds while Aster waits for a snap.
- **No account and no cloud.** The download has no cloud AI engines and no server for other apps to read your meetings.
- **A daily update check.** Aster asks GitHub whether a new version is out. It sends nothing about you or your words; GitHub sees your IP address. Turn it off in **Settings › Updates**.
- **Anonymous usage counts, on by default.** Once a day Aster sends TelemetryDeck its version, the macOS version, chip and language, and the day's exact numbers of dictations, words, seconds spent speaking, dictations pasted instead of typed, and problems of each kind. Never what you said, audio, app names or window titles. The ID is random and changes every month; TelemetryDeck sees your IP address. Turn it off, or see exactly what is sent, in **Settings › Privacy and data**.
- **Models download only when you click.** Whisper turbo, its speech detector, the local model and the speaker model come from Hugging Face when you press Download. Downloads can be cancelled and say so when you're offline.
- **Logs never contain** what you dictated, app names or window titles.

### What stays on your Mac

**Settings › Privacy and data › Data on this Mac** lists every file Aster keeps, with what it holds, its limit, Delete and Show in Finder.

| Kept for you | Default | Limit |
| --- | --- | --- |
| Dictation history | On | Newest 500; or 24 hours; or off |
| Vocabulary and learned words | On | Until deleted |
| Snippets, Notes, Transforms | n/a | Until deleted |
| Saved meetings (transcripts and notes, no audio) | On | Until deleted, or 30 days |
| Voice prints of people you name in meetings | **Off** | Until you forget the name |
| Daily word counts (no text) | On | One row per day |
| App preferences | n/a | Until reset |
| Dictation timings (no text or app names) | On | Newest 2,000 |
| Diagnostics log: what Aster did and when. With Start by sound on, also when you were away, when the Mac was locked or another app used the microphone, and how sharp sounds were judged (no text, audio or app names) | On, unless history is off | 72 hours, at most 6 MB |
| Usage counts to share, sent ones included | On | 35 days |
| Which tips you've seen; style habits (counts only) | On | A few entries |
| Downloaded models | Only if you click Download | n/a |
| A downloaded update | On | Until it's installed |
| Caches (nothing you said) | n/a | Until deleted |

| Read or heard, then discarded, never saved | Default |
| --- | --- |
| Up to 2,000 characters around the cursor, as recognition hints | On |
| Visible text in the front window, **including web pages** (up to 40 names) | On |
| 16 characters on each side of the cursor, to match its case and spacing | **Off** until you turn on Match the cursor |
| Calendar event titles; participant names in call-app windows | On |
| Your own just-inserted text, for 30 seconds, to learn corrections | On |
| The kind of web page you type in (address discarded; Safari, Chrome, Arc, Edge, Brave) | On |
| Project folder file names, never contents | **Off** until you choose a folder |
| Sound from the microphone while you're away, at most about 5 seconds at a time, to hear a snap | On |
| Seconds since your last key press or mouse use, to know you're away (a number, never which keys) | On |
| The last few seconds of speech after a pause, to hear "press enter" (only a yes or no is kept) | On |

Text around the cursor and on screen is never read in secure fields, password managers, terminals or apps you exclude. Each source can be turned off in the welcome window or in Settings.

## Known limitations

- **Beta.** Aster has been tested on the developer's Mac only. Read each release's notes first: they say what hasn't been tried.
- **Formatting can be wrong.** Spoken punctuation, math and numbers can write the wrong form, especially after a recognition slip. So can "press enter", and so can corrections and snippets when you turn them on. Check the text before you send it.
- **"Press enter" at the end of any dictation presses Return** when that switch is on, even in a sentence like "when the page loads, press enter".
- **Start by sound can be fooled.** A snap from a TV or another person can start a dictation. The battery cost hasn't been measured.
- **Some apps can't be checked.** In some Electron and web apps Aster says *Sent* because it can't see whether the text landed.
- **One language per dictation.** No automatic language detection, mixed-language dictation or translation.
- **Names and technical terms** can be misrecognized. Vocabulary hints help.
- **Aster can't take back typed text.** Use ⌘Z in that app. *Undo…* on the overlay shows what you actually said.
- **Voice editing** is not available yet: no edit type has passed Aster's quality check.
- **Not supported:** Intel Macs, macOS before 26, and the Mac App Store (App Sandbox blocks cross-app Accessibility).

## Feedback and support

- **Found a bug?** [Open an issue](https://github.com/tharunS123/Aster/issues/new/choose) with your Aster and macOS versions and what the overlay showed. Please don't paste what you dictated or meeting text.
- **Making a problem report.** In Aster, choose **Report a Problem…** from the menu bar icon. Pick when it happened, read the report, and save it. Aster sends nothing. It never holds what you said or the names of your apps, but it does show when you used Aster and when you were away, so **don't attach it to a public issue**. Click **Start an Email…** to send the file to the developer, and put only its report ID (`AST-XXXX-XXXX`) in the issue.
- **Have a question or an idea?** Use [Discussions](https://github.com/tharunS123/Aster/discussions), or a feature request.
- **Security problem?** Report it privately; see [SECURITY.md](SECURITY.md).

See [CONTRIBUTING.md](CONTRIBUTING.md) for how to write a useful report, and the [Code of Conduct](CODE_OF_CONDUCT.md).

## Licence

Aster is free to download and use. Its source code is private and all rights are reserved; see [LICENSE](LICENSE). Aster includes open-source components under their own licences, listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
