# chartword product page

A single static page (`docs/index.html`) with short silent clips cut from screen recordings.
No build step and no JavaScript framework.

```
docs/                 what GitHub Pages serves
  index.html
  media/              <clip>.mp4 (H.264), <clip>.webm (VP9), <clip>.jpg (poster)
  .nojekyll           serve files as they are, without Jekyll
videos/
  raw/                the screen recordings, never changed (not in git)
  cutlist.yaml        which parts of which recording make each clip, crops, blurs, captions
tools/render.py       renders the cutlist into docs/media
```

## Preview

```sh
cd docs && python3 -m http.server 8000
```

Open http://localhost:8000. Clips below the first screen load as they come near the view.

## Re-render the clips

Edit `videos/cutlist.yaml`, then:

```sh
FFMPEG=/path/to/ffmpeg python3 tools/render.py              # every clip
FFMPEG=/path/to/ffmpeg python3 tools/render.py members      # one clip
```

It needs ffmpeg built with libx264 and libvpx-vp9, and `ruby` (it reads the YAML with
Ruby's standard library; macOS ships it). Each mp4 is encoded at CRF 26 and again at a
higher CRF until it is at most 2 MB (`CLIP_MAX_MB`). The recordings in `videos/raw` are
only read.

## Before publishing

The page's address (`https://nivolon.github.io/chartword/`), the contact address and the
LinkedIn link are set in `docs/index.html`, and the address in `media/posts/*.md`. Still to do:

| What | Where |
|---|---|
| TODO: minimum CPU, RAM and disk; Windows | `docs/index.html`, Requirements, "What do I need to run it?" |
| TODO: data volume and backtest speed | `docs/index.html`, Requirements, "How much data and how fast?" |
| Booking link (optional) | `docs/index.html`, Contact: set the `href` of "Book a 20-minute call"; while it is `""` the link is hidden |

TODO items show in yellow on the page. Social previews need the absolute `og:image`
address; check one with a link preview tool after publishing.

## Social cuts

```sh
FFMPEG=/path/to/ffmpeg python3 tools/social.py                     # every cut and still
FFMPEG=/path/to/ffmpeg python3 tools/social.py youtube_demo        # one cut
FFMPEG=/path/to/ffmpeg python3 tools/social.py --stills x          # stills only
```

They reuse the approved segments of `videos/cutlist.yaml`; `videos/social.yaml` adds the
burned-in captions, the per-segment crops for vertical video and the section cards. Text is
drawn by ffmpeg (`drawtext`) with system fonts (`FONT_BOLD`, `FONT_REGULAR`).

| File | Format |
|---|---|
| `media/out/linkedin/linkedin_main.mp4` | 1080x1350, 56 s |
| `media/out/linkedin/linkedin_arbitrage.mp4` | 1080x1350, 24 s |
| `media/out/reddit/reddit_arbitrage.mp4` | 1920x1080, 24 s |
| `media/out/reddit/reddit_*.png` | latency sweep, trade timeline, backtest summary |
| `media/out/youtube/youtube_demo.mp4` | 1920x1080, 2:35, a 2 s card before each section and a 4 s closing card |
| `media/out/youtube/youtube_thumbnail.jpg` | 1280x720 |
| `docs/media/og-image.jpg` | 1200x630 |
| `media/out/timeline.json` | durations and the demo's chapter times |

Post drafts are in `media/posts/`.

## Publish on GitHub Pages

The repository `nivolon/chartword` serves `docs/` from the `main` branch (Settings, Pages,
"Deploy from a branch", `main`, `/docs`). Every push to `main` updates the page at
https://nivolon.github.io/chartword/ a minute or two later. Every path in the page is
relative, so it also works under a custom domain.

`videos/raw/`, `videos/frames/` and `media/out/` are not in git (see `.gitignore`): keep the
recordings elsewhere and rebuild `media/out` with `tools/social.py`.
