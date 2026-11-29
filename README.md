# 🎙️ SiYuan Voice Notes Full

Someone promised a first draft on Friday. To check the wording while writing the minutes, open the recording in SiYuan and start transcription. Search for “first draft” as soon as the passage appears, replay the exchange, and correct the name while the rest of the meeting is still being transcribed.

## Record and proofread

Start a recording from the document’s waveform menu or import an audio file. Meeting capture can include the microphone, system audio, or both, depending on the device. Rounded bars show the last few seconds of incoming sound. When you reopen a recording, the player draws the waveform automatically. Click anywhere on it to listen.

Full includes SenseVoiceSmall INT8. It reads up to 16 seconds at a time, uses Silero VAD to find speech, and saves captions as each window finishes. To retry a sentence, hold Ctrl (⌘ on macOS), drag across it, and choose the selected-passage transcription command. The new captions appear in the list. Text outside the interval stays in place. The transcript tools under **More** can undo the replacement.

For a recording in Mandarin, Cantonese or English, you can install Paraformer Trilingual INT8 and select it in the transcription language settings. Both recognizers run locally. The extended Windows x64 package also offers Qwen3-ASR as a second opinion on a difficult passage. See the [installation guide](INSTALL.md) for the optional models.

## Recognize a returning speaker

Choose speaker identification to start analysis. ERes2Net extracts a voiceprint, a numerical description of a voice, from short passages and compares them across the recording. Names appear above the waveform as results arrive. A pause between turns by the same person leaves a single label. Rename a speaker throughout the recording or correct an individual turn.

Choose a clean passage with one speaker, then open **More → Speakers → Save voiceprint**. Listen to the sample and save it under the person’s name. Identification in later recordings checks saved samples first. You can add another example or remove a poor one.

## Find, cut and cite a passage

- **Find a quote.** Type two characters to preview matches in captions and annotations. The time and speaker appear beside each match. Click to seek and highlight the caption. Narrow the search to one speaker or enter a start and end time in hours, minutes and seconds.
- **Cut a passage.** Ctrl-drag (⌘-drag on macOS) on the waveform or select a timed caption, then delete the selected audio. The remaining audio is joined. Later captions, speaker turns and markers move with it. Press Ctrl+Z or ⌘Z in the player to restore the original audio and annotations. The deletion history lasts for the current plugin session.
- **Cite the original audio.** With Pro, place the caret in your note, select an audio interval, and insert a block reference. The reference targets the saved recording block and carries the playback interval. It still works after reopening the note. If the editor has no caret, the reference goes directly below the recording.

## Editions and permissions

| Feature | Lite Free | Full Free |
| --- | --- | --- |
| Record, import audio and subtitles, edit captions, rename speakers, mark and export | Yes | Yes |
| Two-character search previews, speaker or time filters, cut and undo | Yes | Yes |
| Proofread during transcription, retry a selection, optional trilingual Paraformer | — | Yes |
| ERes2Net speaker identification and voiceprint matching across recordings | — | Yes |

Pro adds audio block references, synchronized notes, vocabulary-based batch corrections, and multi-range trimming with a splice preview to either edition. Enable one edition per workspace.

Requires SiYuan 3.8.9 or later. [Download Full 0.9.2](https://github.com/jiangeeeeee/siyuan-voice-notes/releases/download/v0.9.2/package.zip) · [Lite](https://github.com/jiangeeeeee/siyuan-voice-notes-lite) · [Installation and switching editions](INSTALL.md)

Before the first sync, check the model exclusion in the version and model settings. Install models on each device. SiYuan can still sync your recordings and notes.

## Demos

These clips were recorded with earlier versions of the player.

![Select a sentence on the waveform](https://gcore.jsdelivr.net/gh/jiangeeeeee/siyuan-voice-notes@18cf96f9963a22b0d39b5d4dbb461f2218472301/docs/demos/select-transcription.gif)

<details>
<summary>More demonstrations</summary>

[The same operation in an earlier release](https://gcore.jsdelivr.net/gh/jiangeeeeee/siyuan-voice-notes@4d6c2ad7d9c156b324e990d0c7aa7b4c80b08d82/docs/demos/select-transcription.gif)

![Zoom in on the timeline](https://gcore.jsdelivr.net/gh/jiangeeeeee/siyuan-voice-notes@4d6c2ad7d9c156b324e990d0c7aa7b4c80b08d82/docs/demos/zoom.gif)

![Capture meeting audio](https://gcore.jsdelivr.net/gh/jiangeeeeee/siyuan-voice-notes@v0.9.0/docs/demos/meeting-full.gif)

![Open the recorder](https://gcore.jsdelivr.net/gh/jiangeeeeee/siyuan-voice-notes@v0.8.5/docs/demos/record.gif)

![Import audio with subtitles](https://gcore.jsdelivr.net/gh/jiangeeeeee/siyuan-voice-notes@v0.8.5/docs/demos/import.gif)

![Open the recording menu](https://gcore.jsdelivr.net/gh/jiangeeeeee/siyuan-voice-notes@v0.8.5/docs/demos/menu.gif)

![Mark a moment](https://gcore.jsdelivr.net/gh/jiangeeeeee/siyuan-voice-notes@v0.8.5/docs/demos/mark.gif)

![Preview a cut](https://gcore.jsdelivr.net/gh/jiangeeeeee/siyuan-voice-notes@v0.8.5/docs/demos/trim.gif)

![Take notes in time with the recording](https://gcore.jsdelivr.net/gh/jiangeeeeee/siyuan-voice-notes@v0.8.5/docs/demos/sync.gif)

![Reference audio in a note](https://gcore.jsdelivr.net/gh/jiangeeeeee/siyuan-voice-notes@v0.8.5/docs/demos/link.gif)

![Edit a caption](https://gcore.jsdelivr.net/gh/jiangeeeeee/siyuan-voice-notes@v0.8.5/docs/demos/edit.gif)

![Annotate a passage](https://gcore.jsdelivr.net/gh/jiangeeeeee/siyuan-voice-notes@v0.8.5/docs/demos/annotate.gif)

![Correct a speaker label](https://gcore.jsdelivr.net/gh/jiangeeeeee/siyuan-voice-notes@v0.8.5/docs/demos/speaker.gif)

![Review vocabulary replacements](https://gcore.jsdelivr.net/gh/jiangeeeeee/siyuan-voice-notes@v0.8.5/docs/demos/vocab.gif)

![Transcribe a passage](https://gcore.jsdelivr.net/gh/jiangeeeeee/siyuan-voice-notes@v0.8.5/docs/demos/recognize.gif)

![Identify speakers](https://gcore.jsdelivr.net/gh/jiangeeeeee/siyuan-voice-notes@v0.8.5/docs/demos/people.gif)

![Compare two transcriptions](https://gcore.jsdelivr.net/gh/jiangeeeeee/siyuan-voice-notes@v0.8.5/docs/demos/dual-review.gif)

![Export the transcript](https://gcore.jsdelivr.net/gh/jiangeeeeee/siyuan-voice-notes@v0.8.5/docs/demos/export.gif)

![Back up recording metadata](https://gcore.jsdelivr.net/gh/jiangeeeeee/siyuan-voice-notes@v0.8.5/docs/demos/backup.gif)

</details>
