# repeta-www

The landing page on https://www.repeta.it, served by GitHub Pages. The app is on https://app.repeta.it.

The DNS records are in the infra/ folder of the private repeta repository.

## The promo film and the pictures

The page uses these files in `img/`:

- `img/promo.mp4` is the full film with sound. The page plays it in a dialog when a visitor clicks "Obejrzyj film (30 s)".
- `img/promo.pl.vtt` holds the Polish captions of the film.
- `img/promo-teaser-1280.mp4` and `img/promo-teaser-640.mp4` are a short silent loop of three wide studio shots. The hero plays the 640 copy on phones. It does not play with reduced motion or with Save-Data.
- `img/hero-*.webp` and `img/og.jpg` come from one frame of the render. `og.jpg` is the picture of a shared link.

To replace the film with a new render, run these commands from the repository root.
`SRC` is the new film. `WORK` is the folder with the frames of each shot that `tools/render-promo.mjs` in the app repository writes.

```sh
SRC=/path/to/promo-final.mp4
WORK=/path/to/promo/work
ffmpeg -y -i "$SRC" -vf "scale=-2:'min(1080,ih)'" -c:v libx264 -preset slow -crf 23 -profile:v high -pix_fmt yuv420p \
  -c:a aac -b:a 128k -movflags +faststart img/promo.mp4
for s in 1280:32 640:33; do
  w=${s%:*}; crf=${s#*:}
  ffmpeg -y -framerate 30 -i "$WORK/question/f%04d.png" -framerate 30 -i "$WORK/reveal/f%04d.png" -framerate 30 -i "$WORK/open/f%04d.png" \
    -filter_complex "[0][1][2]concat=n=3:v=1,scale=$w:-2,format=yuv420p" -c:v libx264 -preset slow -crf "$crf" -profile:v high -an \
    -movflags +faststart "img/promo-teaser-$w.mp4"
done
magick "$WORK/question/f0001.png" -alpha off -gravity center -crop 1920x1008+0+0 +repage -resize 1200x630 -quality 82 -strip img/og.jpg
for w in 640 960 1600; do magick "$WORK/question/f0001.png" -alpha off -resize ${w}x -quality 80 img/hero-$w.webp; done
for w in 640 960; do magick "$WORK/question/f0090.png" -alpha off -gravity center -crop 1440x1080+0+0 +repage -resize ${w}x -quality 80 img/hero-phone-$w.webp; done
```

Keep `img/promo.mp4` below about 8 MB, the 1280 teaser below about 1.3 MB and `og.jpg` below 300 KB. If a file is larger, increase `-crf` (or decrease `-quality`) by 1 or 2.

If the new film has different shots or lines, write the captions again. The start of each shot and the second of each line are in `SHOTS` in `tools/render-promo.mjs`. To measure the lines, mix the voice files alone at those seconds (`adelay`) and run `ffmpeg -i voices.wav -af silencedetect=noise=-40dB:d=0.12 -f null -`. The music in the film covers the pauses, so silencedetect on the film itself does not find them. Check the cuts with `ffmpeg -i img/promo.mp4 -vf "select='gt(scene,0.25)',showinfo" -an -f null -`.

Update `uploadDate` and `duration` of the `VideoObject` in `index.html` too.
