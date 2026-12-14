# Animation Video Platform

Private MVP of a stickman animation studio powered by the Gemini API.

- Bring your own Gemini API key: paste it inside the app. It is stored only in your browser (localStorage) and sent only to Google (`generativelanguage.googleapis.com`). No key is included in this repository.
- Enter a topic, pick character style (#7 Dark Shadow dark-neon or red-cap hero), duration and language.
- Gemini writes the hook, scene-by-scene script, thumbnail text, caption and hashtags.
- The built-in renderer animates a 9:16 (1080x1920) preview with kinetic headlines, diagrams, karaoke captions and a "Follow for more content" end-card.
- Voice: Gemini TTS, uploaded voiceover audio, or browser-voice preview.
- Export video (MP4 where the browser supports it, WebM otherwise), cover PNG, SRT captions and a posting pack.
- A demo project loads without a key for testing preview and export.

## Deploy (GitHub Pages)

This is a single static `index.html` with no build step. Enable GitHub Pages for the repository (Settings -> Pages -> Deploy from branch `main`, root) and the site is served at `https://<owner>.github.io/<repo>/`.

Note: a GitHub Pages site is publicly reachable by URL even when the source repository is private (private-repository Pages requires GitHub Pro/Team/Enterprise; access-controlled private sites require Enterprise Cloud). The bring-your-own-key design means no secret is exposed by the public page.
