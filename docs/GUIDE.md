# Guide

- [First start](#first-start)
- [Using it](#using-it)
- [Follow Me](#follow-me)
- [Voice typing](#voice-typing)
- [If something does not work](#if-something-does-not-work)
- [Updates](#updates)
- [After a macOS update](#after-a-macos-update)
- [How it works](#how-it-works)

## First start

A short film shows what the app does: brightness, Follow Me, sound and voice typing. Click **Next** after each part. Then the app sets itself up with you: your desk, voice typing if you want it, a try with your own key, and start at login. **Not now** skips voice typing. **Finish** opens the panel below the icon in the menu bar.

The film plays once more after you install the app again and after an update. The setup does not come back by itself.

**Play the film** and **Set up again** in the ⋯ menu bring both back. **Check this Mac** in the same menu shows what works on your Mac.

A MacBook without another display is fine. Voice typing, sound and the brightness of the built-in screen work there.

## Using it

- Click the icon in the menu bar, or open the app again from Applications.
- The 3D desk shows your own setup: your kind of Mac, and each display in its real size and place, also upright ones, TVs and iPads. Drag a screen up or down to change its brightness, or use the sliders.
- **Together**: all monitors follow the Mac. Move one slider to make that monitor a bit darker or brighter than the Mac, and it keeps that balance.
- **Separate**: each monitor keeps its own brightness, whatever the Mac does.
- The small link next to each monitor mixes the two, for example two monitors follow and one stays put.
- Both setups are remembered for every monitor, so you can switch back and forth.
- Monitors are found automatically, however many there are. Plug one in or out and it appears or leaves by itself.
- **Sound** chooses where the sound comes out: the Mac, a display, headphones or other speakers.
- Displays with speakers get a volume slider too, and so does the Mac. It appears only where the display lets a Mac change its volume.

## Follow Me

The screen you work on keeps its brightness. The others rest at 20% until you move there.

- It follows your pointer, your clicks and the window you type in. It only notices that a key was pressed, never which one, and needs no permission.
- Choose how bright resting screens are.
- Mark screens that should always stay bright: click one on the Follow Me page or press its number.
- Moving a resting screen's slider shows it at its real brightness for a moment.

## Voice typing

Hold a key, talk, let go. The words appear where your cursor is. It is off until you switch it on.

1. Turn on **Voice typing** in the panel and allow the microphone when macOS asks.
2. Choose your voice service, paste your provider key and click **Save**. Wait for **Key saved**.
3. Switch on **Put words into the text box** and wait until the page says it is on. macOS can take a few minutes for this, only once. Without it your words are copied and you press ⌘V.
4. Click into a text box, hold the key shown under **Hold to talk** and talk. Right Option is the default, and you can choose another key.

**Without holding:** press the key twice and let go. The microphone stays on. Press the key once when you are done, and the words go in. The bar on the screen also has **Done** and a cross to throw it away. It ends by itself after 8 minutes, or just under 5 with Google Gemini, and when you lock the Mac. Switch this off with **Press twice to keep talking** on the voice page.

| Service | Models |
| --- | --- |
| OpenAI | `gpt-live-transcribe` (Fastest, words appear while you talk), `gpt-transcribe` (Most accurate) |
| Google Gemini | `gemini-transcribe-1` |
| OpenRouter | `openai/gpt-transcribe` |
| Groq | `whisper-large-v3-turbo` (Fastest), `whisper-large-v3` (Most accurate) |
| Mistral | `voxtral-mini-latest` |
| Another service | Any server that works like OpenAI's, also one on your own Mac |

The service charges your account. Claude keys do not work here, because Claude does not turn speech into text.

- **Tidy up what I say**: "um" disappears, and when you correct yourself only the final version stays. "Let's meet at two, no, at three" becomes "Let's meet at three". The history also keeps your exact words.
- **Mute other sound**: music and videos are silent while you talk, and come back afterwards.
- **Into the text box**: this adds a small input method, "Allglow Voice", to `~/Library/Input Methods`. It works like Apple's own dictation, in every app with a normal text box. It only puts in your words. It gets no key presses and does not read your text. It takes words only from Allglow and refuses other programs. The same switch removes it.
- **On the right screen**: the voice sign appears on the screen where your cursor is.
- **The text is always copied** too, so you never have to say it twice. If a text box does not take it, press ⌘V.
- **History** keeps your texts, ready to copy. If something was not understood, the recording waits there for 14 days and **Retry** sends it again.
- Choose the languages you speak. You can mix them.
- Add names and terms it should know under **My words**.
- Optional: if you also allow an app for Allglow under **Privacy & Security > System & App Protection Override**, a wrongly heard name that you correct in that app is remembered. Voice typing does not need this.

What happens to your data: the microphone is on only while you hold the key, or after you pressed it twice until you press it again. The sound goes straight to the service you chose. With **Tidy up** the text goes there a second time. Your keys are kept in files that only the security chip of your Mac can open, so they are useless on another computer. A program that runs under your own name on this Mac could still ask the chip to open them. The history and its recordings stay on this Mac in `~/Library/Application Support/Magic Brightness`. They are not encrypted by the app. You can delete them or switch the history off. Of texts that were understood, the last 20 recordings are kept. Only in apps you allowed that way, and for up to a minute after pasting, the app reads the text field it pasted into, to notice corrections. It never reads password fields.

## If something does not work

1. Choose **Check this Mac** in the ⋯ menu. It shows what works on your desk.
2. Quit other brightness apps, such as MonitorControl, Lunar or BetterDisplay.
3. If a monitor does not react, look for **DDC/CI** in its own menu and switch it on.
4. Choose **Contact the developer** in the ⋯ menu and write what went wrong.

You can also send wishes that way. The email opens in your own mail app. You read it and send it yourself.

If the app stops right after opening twice in a row, a small window opens the next time. There you can use the version before or start with fresh settings. If nothing opens at all, [download the newest version](https://github.com/Kartikm09/magic-brightness/releases/latest/download/Allglow.dmg) and drag it to **Applications** again. Your settings stay.

## Updates

From version 4.6 on the app updates itself. It asks GitHub every six hours whether there is a new version, loads it and shows **Update available** in the panel. Click **Install**, or leave it: it installs by itself when you have been away from your Mac for ten minutes. Your settings, keys and history stay.

- It takes only versions signed with the same certificate as the app you have, and never an older one.
- If a new version does not start, the old one comes back by itself. It is also kept as a zip file in `~/Library/Application Support/Magic Brightness`.
- **Update by itself** in the ⋯ menu switches this off. Then the app looks only when you choose **Check for updates**.
- The app was called Magic Brightness until version 5.0. After the update to 6.0 it changes the name of its file in Applications by itself, a little later, when you are not using the Mac. If you dragged Allglow in by hand, the panel offers to remove the old app. The folder with your settings keeps its old name.
- With version 4.5 or older, download the new version once by hand and drag it to **Applications**.

## After a macOS update

Apple can change macOS in a way that stops a part of this app. Nobody can rule that out, but the app is built to keep going:

- If a display no longer takes backlight commands, or macOS no longer tells the Mac's brightness, that screen gets a dark layer instead. The sliders keep working.
- If a part makes the app crash, the next start leaves that part out. After the next update of macOS or of the app it is tried again.
- The panel tells you once when something was lost. The app then looks for a new version every hour instead of every six.

## How it works

- macOS tells the app the moment the Mac's brightness changes, whether from the keys, Control Center or the light sensor. The app needs no Accessibility permission.
- A display with a real video link gets backlight commands (DDC, VCP code 0x10). Below 30% the backlight is at its minimum, so a dark overlay does the rest.
- A USB display with its own driver (InstantView, DisplayLink) gives the app no way to its backlight. It gets a click-through dark overlay.
- Speaker volume goes through macOS where that works, and otherwise to the display itself (DDC, VCP code 0x62).
- Moving the slider of a display that follows stores its balance with the Mac.
- The app pauses while MonitorControl is running, so displays are not dimmed twice.

The app uses private macOS calls (DisplayServices, IOAVService). See [After a macOS update](#after-a-macos-update).
