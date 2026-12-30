[← Airm for Mac](../README.md) · [Download the app](https://github.com/seeddot-AI/Airm/releases/latest/download/Airm.dmg)

# From a design review to a field test

This walkthrough uses a sample meeting about offline trail maps. Follow along with your own recording. The names, notes, and AI connections shown here are examples.

## Pin the question

During the review, Maya suggests saving the map along with the trail. You want to check what happens when a hiker loses cell service.

1. In the recording bar, click the flag or press <kbd>⌥</kbd> + <kbd>/</kbd> to mark **Follow Up**.
2. Add a note in your own words. In this example, you write *“Test Pine Ridge in airplane mode on Monday.”*
3. Keep listening. Click the red square when the meeting ends.

Already have the audio? Import it and select a passage in the transcript to see the available markers and **Add note**.

## Replay the quote

Open **Workspace → Recordings** and select **Trail map design review**. In **Transcript**, click **00:31** to hear what Maya proposed. You can select the sentence to flag it, add a note, or ask your AI about that passage.

[![The selected sentence in the transcript, its timestamp, and the marking tools](../screenshots/02-Transcript.png)](../screenshots/02-Transcript.png)

Maya suggested a one-tap download. Testing in airplane mode was your idea. The timestamp lets you check exactly who said what.

## Catch up on the topic

In **Topics**, open **Offline maps**. The timeline brings together the design review and an earlier field test. Open a timestamp in either meeting to check the source.

[![The Offline maps topic shows highlights, an open task, and pins from two meetings](../screenshots/01-Topics.png)](../screenshots/01-Topics.png)

In the earlier test, three hikers had saved a route but couldn't open the map without service. That's the failure to reproduce on both phones.

## Ask your AI

Return to the **Follow Up** marker in the recording summary. Open the menu next to **Ask AI**, choose an available client, and select **Clarify** if you want to settle open questions first. Choose **Direct** if you already know what you need.

[![The Ask AI menu for the Follow Up marker with Direct selected](../screenshots/03-Ask-AI.png)](../screenshots/03-Ask-AI.png)

If you're copying text manually, check the preview. Private notes and the full transcript are excluded by default. Include the test conditions you need in the prompt.

> Build a test checklist for the Pine Ridge trail on iOS and Android. Save the trail while online, turn on airplane mode, then reopen it. Check the route, the map, and the “Available offline” label separately. Include a case where the download stops halfway. Leave actual results blank.

One useful check in the draft might look like this.

| Test | Expected result |
| --- | --- |
| After the download finishes, turn on airplane mode, close the app, and reopen Pine Ridge. | The route line and the underlying map both load. Seeing just the trail name fails the test. |

Run the check on both phones and record what actually happens.

## Common questions

<details>
<summary>Can I transcribe without connecting an AI app?</summary>

Yes. Select on-device Whisper transcription. For local processing throughout, also use a local summary model.

</details>

<details>
<summary>What should I check before the next call?</summary>

Let participants know you plan to record. Check microphone and system audio access in macOS settings, then make a short test recording and play it back. Automatic recording is optional.

</details>

<details>
<summary>What changes if I use a custom transcription API?</summary>

Your provider receives your API key and the full file, which can include video frames. Airm stores that key in plain text on your Mac. Cloud summaries can send transcripts to the selected provider. Review the [privacy information](https://seeddot.com/pages/airm-privacy) and your AI client's settings before sharing sensitive material.

</details>

[Back to the README](../README.md) · [More examples](https://seeddot.com/pages/airm-workflows) · [Contact support](mailto:airm@seeddot.com)
