<div align="center">

<img src="docs/images/icon.png" width="128" alt="Magic Brightness icon">

# Magic Brightness

**One slider for the brightness of all your screens.**

Your monitors follow your Mac, or you set each one alone.<br>
Speaker volume and voice typing are in the same small panel in your menu bar.

[<img src="docs/images/download.png" width="230" alt="Download for Mac">](https://github.com/Kartikm09/magic-brightness/releases/latest/download/Magic-Brightness.dmg)

Free test version · Mac with Apple silicon · macOS 14 or later

<img src="docs/images/together.jpg" width="760" alt="Three displays and a MacBook with the same picture. Below them the panel with one brightness slider for each screen">

</div>

## What it does

| | |
| --- | --- |
| <img src="docs/images/separate.jpg" alt="Each display at its own brightness"> | **Brightness**<br>Change your Mac's brightness and every monitor changes with it. Or give each monitor its own level. New displays appear by themselves. |
| <img src="docs/images/follow-me.jpg" alt="One bright display, the others are dark"> | **Follow Me**<br>The screen you work on stays bright. The others rest until you move there. |
| <img src="docs/images/sound.jpg" alt="Volume sliders for the Mac and three displays"> | **Sound**<br>Choose where the sound plays and how loud each speaker is, also on displays that let a Mac change their volume. |
| <img src="docs/images/voice.jpg" alt="Spoken words appear in an email"> | **Voice typing**<br>Hold a key, talk, let go. Your words appear in the text box. Works with your own key from OpenAI, Google, Groq, Mistral or OpenRouter. |

## Install

1. [Download Magic Brightness](https://github.com/Kartikm09/magic-brightness/releases/latest/download/Magic-Brightness.dmg) and open the file.
2. Drag **Magic Brightness** to **Applications** and open it there.
3. macOS says it could not verify the app. Click **Done**.
4. Open **System Settings > Privacy & Security**, scroll to **Security** and click **Open Anyway**. You do this once.

macOS shows this because Apple has not checked this test version yet. Only continue if you downloaded the app from this page. Apple explains the steps [here](https://support.apple.com/en-us/102445).

After that the app updates itself.

## Which displays work

| Connection | What happens |
| --- | --- |
| HDMI, DisplayPort, USB-C | The real backlight changes. Below 30% a dark layer makes the screen darker still. |
| USB adapters with their own driver (DisplayLink, InstantView) | A dark layer dims the picture. |
| MacBook, iMac and Apple displays | macOS changes them directly. |

If a monitor does not react, look for **DDC/CI** in its own menu and switch it on. **Check this Mac** in the ⋯ menu shows what works on your desk.

## Questions

**What does it cost?** Nothing. This is a test version, and you may use it for as long as you like, at home and at work. Later versions may cost money. Voice typing uses your own key, and that service charges you.

**What happens to my data?** Brightness and sound stay on your Mac. For voice typing your recording goes straight to the service you chose. There is no account and no tracking. Read more in [Privacy](docs/PRIVACY.md).

**Does it need access to my whole Mac?** No. Brightness, sound and Follow Me need no permission. Voice typing asks for the microphone and adds a small input method, like Apple's own dictation, that puts your words into the text box.

**Can I use it with MonitorControl, Lunar or BetterDisplay?** Use one at a time, or your displays are dimmed twice. Magic Brightness pauses by itself while MonitorControl is open.

**Is the code public?** No. This page has the downloads, the guide and the place to report problems.

**Is there a version for Windows or Intel Macs?** No.

## Help

- [Guide](docs/GUIDE.md): every feature, voice services, updates, how it works
- [Releases](https://github.com/Kartikm09/magic-brightness/releases): what is new in each version
- [Report a problem](https://github.com/Kartikm09/magic-brightness/issues/new/choose), or choose **Contact the developer** in the ⋯ menu
- Private questions: [contact@aura-mind.de](mailto:contact@aura-mind.de)

This is a test version and it has been tried on only a few Macs. Every report helps.

## License

Copyright © 2026 Kartik Mishra. A product of AuraMind.

You may use the app for free. You may not sell it, pass it on, or use its code, design or name in another product. See [LICENSE](LICENSE).

The way it talks to displays was learned from [MonitorControl](https://github.com/MonitorControl/MonitorControl) (MIT License, see [THIRD_PARTY.md](THIRD_PARTY.md)).
