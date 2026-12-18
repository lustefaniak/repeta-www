# repeta-www

The landing page on https://www.repeta.it, served by GitHub Pages. The app is on https://app.repeta.it.

The DNS records are in the infra/ folder of the private repeta repository.

## The promo film and the pictures

The page uses these files in `img/`:

- `img/promo.mp4` is the full film with sound. The page plays it in a dialog when a visitor clicks "Obejrzyj film (30 s)".
- `img/promo.pl.vtt` holds the Polish captions of the film.
- `img/promo-teaser-1280.mp4` and `img/promo-teaser-640.mp4` are a short silent loop: two seconds from the camera and the moment of the hero picture, then three wide studio shots. So the poster and the first frame of the teaser are the same picture, and the hero does not jump when the teaser starts. The hero plays the 640 copy on phones. It does not play with reduced motion or with Save-Data.
- The other pictures are stills rendered for the page, not frames of the film: `img/hero-*.webp`, `img/hero-phone-*.webp`, `img/round-*.webp` (the five steps of one question), `img/cast-astronaut-*.webp`, `img/finale-*.webp` and `img/og.jpg`, the picture of a shared link. They have no motion blur and no captions.

To replace the film with a new render, run these commands from the repository root.
`SRC` is the new film with its music. `WORK` is the folder with the frames of each shot that `tools/render-promo.mjs` in the app repository writes. `HERO` is the start of the teaser, from `node tools/render-promo.mjs <out> --teaser` (it goes to `<out>/teaser/hero/`).

```sh
SRC=/path/to/promo-final.mp4
WORK=/path/to/promo/work
HERO=/path/to/out/teaser/hero
ffmpeg -y -i "$SRC" -vf "scale=-2:'min(1080,ih)'" -c:v libx264 -preset slow -crf 32 -profile:v high -pix_fmt yuv420p \
  -c:a aac -b:a 128k -movflags +faststart img/promo.mp4
for s in 1280:33 640:33; do
  w=${s%:*}; crf=${s#*:}
  ffmpeg -y -framerate 30 -pattern_type glob -i "$HERO/f*.png" -framerate 30 -i "$WORK/question/f%04d.png" \
    -framerate 30 -i "$WORK/reveal/f%04d.png" -framerate 30 -i "$WORK/open/f%04d.png" \
    -filter_complex "[0]scale=$w:-2,setsar=1[a];[1]scale=$w:-2,setsar=1[b];[2]scale=$w:-2,setsar=1[c];[3]scale=$w:-2,setsar=1[d];[a][b][c][d]concat=n=4:v=1,format=yuv420p" \
    -c:v libx264 -preset slow -crf "$crf" -profile:v high -an -movflags +faststart "img/promo-teaser-$w.mp4"
done
```

To make the pictures again, render the stills in the app repository with `node tools/render-promo.mjs <out> --page`. They go to `<out>/page/`. The answer boards of step 2 are the pieces of the film's peek, in `$WORK/peek/` (render the film first). Then run these commands from the repository root:

```sh
P=/path/to/out/page
PEEK=$WORK/peek
magick "$P/round-board.png" -modulate 80 \
  \( "$PEEK/question.png" -resize 1060x \) -gravity north -geometry +0+150 -composite \
  \( "$PEEK/blue.png" -resize 520x \) -gravity northwest -geometry +36+660 -composite \
  \( "$PEEK/orange.png" -resize 520x \) -gravity northwest -geometry +596+660 -composite \
  \( "$PEEK/yellow.png" -resize 520x \) -gravity northwest -geometry +596+900 -composite \
  \( "$PEEK/lit.png" -resize 676x \) -gravity northwest -geometry -42+849 -composite \
  "$P/round-board-peek.png"
for w in 640 960 1600; do magick "$P/hero.png" -alpha off -resize ${w}x -quality 80 img/hero-$w.webp; done
# The phone's hero is the middle of the hero at 4:3, as the page crops the teaser there.
for w in 640 960; do magick "$P/hero.png" -alpha off -gravity center -crop 1920x1440+0+0 +repage -resize ${w}x -quality 80 img/hero-phone-$w.webp; done
for n in question think right wrong; do
  for w in 480 864; do magick "$P/round-$n.png" -alpha off -resize ${w}x -quality 80 img/round-$n-$w.webp; done
done
for w in 480 864; do magick "$P/round-board-peek.png" -alpha off -resize ${w}x -quality 80 img/round-board-$w.webp; done
for w in 640 960 1440; do magick "$P/cast-astronaut.png" -alpha off -resize ${w}x -quality 80 img/cast-astronaut-$w.webp; done
for w in 640 960; do magick "$P/finale.png" -alpha off -resize ${w}x -quality 80 img/finale-$w.webp; done
magick "$P/hero.png" -alpha off -gravity center -crop 2560x1344+0+0 +repage -resize 1200x630 -quality 82 -strip img/og.jpg
```

If a picture changes what it shows, change its `alt` text in `index.html` too.

Keep `img/promo.mp4` below about 8 MB, the 1280 teaser below about 1.3 MB and `og.jpg` below 300 KB. If a file is larger, increase `-crf` (or decrease `-quality`) by 1 or 2.

If the new film has different shots or lines, write the captions again. The start of each shot and the second of each line are in `SHOTS` in `tools/render-promo.mjs`. To measure the lines, mix the voice files alone at those seconds (`adelay`) and run `ffmpeg -i voices.wav -af silencedetect=noise=-40dB:d=0.12 -f null -`. The music in the film covers the pauses, so silencedetect on the film itself does not find them. Check the cuts with `ffmpeg -i img/promo.mp4 -vf "select='gt(scene,0.25)',showinfo" -an -f null -`.

Update `uploadDate` and `duration` of the `VideoObject` in `index.html` too.
