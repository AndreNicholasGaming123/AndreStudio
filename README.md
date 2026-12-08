# AndreStudio

A GitHub Pages-ready browser video editor starter.

## Deploy to GitHub Pages
1. Create a GitHub repository and upload the contents of this ZIP.
2. Ensure `index.html` is in the repository root.
3. Open **Settings → Pages**.
4. Set the source to **GitHub Actions**.
5. Push to the `main` branch. The included workflow deploys automatically.

## Run locally
Open `index.html` in a modern browser. Some browsers restrict media features when opened as a local file; using a local static server is recommended.

## Current starter functionality
- Import local video, audio, and image files.
- Preview selected video and images.
- Add imported media to basic video/audio timeline tracks.
- Choose PC/mobile aspect ratios and custom canvas dimensions.
- Export a previewed video through browser MediaRecorder with selected output dimensions and target bitrate.
- Save a project metadata JSON file.
- Import SF2/SF3 and MIDI files into the session; the SoundFont synth is not yet integrated.

## Important limitations
This is a frontend starter, not a full Clipchamp replacement yet. MediaRecorder exports in real time and browser codec support varies. Selecting 60 FPS is a capture request, not a guarantee of true 60 FPS. MP4 export is only available if the browser reports MP4 MediaRecorder support. The current exporter records the selected video preview and does not yet mix timeline audio tracks. Exact 4K/60 FPS encoding, reliable MP4/H.264, full multi-track compositing, transitions, and SoundFont MIDI synthesis require a dedicated rendering/synthesis implementation (for example, a local FFmpeg backend and a SoundFont synth library).
