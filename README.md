<div align="center">

<img src="docs/images/icon.png" width="112" alt="Allglow icon">

# Allglow

### Every screen. One slider.

[<img src="docs/images/download.png" width="230" alt="Download for Mac">](https://github.com/Kartikm09/magic-brightness/releases/latest/download/Allglow.dmg)

Free · Mac with Apple silicon · macOS 14 or later

[New in 6.0](https://github.com/Kartikm09/magic-brightness/releases/latest) · [How to install](#install)

<picture>
<source media="(prefers-reduced-motion: reduce)" srcset="docs/images/together.jpg">
<img src="docs/images/hero.webp" width="880" alt="One slider moves, and three displays and a MacBook get darker and brighter together">
</picture>

<br><br>

## Together, or each on its own.

Change the brightness of your Mac and every monitor changes with it.<br>
Or give each screen its own level.

<img src="docs/images/separate.jpg" width="880" alt="Three displays and a MacBook, each with its own brightness">

<br><br>

## Follow Me. Light where you work.

The screen you work on stays bright. The others rest until you move there.

<img src="docs/images/follow-me.jpg" width="880" alt="The display with the pointer is bright, the others are dark">

<br><br>

## Sound, in the same place.

Choose where it plays and how loud each speaker is,<br>
also on displays that let a Mac change their volume.

<img src="docs/images/sound.jpg" width="880" alt="Volume sliders for the Mac and three displays">

<br><br>

## Say it. It is written.

Hold a key, talk, let go. Your words appear in the text box.<br>
Voice typing uses your own key from OpenAI, Google, Groq, Mistral or OpenRouter.

<img src="docs/images/voice.jpg" width="880" alt="Spoken words are turned into text for an email">

<br><br>

## Private from the start.

No account. No tracking. Brightness and sound stay on your Mac.<br>
A recording goes straight to the voice service you chose, and only when you talk.

[Read about privacy](docs/PRIVACY.md)

</div>

<br>

## Install

1. [Download Allglow](https://github.com/Kartikm09/magic-brightness/releases/latest/download/Allglow.dmg) and open the file.
2. Drag **Allglow** to **Applications** and open it there.
3. macOS says it could not verify the app. Click **Done**.
4. Open **System Settings > Privacy & Security**, scroll to **Security** and click **Open Anyway**. You do this once.

macOS shows this because Apple has not checked the app yet. Only continue if you downloaded it from this page. Apple explains the steps [here](https://support.apple.com/en-us/102445).

After that the app updates itself.

## Which displays work

| Connection | What happens |
| --- | --- |
| HDMI, DisplayPort, USB-C | The real backlight changes. Below 30% a dark layer makes the screen darker still. |
| USB adapters with their own driver (DisplayLink, InstantView) | A dark layer dims the picture. |
| MacBook, iMac and Apple displays | macOS changes them directly. |

If a monitor does not react, look for **DDC/CI** in its own menu and switch it on. **Check this Mac** in the ⋯ menu shows what works on your desk.

## Questions

**Where is Magic Brightness?** Here. The app got a new name and a new icon in version 6.0. Version 4.6 and later update by themselves, and your settings, keys and history stay.

**What does it cost?** Nothing. You may use this version for as long as you like, at home and at work. Later versions may cost money. Voice typing uses your own key, and that service charges you.

**Does it need access to my whole Mac?** No. Brightness, sound and Follow Me need no permission. Voice typing asks for the microphone and adds a small input method, like Apple's own dictation, that puts your words into the text box.

**Can I use it with MonitorControl, Lunar or BetterDisplay?** Use one at a time, or your displays are dimmed twice. Allglow pauses by itself while MonitorControl is open.

**Is the code public?** No. This page has the downloads, the guide and the place to report problems.

**Is there a version for Windows or Intel Macs?** No.

## Help

- [Guide](docs/GUIDE.md): every feature, voice services, updates, how it works
- [Releases](https://github.com/Kartikm09/magic-brightness/releases): what is new in each version
- [Report a problem](https://github.com/Kartikm09/magic-brightness/issues/new/choose), or choose **Contact the developer** in the ⋯ menu
- Private questions: [contact@aura-mind.de](mailto:contact@aura-mind.de)

The app is new and has been tried on only a few Macs. Every report helps.

## License

Copyright © 2026 Kartik Mishra. A product of AuraMind.

You may use the app for free. You may not sell it, pass it on, or use its code, design or name in another product. See [LICENSE](LICENSE).

The way it talks to displays was learned from [MonitorControl](https://github.com/MonitorControl/MonitorControl) (MIT License, see [THIRD_PARTY.md](THIRD_PARTY.md)).

Mac, macOS and MacBook are trademarks of Apple Inc. Allglow is not made or checked by Apple.
