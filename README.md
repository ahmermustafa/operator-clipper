# Operator Clipper

Operator Clipper is a small Python tool that turns a streamer's live-stream recording (VOD) into short vertical clips and uploads the approved ones as YouTube Shorts.

**[Privacy Policy](PRIVACY.md)** | **[Terms of Service](TERMS.md)**

**YouTube channels:** [GTA 6 - Clipping Channel](https://www.youtube.com/@gta6clipping-muse) | [Ahmar Mustafa SEO](https://www.youtube.com/@ahmar_seo_consultant)

## How it works

1. The tool downloads a streamer's VOD (or the newest part of a long marathon VOD).
2. It cuts the VOD into short candidate clips and scores each one.
3. A human reviews every clip before anything is posted. This is manual mode: nothing auto-posts, and a clip whose first 3 seconds are dull is rejected even if the later moment is good.
4. Approved clips are uploaded as YouTube Shorts with a custom thumbnail taken from the hook frame.
5. Lacy clips follow his $30,000 Reach / Content Rewards campaign rules, including #Lacy in the description, and each clip link is submitted to Content Rewards within 30 minutes of posting.

## Channels

The tool posts to two channels the operator owns:

- **GTA 6 - Clipping Channel** ([@gta6clipping-muse](https://www.youtube.com/@gta6clipping-muse)): 10 clip Shorts per day, from streamers who allow short-form clipping (CarryMinati streams, Ducky Bhai streams, and Lacy under his Content Rewards campaign).
- **Ahmar Mustafa SEO** ([@ahmar_seo_consultant](https://www.youtube.com/@ahmar_seo_consultant)): 1 SEO reel per day.

## YouTube Data API usage

The tool uses the YouTube Data API v3 for uploads (`videos.insert`, 1,600 units each), thumbnails (`thumbnails.set`, 50 units each), and a small number of read calls. Daily usage is about 18,150 units for 11 uploads (1 SEO reel + 10 clips) plus thumbnails. The quota request is 50,000 units per day, which leaves headroom for growth.

## Architecture

![Architecture diagram](architecture-diagram.png)

## User flow

![User flow diagram](user-flow-diagram.png)

## Privacy and terms

- [Privacy Policy](PRIVACY.md): what data the tool accesses through the YouTube Data API, and how to ask for a copy or deletion of personal data.
- [Terms of Service](TERMS.md): the terms for this tool and this repository.

## Contact

Ahmar Mustafa, Freelance SEO Consultant. Email: contact@ahmarmustafa.com. Website: https://ahmarmustafa.com
