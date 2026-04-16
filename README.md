# GeoTag + UTM Studio

A complete local SEO tool for geotagging images and generating UTM URLs.

## Features

- 🖼 **Image Geotagger** — Embeds GPS coordinates + keywords into EXIF, XMP & IPTC metadata
- 🔗 **UTM Generator** — Auto-generates UTM tracking URLs from your sheet data
- 📊 **Sheet Data** — Browse and filter all 820 keywords across 90 projects & 6 employees
- ⚙️ **Google Sheet Sync** — Connect your live Google Sheet to update data instantly

## Hosted

Live at: [your-site.netlify.app](https://your-site.netlify.app)

## Deploy

### Netlify (drag & drop)
1. Go to [app.netlify.com](https://app.netlify.com)
2. Drag this folder into the deploy zone
3. Done ✓

### GitHub + Netlify (auto-deploy)
1. Push this repo to GitHub
2. Connect repo in Netlify → Build settings → Publish directory: `.`
3. Every push auto-deploys

## Usage

1. Select **Employee** → **Project** → **Keyword**
2. Upload an image
3. Click **Embed GeoTag** → Download geotagged image
4. Switch to **UTM Generator** tab to copy tracking URLs

## Tech

- Pure HTML/CSS/JS — zero dependencies, no build step
- EXIF (9 tags) + XMP + IPTC APP13 metadata injection
- All processing in-browser — no server, no uploads
