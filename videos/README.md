# Videos

Short videos made with [HyperFrames](https://github.com/heygen-com/hyperframes): each one is an HTML page that is rendered frame by frame to MP4.

| Folder | What it is | Rendered file |
| --- | --- | --- |
| `property-listing/` | 15 s vertical (1080×1920) listing video for Reels, TikTok and WhatsApp Status. **Details are placeholders.** | `skr-listing-sample.mp4` |
| `demo/` | 6 s landscape test video ("Now Listing / Your Next Home"). | `now-listing-demo.mp4` |

## Change and re-render a video

1. Edit the text in the folder's `index.html`. The property video lists every field to change in the comment at the top of the file.
2. In that folder, check it, then render it:

```bash
npx hyperframes check
npx hyperframes render --output my-video.mp4
```

Needs Node.js 22+ and FFmpeg. The animation library is kept in `vendor/` so the videos render without loading it from a CDN.
