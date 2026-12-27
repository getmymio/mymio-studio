# Yap! Studio

Open **Add-ons → Studio** in Yap! to edit recordings, prepare clips and record narration with your saved voices.

## Resume an edit

Open Studio in the same browser at the same address. Each recording keeps its timeline, playhead, unfinished trims, caption work and tool settings. **Saved versions → Recover previous edit** opens the last autosave for review. Save a named version before trying a different cut.

Product demo remembers its own scenes and media. Voiceover keeps the script, attached video and mix in **Saved projects**. Keep the original recordings and export anything you need to keep if you clear browser data.

## Edit a recording

1. Open **Video editor** and choose a recording, or bring in an OBS replay from **Stream sources**.
2. Drag the handles on the **Source** ruler, or hold **Shift** and drag to mark a new range. Add the range, then drag clips into order on the **Video** track. Right-click the ruler, a cut, or a caption for its actions. Use **Exact times** for precise entry or **Shortcuts** to change the keys.
3. Use **Captions** to analyze speech, correct lines, or select timed words to cut from the picture and sound. Review suggested pauses and filler words before removing them. **Undo** restores the last set of cuts.
4. Open **Export** to choose the frame, preview and download the result, or send it to **Voiceover** for narration.

For episodes sent from **Guest Room**, open **Tools → Episode layout and sound** to audition independent recordings, choose a speaker layout, and adjust each microphone. Save a layout to use it on the next episode. Render a draft to check the edited mix and camera changes before downloading.

## Make short clips from a stream

1. In **Video editor → Clip Farm**, upload a stream of up to four hours and 32 GiB, or use the open recording. Choose the categories, length range, minimum score and layout. Use local speech analysis or bring SRT or WebVTT captions.
2. Choose **Find clips**. In **Review**, check the cut and layout. Open **Regions** to correct a camera or chat box for a scene, or draw an object to follow. Press **A** to accept or **R** to reject and advance.
3. Under **Exports**, render the accepted clips and download each MP4 and its available subtitles. If a moment is missing, go back to **Scan → Find by phrase** and enter words from the saved captions. Earlier scans keep their decisions.

## Plan YouTube releases

Install [Yap! 0.2.4](https://github.com/getmymio/mymio-app/releases/tag/v0.2.4) or later. In **Add-ons**, install or update **Studio** to 0.1.1 or later. Restart Yap! after updating.

Open **Studio → YouTube** for finished edits, voiceovers and Clip Farm exports. **Add MP4** saves a local copy of a video from your computer (up to 2 GB). Preview a video, edit its title and description, then **Save draft** or **Approve**. Neither action uploads the file.

1. For your own channel, open [Google Personal setup](https://console.cloud.google.com/auth/overview/personal) with the Google account that manages it. Choose **Desktop app** and **Download JSON** before closing the setup window. Enable [YouTube Data API v3](https://console.cloud.google.com/apis/library/youtube.googleapis.com) in that project. Keep the file private. [Personal projects only work for their creator](https://support.google.com/cloud/answer/15549945).
2. Choose **Connect YouTube → Choose desktop client JSON**. Load the file, click **Connect YouTube** again and sign in on Google. For a shared project, follow the External setup instructions in the app.
3. Filter and sort the library, then choose **Plan releases**. Set the audience and select **Schedule public releases**. Enable **Separate schedule for Shorts** to give each format its own calendar. For example, choose Wednesday at 18:00 for full videos and every day at 12:00 for Shorts.
4. Review dates in publication order and confirm the channel. Confirmation approves included drafts. Keep Yap! open during transfers, which start up to seven days before release. Check **Transfers** for progress and **Upcoming** for dates YouTube has accepted.

For videos already uploaded through this installation, open **History → Plan private uploads**. YouTube allows scheduling private videos that have never been published. Grant video management permission when prompted to set dates without reuploading. For a single new video, use **Ready → Upload or schedule**.

In **Clip Farm → Prepare my week**, choose a saved recording, a YouTube or Twitch link, or an earlier export. Enable **Watch a Twitch channel** to check for finished streams while Yap! is running. Use recordings you have permission to download and publish.

Review the vertical cuts, edit titles and descriptions, and approve your picks. Open **Connect YouTube** once to choose a Google desktop OAuth client file and sign in. Under **Approved**, choose an audience and visibility. For scheduled releases, check each local time and confirm the channel. Keep Yap! running until transfers finish. Check **Uploads** before retrying an interrupted transfer.

## Make a product video

1. Open **Video editor → Product demo**. Drop clips and screenshots in order, capture a tab or open **Plan a walkthrough** to find useful moments in a recording. A short brief helps match speech and screen changes.
2. Review each suggestion. Screen text and picture checks sample a few frames. Watch the full sequence and cover any sensitive information before sharing.
3. In **Scenes**, choose a layout and set the movement and transition. Add a second view for a camera or B-roll. Pin layouts you want to keep before using automatic layout.
4. Save a named version in **Screens**. Keep imported recordings available on this computer. Use **Design** to set your logo, colors and output shape. **Export** renders the video and offers separate caption and chapter downloads.
5. Open **Publishing notes & web captions** to check the text or save WebVTT captions. Pause the finished video to save a full-resolution PNG. **Design → Brand & typography → Share a style** transfers your logo and design choices without sharing footage.

**Improve recording** creates a separate copy for repairs, stabilization and replacement lines. Compare both takes before switching. To bring a repaired soundtrack into a presentation, export the timeline first and use **Use finished edit**.

### Show a click or drag

Choose a screen in **Product demo → Mouse**. Pick a pointer and use **Set target** to place the action. Use **Draw path** to trace a movement, including pauses. For a drag, choose **Drag**, then set both ends or draw the route.

Scrub to the moment you want and press **At playhead**. **Preview gesture** replays that part of the scene. Click sounds are off by default. Reduced motion keeps the pointer still and mutes clicks.

## Build a release archive

Run `npm ci` in the Mymio host SDK checkout, then run `node scripts/build.mjs ../mymio` from this repository. Run `python scripts/package.py .build/site` to create `dist/studio.zip`.

The extension keeps its existing `/studio/` URLs. Mymio Heart continues to run speech, clip and video processing jobs.
