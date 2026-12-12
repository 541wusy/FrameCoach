# FrameCoach

A web app that helps hobbyist photographers shoot like the work they admire.

You upload your own photos and a few reference photos whose style you like. FrameCoach reads the camera data in your photos, asks a vision model to describe each image, compares your style with the references, and writes a short **shooting recipe**: concrete things to try on your next shoot, each one tied to evidence from your own photos. If your photos span enough time, it also shows **how your photography has changed** and whether that change is toward or away from the references.

This is a course project for BUS 43100 (Autumn 2026). It is a working prototype that I have tested on my own photo collection, not a finished product. See [Status](#status) for what has and has not been tested.

## Try it (no install, no API key)

**Live app: https://framecoach.onrender.com**

* The first visit after the app has been idle can take 30 to 60 seconds while the free server wakes up. Please wait and do not refresh.
* No photos to hand? On the first page press **Load sample photos and references**. It loads 15 example photos and 5 reference photos (all mine) and runs them through the real pipeline (real model calls). Loading and analysis take about 10 to 20 seconds. Then press **Generate recipe**, which takes about 30 seconds. The whole walk-through takes about a minute; please wait for each step to finish.
* Using your own photos: JPEG only, and the file must still contain its camera data (EXIF) for the camera statistics and dates. Photos shared through some chat apps have it removed.
* The model key is kept on the server; you do not need one. Calls are capped per day to limit cost.
* Automatic checks: https://framecoach.onrender.com/tests.html
## Why this exists

Tools already exist that critique single photos, show camera statistics, or edit a picture to look like another. The part I could not find in the products I reviewed is advice on how to *capture* a look you admire. FrameCoach is built around that gap. I do not claim no such tool exists.

I also tested whether FrameCoach is actually better than uploading photos to a general chat assistant. A chat assistant is already good for a small set of photos. The differences I found are about scale and about data the chat assistant does not keep (see [Status](#status)).

## How it works

1. **Camera data is read in your browser** before any image is resized (resizing removes it).
2. **Duplicates are skipped** using a hash of each file, so the same photo is analyzed once.
3. **Images are shrunk** (about 1600 px on the long side) and checked for brightness, saturation and dominant colors by code. Only the reduced image is sent for analysis.
4. **A vision model describes each photo** (subject, composition, light, color mood) in a fixed format.
5. **Code, not the model, computes** the statistics, the gaps between your photos and the references, and the change over time.
6. **The model writes a recipe** of at most seven items. A validator checks each one.

### Design rules

* **Code measures, the model judges.** Camera settings and counts come from the files, never from the model.
* **Every claim is labeled** `Measured`, `Observed` or `Inferred`. Anything said about a reference photo's settings or lighting is `Inferred`, because references usually have no camera data.
* **Advice must cite your own photos.** A recipe item with no evidence is rejected.
* **At least one specific weakness** appears in every report, so it is not pure praise.
* **Never claim what cannot be known.** Specific numbers (for example an exposure compensation) are shown only as a "starting point to try", never as a measurement. Confidence is set by code from the sample size, not by the model. Change over time describes what changed and never says you improved or got worse.
* **Time of day is off by default.** The hour in a photo's time stamp comes from the camera clock, which has no time zone and is often still set to the home zone when you travel. Tick the box on the recipe page only if your camera clocks show the local time where you shoot. Dates are always used to order photos.

## Status

What I have tested (details, screenshots and the full recipes are in [`JOURNAL.md`](JOURNAL.md) and [`evidence/`](evidence/)):

* **Scale:** 100 of my photos uploaded at once and all 100 analyzed (0 failed) in under a minute. A second upload of the same files was recognized as 100 duplicates. The Claude chat assistant took at most 20 files per upload and kept nothing between conversations.
* **Change over time:** the history comparison ran on those 100 photos with 10 references. I checked its notes by hand against my photos. Four of five held up; the fifth, "morning to night", was a time zone artifact of my camera clock. That is why time of day is now off by default.
* **Consistency:** two runs on the same photos and references gave the same five history notes (the second added a sixth), and six of seven advice ideas repeated. The confidence label of one item changed between the runs. A third run, after the time-of-day fix, kept the other notes unchanged.
* **Against a chat assistant:** on 20 photos, a plain question and a question with FrameCoach's rules were both compared with FrameCoach's hand-checked notes. The chat assistant matched fewer of them, and it lost the camera data on upload (it could read it from 4 of 20 files). Its cautious answer was also what exposed the time stamp problem.
* **Code checks:** 70 automatic tests pass (`/tests.html`).

What I have **not** tested, or only weakly:

* Whether following the recipe makes photos better. I followed it myself while travelling (new photos dated Nov 12 to Nov 23, 2026). In a blind choice, two friends picked my new photos as looking more like the references in 8 and 9 of 10 pairs; they liked the new photos better in only 6 of 10 each. Measured by FrameCoach, my new photos moved toward the references on all three numbers it compares (brightness, colour richness, share of tall frames) and the number of gaps it reports fell from 5 to 3. Both parts met the criteria I wrote in advance, but this is two raters, ten photos per set, and pairs I assembled myself.
* Only one photographer, one camera set and one collection. Two periods covering about five months, with the recent one a single month.
* The time-of-day option when it is ticked, on real photos.
* A photo with a badly wrong date (for example a clock reset to a default year) can still distort the periods.
* JPEG only. No HEIC or RAW. No accounts; data lives in your browser.

## Run it

Needs Python 3 only (no packages to install) and an Anthropic API key. The browser loads the EXIF library from a CDN, so it needs internet.

```
git clone https://github.com/541wusy/FrameCoach.git
cd FrameCoach
```

Create a file named `.env` in this folder (never commit it):

```
ANTHROPIC_API_KEY=your-key
```

Optional settings in `.env`: `MODEL_FAST`, `MODEL_STRONG`, `PORT` (default 8000), `DAILY_MAX_CALLS` (default 1000), `PER_MIN_PER_IP` (default 300).

```
python server.py
```

Open http://localhost:8000. Upload your photos in **My photos**, then reference photos and **Generate recipe** in **Reference & recipe**. Open http://localhost:8000/tests.html to run the tests; the page ends with "70 passed, 0 failed".

The server only listens on your own computer and holds the API key; the browser never sees it. If you change the code and the page looks unchanged, force-refresh the browser (Ctrl+F5).

## Repository

* `server.py`, `web/`: the app (Python server, plain JavaScript front end).
* `JOURNAL.md`: weekly record of what I did, what failed and what I decided.
* `evidence/`: screenshots, recipes, chat assistant answers and test output. `result/` holds the recipe and comparison outputs.
* `snapshots/`: copies of earlier versions of the prompts and code.
* `docs/`: the developer specifications.
