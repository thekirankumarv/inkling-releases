<div align="center">

<img src="assets/icon.png" width="112" alt="Inkling app icon: an ink drop with voice bars" />

# Inkling

**Hold a key, talk, let go. Your words land where your cursor is.**<br />
Private dictation for Mac. The speech and cleanup models run on your own computer.

[![Latest release](https://img.shields.io/github/v/release/thekirankumarv/inkling-releases?style=flat-square&label=latest&color=1677ff)](https://github.com/thekirankumarv/inkling-releases/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/thekirankumarv/inkling-releases/total?style=flat-square&color=22c55e)](https://github.com/thekirankumarv/inkling-releases/releases)
![macOS](https://img.shields.io/badge/macOS-26%2B-111?style=flat-square&logo=apple&logoColor=white)
![Apple silicon](https://img.shields.io/badge/Apple%20silicon-required-555?style=flat-square)

[**Download for Mac**](https://github.com/thekirankumarv/inkling-releases/releases/latest) &nbsp;·&nbsp;
[Install steps](#install) &nbsp;·&nbsp;
[Speed](#speed) &nbsp;·&nbsp;
[Buy me a coffee ☕](https://buymeacoffee.com/thekirankumarv)

<br />

<img src="assets/demo.gif" alt="Holding Right Command, speaking a sentence with a correction in it, and the cleaned sentence appearing at the cursor" width="800" />

<sub>Said: “Um, can we move the call to Tuesday, no wait, Wednesday at three, and uh, ask Priya to send the budget file before that.” The words and timing in this demo are Inkling's real output. <a href="assets/demo.mp4">Watch in full quality</a></sub>

</div>

---

## Speed

Measured on a MacBook Pro with a base M5 chip and 16 GB of memory.

| You say | Words | Text ready after you let go | With cleanup on |
| --- | ---: | ---: | ---: |
| A short sentence | 8 to 9 | **0.17 s** | **0.5 s** |
| A long sentence | 26 to 27 | **0.18 s** | **0.65 s** |
| A paragraph (22 seconds of talking) | 70 | **0.17 s** | **1.04 s** |

- **The wait doesn't grow with length.** Inkling transcribes while you talk, so it only has the last moment left to finish.
- **First words on screen:** about 0.9 seconds after you start talking.
- **Opening the speech model:** 0.4 seconds, once, when Inkling starts.

<details>
<summary>How this was measured</summary>

<br />

Eleven different recordings of computer voices with American, British and Indian accents, played at normal speaking speed through the same code the app uses. The numbers are averages per group; the paragraph is a single recording. "Text ready" runs from the end of the recording to the final text and includes the 0.1 seconds Inkling keeps listening so your last word isn't cut off. Typing the text into the app comes after that and usually takes a few hundredths of a second. A slower Mac, or one that's busy, will take longer.

**Accuracy:** the speech model's published word error rate is [1.6% on LibriSpeech test-clean and 3.99% on FLEURS English](https://huggingface.co/handy-computer/parakeet-unified-en-0.6b-gguf). Those are the model's own benchmarks, not a test of Inkling, and your voice, microphone and room will change the result.

</details>

## What it does

|  |  |
| --- | --- |
| 🎙️ **Hold to talk** | Hold Right Command, speak, let go. You can pick another key. |
| 🙌 **Hands-free** | Double-tap the key to start and tap once to finish. |
| 💬 **Live words** | A small pill at the bottom of the screen shows your words as you say them. |
| ✨ **Clean up** | Removes "um" and "uh", and follows corrections: "Tuesday, no wait, Wednesday" becomes "Wednesday". Optional. |
| 📋 **Never lost** | No text box selected? Your text is copied, ready for <kbd>⌘</kbd> <kbd>V</kbd>. Otherwise your old clipboard is put back. |
| 📖 **Special words** | Add names and terms so they're spelled your way. |
| 🕘 **History** | Your last 100 dictations, stored only on your Mac. |
| 🔇 **Quiet while you talk** | Mutes other sound while it listens. |
| 🔒 **Careful** | Won't type into password fields, and stops when the screen locks. |
| 🎚️ **Your choice** | Every feature has its own switch. |

## Screenshots

<img src="assets/screens.jpg" alt="Inkling's Models, General and History screens" width="100%" />

<table>
  <tr>
    <td width="50%"><img src="assets/tour.gif" alt="A tour of Inkling's settings" /><p align="center"><sub><b>Settings tour</b> · <a href="assets/tour.mp4">video</a></sub></p></td>
    <td width="50%"><img src="assets/download.gif" alt="Downloading, pausing and resuming a model" /><p align="center"><sub><b>Model downloads</b>: pause, resume, delete · <a href="assets/download.mp4">video</a></sub></p></td>
  </tr>
</table>

### The pill

| | |
| --- | --- |
| <img src="assets/pill-listening.png" width="360" alt="Pill with moving voice bars" /> | Listening |
| <img src="assets/pill-live-words.png" width="360" alt="Pill showing live words" /> | Showing your words live |
| <img src="assets/pill-cleaning-up.png" width="360" alt="Pill with dimmed words" /> | Cleaning up |
| <img src="assets/pill-done.png" width="360" alt="Pill with a tick" /> | Typed |
| <img src="assets/pill-copied.png" width="360" alt="Pill saying Copied, Command V to paste" /> | No text box, so your text was copied |
| <img src="assets/pill-password-field.png" width="360" alt="Pill saying not here, this is a password field" /> | Password field |

### Light and dark

<table>
  <tr>
    <td><img src="assets/settings-general-dark.png" alt="General settings in dark mode" /></td>
    <td><img src="assets/settings-general-light.png" alt="General settings in light mode" /></td>
    <td><img src="assets/settings-words-light.png" alt="Special words in light mode" /></td>
  </tr>
</table>

## Install

You need a Mac with **Apple silicon** (M1 or newer) and **macOS 26** or newer. Inkling understands **English** for now, and there's no Windows version yet.

1. Download the `Inkling` zip from the [latest release](https://github.com/thekirankumarv/inkling-releases/releases/latest) and open it.
2. Drag **Inkling** into your **Applications** folder.
3. Open **Terminal**, paste this line and press Return:

   ```sh
   xattr -dr com.apple.quarantine /Applications/Inkling.app
   ```

   Inkling isn't notarized by Apple yet, so macOS blocks it until you do this. The command removes the "downloaded from the internet" mark from Inkling only.
4. Open Inkling. Its settings window shows what's left to do:
   - Allow **Microphone**, so it can hear you.
   - Allow **Accessibility**, so it can notice the key and type for you.
   - In **Models**, download the speech model.

Then hold **Right Command** and talk.

### Models

| Model | What it does | Size | Needed? |
| --- | --- | ---: | --- |
| [Parakeet Unified](https://huggingface.co/handy-computer/parakeet-unified-en-0.6b-gguf) by NVIDIA | Turns your voice into text | 731 MB | Yes |
| [Gemma 4 E4B](https://huggingface.co/google/gemma-4-E4B-it-qat-q4_0-gguf) by Google | Cleans up the text | 5.15 GB | Only for Clean up. Uses about 5 GB of memory while it's on |

Downloads continue with the window closed and pick up where they stopped after a restart. Each file is checked before it's used.

## Privacy

- Your voice and text are handled on your Mac and are never sent anywhere.
- No account and no tracking.
- Inkling uses the internet for two things: downloading the models you choose, from Hugging Face, and checking GitHub for a new version when it starts and every 6 hours. Dictation itself works offline.
- History stays in a file only your user account can read. You can clear it or switch it off.

## Good to know

- **Muting** depends on your speakers. Some monitors have no mute control, so other sound keeps playing there.
- **Updating:** from 1.1 on, Inkling updates itself while you're away from your Mac. You can switch that off in Settings, or choose **Check for Updates…** in the menu bar. On 1.0, download the new version once and replace the old one. Your settings, history and models stay.
- **Uninstalling:** quit Inkling, delete it from Applications, then delete `~/Library/Application Support/Inkling` to remove the models and history.

Found a problem or have an idea? [Open an issue](https://github.com/thekirankumarv/inkling-releases/issues).

## Credits

Built with [transcribe.cpp](https://github.com/handy-computer/transcribe.cpp), [llama.cpp](https://github.com/ggml-org/llama.cpp) and [ggml](https://github.com/ggml-org/ggml). Their licences are inside the app. Parakeet is used under the [NVIDIA Open Model License](https://www.nvidia.com/en-us/agreements/enterprise-software/nvidia-open-model-license/) and Gemma 4 under Apache 2.0.

<div align="center">
<br />

Inkling is free and made by one person. If it saves you some typing, [a coffee](https://buymeacoffee.com/thekirankumarv) helps. ☕

</div>
