# GoDisai brand kit

The lighthouse mark and the GO திசை wordmark from the site, exported in every size we use. The files live in
`static/brand/kit/`, so the site can serve them at `/static/brand/kit/...`.

| Folder | What is in it | Use it for |
| --- | --- | --- |
| `icon/` | White lighthouse on a blue rounded square, 16 to 1024 px, `favicon.ico`, and a square-cornered `maskable-512` | Favicons, app icons, home-screen icons |
| `mark/` | The lighthouse alone on a transparent background, in ink and in white, 128 to 1024 px | Small spaces, watermarks, slide corners |
| `wordmark/` | Lighthouse and GO திசை side by side (400 to 3200 px wide) and stacked (512 to 2048 px), in ink and in white | Headers, slides, documents, video intros |
| `svg/` | The mark and the app icon as SVG | Print and anything that needs to scale. The wordmark has no SVG because its text needs the Baloo Thambi 2 font |
| `social/` | YouTube thumbnail 1280 x 720, link preview 1200 x 630, square post 1080 x 1080, YouTube channel banner 2560 x 1440, profile picture 800 x 800 | Video thumbnails, WhatsApp and LinkedIn previews, Instagram posts, channel art, profile pictures |

Use the white versions on dark or photo backgrounds and the ink versions everywhere else. The profile picture has
square corners on purpose, because YouTube, WhatsApp and LinkedIn crop it to a circle themselves. The channel
banner keeps everything inside the 1546 x 423 middle area that YouTube shows on every device.

## Make a thumbnail for a video

```bash
python3 design/brand-kit/render.py yt --title "Docker|in *one hour*" --sub "ஒரு மணி நேரத்தில் Docker" --chip "Session 1" --out docker.png
```

In the title, `|` starts a new line and `*words*` turn blue. `--chip` is the yellow label at the top and `--sub` is
the line under the title. The same options work with `og`, `square` and `banner`.

## Make the whole kit again

```bash
python3 design/brand-kit/render.py
```

It needs Playwright with Chromium (`pip install playwright`, then `playwright install chromium`) and the network,
because the fonts come from Google Fonts. It stops with an error if a font fails to load, instead of saving a logo
in the wrong font. Each asset is `kit.html` at a fixed size (`kit.css` for the look, `kit.js` for the layout), so
change the design there and run the script again.
