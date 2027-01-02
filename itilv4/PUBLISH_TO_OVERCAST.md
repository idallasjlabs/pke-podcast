# Publishing to Overcast

1. Create or place final audio files into `Podcast/itilv4/audio`.
   - Name files with episode numbers, for example:
     - `episode_01.mp3`
     - `episode_02.mp3`
     - `episode_03.mp3`
2. Regenerate feed:
   - `python3 scripts/podcast_builder.py --topic "ITILv4" --episodes 3 --base-url "https://idallasjlabs.github.io/pke-podcast"`
3. Host this folder publicly (GitHub Pages, S3 static site, or any web host).
4. In Overcast, add podcast by URL using:
   - `https://idallasjlabs.github.io/pke-podcast/feed.xml`
5. Add the subscribed show episodes to a playlist in Overcast.
