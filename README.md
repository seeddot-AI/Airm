<p align="center">
  <a href="https://seeddot.com/airm"><img src="docs/images/airm-for-mac.png" width="100%" alt="Airm for Mac by seeddot. Record what matters. Pin your intent. Your AI can do more."></a>
</p>

<p align="center">
  <a href="https://github.com/seeddot-AI/Airm/releases/latest/download/Airm.dmg"><img src="docs/images/download.png" width="211" alt="Download Airm for Mac (.dmg)"></a> &nbsp;
  <a href="https://seeddot.com/airm"><img src="docs/images/website.png" width="133" alt="Official website"></a> &nbsp;
  <a href="https://discord.gg/CDACdjahmB"><img src="docs/images/discord.png" width="164" alt="Join Discord"></a>
</p>

<p align="center">
  <strong>Apple silicon · macOS 26.2 or later · Free for personal use</strong><br>
  <sub>For users 18 and older in the U.S. and Canada, excluding Québec.</sub>
</p>

**Airm for Mac** records Zoom, Google Meet, and Teams calls without a bot. Whisper transcribes them offline. When a question comes up mid-meeting, pin it to the words that sparked it. Later, replay that moment or ask your AI to pick up where you left off.

## Quick start

[Download Airm.dmg](https://github.com/seeddot-AI/Airm/releases/latest/download/Airm.dmg), open it, and drag **Airm** into **Applications**. Launch Airm from there.

<details>
<summary>Watch the installation steps</summary>

![Open the disk image, drag Airm into Applications, then launch it.](docs/images/install.gif)

</details>

<table>
  <tr>
    <th width="50%">Record a meeting</th>
    <th width="50%">Import a recording</th>
  </tr>
  <tr>
    <td><img src="docs/images/record-and-pin.gif" alt="Click the orb, choose Record, flag a moment, then stop."></td>
    <td><img src="docs/images/import-audio.gif" alt="Drag an audio file onto the floating Airm orb."></td>
  </tr>
  <tr>
    <td>Let everyone know before recording. Click the floating orb, choose <strong>Record</strong>, and allow microphone and system audio access when prompted.</td>
    <td>Drop a Voice Memo, a Plaud export, or an audio file onto the orb. Airm accepts M4A, MP3, WAV, AAC, and FLAC.</td>
  </tr>
</table>

While recording, press <kbd>⌥</kbd> + <kbd>/</kbd> for **Follow Up** or <kbd>⌥</kbd> + <kbd>X</kbd> for **Hold**. Click the red square to stop.

## From a pin to a test plan

In a design review, Maya asks, *“What if saving a trail also downloaded the map to your phone?”*

You wonder whether the map will still open without cell service. The meeting has already moved on. Flag the moment and jot down *“Test Pine Ridge in airplane mode on Monday.”*

<table>
  <tr>
    <th width="33.33%"><a href="docs/guide.md#replay-the-quote">1. Replay the quote</a></th>
    <th width="33.33%"><a href="docs/guide.md#catch-up-on-the-topic">2. Check past meetings</a></th>
    <th width="33.33%"><a href="docs/guide.md#ask-your-ai">3. Ask your AI</a></th>
  </tr>
  <tr>
    <td><a href="screenshots/02-Transcript.png"><img src="screenshots/02-Transcript.png" alt="Transcript at 00:31"></a></td>
    <td><a href="screenshots/01-Topics.png"><img src="screenshots/01-Topics.png" alt="Offline maps across meetings"></a></td>
    <td><a href="screenshots/03-Ask-AI.png"><img src="screenshots/03-Ask-AI.png" alt="Ask AI for a selected marker"></a></td>
  </tr>
</table>

After the meeting, click **00:31** to hear Maya’s idea again. In **Topics → Offline maps**, you find that three hikers saved a route but couldn’t open the map offline.

Open **Ask AI** on the marker. Review what you’re sharing, then try this prompt.

> Three hikers saved the route but couldn’t open the map offline. Use Maya’s proposal to write a test plan for Pine Ridge. On iOS and Android, how do we check that both the route and the map open in airplane mode?

[See the full walkthrough](docs/guide.md) · [Explore more workflows](https://seeddot.com/pages/airm-workflows)

## Local processing and AI access

- **On your Mac.** Audio, transcripts, and notes stay local by default. Choose local transcription and local summaries to keep both steps on your Mac.
- **With your AI.** A connected client such as Claude Code, Codex, or Gemini CLI can look up authorized pins through Airm's local Model Context Protocol (MCP) server. Skills can guide tasks like drafting a checklist.
- **With cloud services.** Cloud transcription sends the file to your provider. Cloud summaries can send the transcript. Your AI client may also use a cloud model. Third-party fees may apply.

[Privacy](https://seeddot.com/pages/airm-privacy) · [Latest release](https://github.com/seeddot-AI/Airm/releases/latest) · [Report an issue](https://github.com/seeddot-AI/Airm/issues) · [Email support](mailto:airm@seeddot.com)

All rights reserved.
