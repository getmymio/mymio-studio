# Mymio Studio

Studio adds video editing, captions, clip preparation and voiceover tools. Open **Extensions** in Mymio to install it. Studio shares the existing voice profiles and models from Mymio Heart.

## Build a release archive

Run `npm ci` in the Mymio host SDK checkout, then run `node scripts/build.mjs ../mymio` from this repository. Run `python scripts/package.py .build/site` to create `dist/studio.zip`.

The extension keeps its existing `/studio/` URLs. Mymio Heart continues to run speech, clip and video processing jobs.
