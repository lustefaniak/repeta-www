# repeta-www

The landing page on https://www.repeta.it, served by GitHub Pages. The app is on https://app.repeta.it.

The DNS records are in the infra/ folder of the private repeta repository.

## The promo film

The page shows the film in `img/`:

- `img/promo.mp4` is the full film with sound. The page plays it when a visitor clicks "Obejrzyj film z dźwiękiem".
- `img/promo-teaser.mp4` is a short silent loop from the film. The page plays it muted until that click.
- `img/promo-poster.jpg` is one frame of the film. The page shows it before the video loads.

To replace the film with a new render, run these commands from the repository root. `SRC` is the new render.
Keep the file names, so that `index.html` does not change.

```sh
SRC=/path/to/promo-final.mp4
ffmpeg -y -i "$SRC" -vf "scale=-2:'min(1080,ih)'" -c:v libx264 -preset slow -crf 23 -profile:v high -pix_fmt yuv420p \
  -c:a aac -b:a 128k -movflags +faststart img/promo.mp4
ffmpeg -y -ss 5 -t 8 -i "$SRC" -an -vf "scale=-2:'min(720,ih)'" -c:v libx264 -preset slow -crf 27 -profile:v high -pix_fmt yuv420p \
  -movflags +faststart img/promo-teaser.mp4
ffmpeg -y -ss 12.3 -i "$SRC" -frames:v 1 -q:v 3 img/promo-poster.jpg
```

Keep `img/promo.mp4` below about 8 MB. If it is larger, increase `-crf` by 1 or 2.
If the new film has different shots, change the `-ss` times: the teaser starts at the first time, the poster is the frame at the second time.
The poster is 960x540 now. If the new poster has a different size, it still fits, as the page sets a 16:9 box.
