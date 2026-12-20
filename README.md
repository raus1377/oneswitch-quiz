# OneSwitch Quiz

Practice quizzes a learner can answer with **one button**.

Built for students who can press a single switch but cannot aim a mouse or tap
small targets, for example because of cerebral palsy, a spinal injury or a
strong tremor. The answers light up one at a time; one press picks the lit one.

## Try it

**Live demo: https://raus1377.github.io/oneswitch-quiz/**

Or open `index.html` in any modern browser. Nothing to install, no account, no
internet needed after the file is on the device.

1. Write or edit the questions (the sample quiz loads by default).
2. Pick the switch settings.
3. Press **Start the quiz**, then press Space, Enter, click or tap anywhere.

**Download as one file** saves the quiz and its settings into a single HTML file
(about 45 KB) that opens straight into the quiz. `video/plants-and-sunlight.html`
is one made from the sample.

## Quiz format

```
Q: Which gas do plants take in to make food?
- Oxygen
- Nitrogen
* Carbon dioxide
Why: Plants take carbon dioxide from the air and give out oxygen.
```

`Q:` question, `-` wrong answer, `*` right answer (exactly one), `Why:` optional
explanation. The page checks the text as you type and names the line to fix.

## What the learner can use as a switch

| Mode | Switch 1 | Switch 2 |
|---|---|---|
| One switch (auto scan) | Space, Enter, click/tap anywhere, or a sound | – |
| Two switches (step scan) | Space / Next button / sound: move the light | Enter / Pick button: choose |

Most adapted USB switches send Space or Enter, so they work without drivers.
Esc pauses.

## Settings that matter for switch users

- **Time on each answer**: 0.8 s to 6 s. If read-aloud is on, the light never
  moves before the answer has been fully read.
- **Stop scanning after N rounds**: the quiz waits instead of cycling forever.
- **Ignore a second press within**: filters tremor and switch bounce. Filtered
  presses are counted and shown in the results.
- **Press must be held for**: a bump shorter than this does nothing.
- **Read aloud, tick sound, text size, dark high-contrast colours.**
- **Sound switch**: a short sound into the microphone counts as a press, with a
  live level meter to set the threshold. Audio stays on the device.

## Results

Score, presses used, extra presses filtered, total time, and per-question
answer and time. "Copy results" gives plain text to send to a teacher.

## Limitations

- Voices come from the device (Web Speech API), so they differ between phones
  and computers; some devices have no voice for some languages.
- The sound switch can be set off by loud room noise or by the read-aloud voice
  coming out of speakers. Use the meter, headphones, or a higher threshold.
- Multiple-choice only. No images in questions yet.
- Results stay on the device unless the learner copies them; there is no
  teacher dashboard.
- Not yet tested with switch users or special educators.

## Tech

One HTML file: plain HTML, CSS and JavaScript. Browser APIs only: Web Speech
(read aloud), Web Audio (tick sound and microphone level), Blob download.
No libraries, no build step, no network requests.

## Credits

- Sample questions are written for this demo (synthetic, no student data).
- No libraries, datasets or outside assets.
- An AI assistant (Claude) helped write the code, this README and the demo
  narration script. I chose the idea and reviewed and tested the app.
- Demo video: [youtu.be/TIrH2rVF9a4](https://youtu.be/TIrH2rVF9a4). The
  narration is the Windows text-to-speech voice Microsoft David.
- Built for [AccessED Hacks 2026](https://devpost.com/software/oneswitch-quiz).
