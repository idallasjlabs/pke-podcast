# ITILv4 Podcast Package

This folder is organized for sharing and repeatable publishing.

## Structure

- `episode_01/brief.md` - episode content brief
- `episode_01/notebooklm_prompt.md` - interactive NotebookLM generation prompt
- `episode_01/chapter_markers.md` - chapter timestamps for show notes
- `audio/` - final episode audio files
- `cover.png` - podcast artwork
- `feed.xml` - Overcast-compatible RSS feed
- `podcast_plan.json` - local metadata snapshot

## Generate Interactive Audio in NotebookLM

1. Create a NotebookLM notebook named `ITILv4 Deep Dive`.
2. Upload:
   - `episode_01/brief.md`
   - `episode_01/notebooklm_prompt.md`
   - `episode_01/chapter_markers.md`
3. Generate Audio Overview / Deep Dive.
4. Download final audio to any local path (for example `~/Downloads/itilv4-ep1.mp3`).

## Finalize Feed from Downloaded Audio

Run this command from repo root:

```bash
python3 scripts/finalize_notebooklm_episode.py \
  --topic "ITILv4" \
  --audio-file "$HOME/Downloads/itilv4-ep1.mp3" \
  --base-url "https://idallasjlabs.github.io/pke-podcast/itilv4"
```

This copies audio into `audio/`, updates `feed.xml`, and refreshes `podcast_plan.json`.

## Publish and Add to Overcast

```bash
git add Podcast/itilv4
git commit -m "Publish ITILv4 episode 1"
git push origin main
```

Feed URL:

`https://idallasjlabs.github.io/pke-podcast/itilv4/feed.xml`

In Overcast:
1. Tap `+`
2. Tap `Add URL`
3. Paste feed URL

## One-Command Full Automation (NotebookLM Enterprise API)

If NotebookLM Enterprise API is enabled and authenticated, run:

```bash
./pke_control -podcast-auto "ITILv4" -gcp-project "your-gcp-project" -auto-push -overcast-ping
```

This generates audio, writes show notes with additional learning links, updates RSS, pushes to GitHub, and pings Overcast.
