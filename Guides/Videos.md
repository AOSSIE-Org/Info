# Project Videos

How to make a teaser or explainer video for an AOSSIE project.

## Teaser or explainer?

| | Teaser | Explainer |
|---|--------|-----------|
| Goal | Spark interest: "Why should I care?" | Teach: "What is it and how do I use it?" |
| Where | Social media, announcements, GSoC showcases | README, docs, releases, onboarding |
| Length | 30–45 s, **max 60 s** | 60–90 s, **max 120 s** |
| Pace | Fast cuts, 1–3 s per shot, synced to the music | Steady and easy to follow |
| Product UI | Quick glimpses of the best features | **At least 60% of the runtime** |
| Sound | Upbeat music; text callouts, optional voiceover | Voiceover with subtitles; music, if any, ducked below it |

Flagship projects should have both: the teaser brings people in from social media, the explainer
sits in the README.

## Rules for every video

- Start with the official [AOSSIE intro](../Brand/Media%20Assets/AOSSIE%20Intro%20Video/) (2–3 s)
  and end with the closing card (inviting viewers to star the repo and join Discord). The length
  limits include both.
- Use only music whose licence allows your use, and follow its terms. Put any required attribution
  (artist, title, licence, source, changes made) in the PR description.
- No third-party watermarks. Remove watermarks from free tiers (e.g. with
  [Online Video Cutter](https://online-video-cutter.com/remove-logo)) before adding the bumpers.
- Show only features that exist, and never show tokens, API keys or private data.
- Export 1920×1080 (16:9), 30 or 60 fps (60 preferred), H.264/AAC MP4.

## Recording

Use a clean browser window (no extra tabs, bookmarks bar or personal extensions), zoom to
110–125% so text is readable on phones, and move the mouse deliberately. Record at 1080p 60 fps
with [OBS Studio](https://obsproject.com/) or your OS's recorder.

## Tools

- **[CapCut](https://www.capcut.com/)** (recommended): free; text presets, beat detection, auto-captions,
  voiceover recording with noise reduction, audio ducking, zooms and callouts, watermark-free
  1080p exports (check the settings, as this varies by platform and assets).
- **[Arcade](https://app.arcade.software/)**: AI-assisted screen capture that follows your clicks.
  The free tier has 200 credits a month (50 per 30 s generated; manual edits are free) and adds a
  watermark.
- **DaVinci Resolve** or **Clipchamp**: free alternative editors.

Music: [YouTube Audio Library](https://studio.youtube.com/), [Pixabay Music](https://pixabay.com/music/)
(no attribution needed), [Free Music Archive](https://freemusicarchive.org/) (CC0 or CC-BY),
[Incompetech](https://incompetech.com/) and [Bensound](https://bensound.com/) (CC-BY), or CapCut's
"Commercial Use" library.

## Making a teaser

1. **Hook in the first 3 seconds**, e.g. as text over the intro: a question ("Struggling to track
   contributor impact across 50+ repos?") or a bold statement.
2. **Storyboard:** intro and hook (0–3 s), the problem (to 8 s), "Introducing [Project]" with logo
   (to 15 s), 2–3 impressive features of 2–4 s each (to 35 s), the value in a few words ("Open
   source. Fast. In-browser.", to 42 s), closing card.
3. **Music:** upbeat instrumental at 115–135 BPM (electronic, future bass, tech), no loud vocals.
   Cut on the beat. Without voiceover, aim for about −14 LUFS, with true peaks between −1 and −3
   dBTP; with voiceover, duck the music to −20 to −25 dB under speech.
4. **Edit:** zoom into key buttons and graphs; use bold, high-contrast sans-serif text.
5. Also export a vertical (1080×1920) or square (1080×1080) version for mobile feeds, and keep the
   file under about 50 MB.

## Making an explainer

1. **One takeaway:** write the sentence viewers should remember, e.g. "OrgExplorer turns GitHub
   organization data into interactive dashboards of contributors, repository health and activity."
   Know what the project does, for whom, and which pain it removes.
2. **Pick 2–3 workflows** that prove it (e.g. load an organization, explore the contributor graph,
   view the bus-factor analysis), rather than touring every button.
3. **Write the script** at 130–140 words a minute (about 130–160 words): problem, solution, one
   or two feature demos, summary, between the intro and the closing card.
4. **Record** the screen, then the voiceover in a quiet room with a decent microphone, in a natural,
   friendly tone.
5. **Edit:** add subtitles in the lower third with strong contrast; keep any music at −22 to −26 dB
   under speech; cut loading spinners and pauses, and speed up typing 1.5–2×; drop generic stock
   footage. Keep the file under about 100 MB.

## Before you submit

- [ ] Length within limits, bumpers included
- [ ] Intro and closing card present
- [ ] Music licensed, attribution in the PR
- [ ] No watermarks, no secrets on screen
- [ ] Text readable on a phone
- [ ] Teaser: snappy cuts on the beat. Explainer: real UI ≥ 60%, clear voiceover, subtitles
- [ ] 1920×1080, 30/60 fps, H.264 MP4
