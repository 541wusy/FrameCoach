# Project Journal: FrameCoach

**How this journal was written.** Entries for weeks 3 to 5 were reconstructed afterwards from my conversation history with Claude (written Wednesday of week 6, Nov 4, 2026). Entries for weeks 7 and 8 were reconstructed on Dec 3, 2026 (week 9), not written week by week. Anything I did not record at the time is marked as such, and anything not done is marked "not done". Thanksgiving week (Nov 23 to 29) is not counted as a course week.


## One-page summary (written Dec 3, 2026, week 9)

**What FrameCoach is.** A web app for hobbyist photographers. You upload your photos and a few reference photos you admire. Code reads the camera data and measures brightness, colour and frame shape; a vision model describes each photo; the app writes a short "shooting recipe" of things to try on the next shoot, each tied to named photos of mine, and shows how my photos changed over time. Rule of the design: code measures, the model interprets, and the app does not claim what it cannot know.

**How the project went**

| Weeks | What happened |
|---|---|
| 3 | Dropped my first idea (StartLine, a race finder) after asking where the AI actually is. Moved to photo coaching after a chat assistant could analyze only 8 of my 135 photos. Wrote proposal and spec v1; found that my claim "nobody tracks habits over time" was wrong. |
| 4 | Spec v2; Claude Code built a first demo and, without asking, replaced my planned stack. |
| 5 | Exams, no progress. |
| 6 | First real runs. Found "no camera data" on every photo (a silent error), truncated output, and numbers the model had guessed shown as measured. Three recipe versions. Compared with a chat assistant: it clearly beat an unguided request, but not a well-prompted one. |
| 7 | Confirmed the chat assistant takes at most 20 files and keeps nothing between conversations. |
| 8 | Not done (I was travelling). Moved to week 9. |
| 9 | 100-photo test, history comparison, comparison with the chat assistant, a time zone bug found and fixed, and a test of whether following the recipe changes my photos. |

**Main results (all details and evidence below)**
- **Scale:** 100 photos uploaded at once, all 100 analyzed, 0 failed, in under a minute. Uploading the same 100 again: all 100 recognized as already seen.
- **History comparison:** worked end to end. Four of five notes held up when I checked my photos; the fifth ("morning to night") was wrong.
- **Against a chat assistant (20 photos, the most it allows):** it matched 1 of the 4 reliable notes with a plain question and none with FrameCoach's rules. It also lost the camera data on upload (read from 4 of 20 files), which FrameCoach reads from the original file. Its answer was well written, and its caution about the time stamps was right.
- **Does the recipe change my photos?** I followed an earlier recipe while travelling. Two friends (Booth MBA 2027) blindly picked my new photo as looking more like the references in 8 and 9 of 10 pairs. FrameCoach's own numbers moved toward the references on all 3 measures and its reported gaps fell from 5 to 3. Both met the criteria I wrote before testing. They liked the new photos better in only 12 of 20 choices.

**Failures that taught me something**
- A silent `catch` hid an error and looked like "no data". Diagnose before changing settings.
- Asking for long structured output needs a length budget.
- Tightening the rules fixed the guessed numbers (they now go in a separate "starting point" field, and code, not the model, sets the confidence), but the next recipe became more general and lost a useful point.
- **The time stamp bug (week 9):** FrameCoach told me, with high confidence, that I had moved from morning to night shooting. My camera clock keeps another time zone, so that was an artifact. I only noticed because another tool was more cautious. Time of day is now off by default.

**Who decided what**
- I decided: the change of project; web app with no accounts; reference coaching as the main feature; to add a change-over-time feature; to test the product against a chat assistant at 100 photos; to test whether following the recipe changes my photos, using two friends and my own numbers. I worked out that my camera's time zone caused the time-of-day error and asked for the change.
- Claude suggested or built: the competitor research (I accepted its conclusion), the code and tests, the design of the history comparison, the "time of day off by default" fix, the blind-test design and its criteria written in advance (and the later scaling to ten pairs), and the scripts that prepared the test pairs. In week 4 Claude Code changed my planned stack without asking.

**What I have not verified**
- Whether following the recipe makes photos *better*, only more like the references. Two raters, ten pairs I assembled myself, pairs not always the same scene.
- The planned three-year span: my photos cover about five months, and I did not test how undated or wrongly dated photos are handled.
- The time-of-day option when switched on, on real photos.
- Whether other photographers would use the advice (no interviews yet).

**Where things are:** `evidence/` (screenshots, recipes, chat answers, test output, blind-choice replies), `result/` (recipe outputs), `snapshots/` (earlier code and prompts), `docs/` (specs). Entries for weeks 3 to 5 and 7 to 8 were reconstructed afterwards and are marked as such.

---

## Week 3 (Oct 12 to 18): From a first idea to a new project direction

**Done**

* **Oct 15, first idea review.** Applied the brainstorming scaffold to my first idea, StartLine, an AI race finder for outdoor athletes. I asked where the AI actually is. A script or an API can collect events from structured sources like RunSignup, so a language model only helps with messy free-text listings from small clubs. The recommendation part looked weak at the start because a new product has no user data.
* **Oct 15, where the new idea started.** Tested connecting Claude to a Google Drive folder of about 135 photos and asked for style, shooting and lens advice.
* **Oct 15 to 18, pivot and feasibility.** Decided to change my project and asked Claude how this would differ from uploading photos to a chat assistant. Researched how to connect to people's photos.
* **Oct 18, first documents.** Wrote proposal v1 with the course scaffold and a developer specification v1.
* **Oct 18, competitor research.** Searched for products similar to my idea to see where it overlaps and what is new.

**Worked**

* Splitting the AI part (reading messy pages, describing images) from the non-AI part (APIs, scripts, camera data).
* Once connected, Claude read camera data inside the photo files and gave a specific style summary and lens suggestions.
* Claude's honest answer that for one small set of photos, a chat assistant is already good. This told me value must come from scale, memory, camera data measured by code, and reference comparison.

**Did not work (dead ends and failures)**

* Claude first could not find the Drive folder because it was in "Shared with me", not My Drive. The folder also belonged to another account, so I should not describe those photos as my own.
* Reading an image through the connector returned empty content. The only workaround was to download each file and decode it separately. Because of file sizes, only 8 of about 135 photos were analyzed, and nothing carried over to a later conversation.
* Google Photos: since 2025, third-party apps can no longer read a whole library, only photos the user picks.
* Automatic Google Drive access for the public: needs a restricted permission with verification and a security assessment, which cannot finish in one semester.
* A desktop program watching a local folder: possible, but too much friction for users.
* My v1 proposal said nobody tracks how a photographer's habits change. That was wrong, since some competitors track rating trends and camera statistics. Claude helped me notice this.

**Decisions**

* I decided to switch my final project from StartLine to photography analysis and coaching, because the exercise showed two gaps: scale and memory.
* I defined the inputs: users upload their own photos and photos they want to imitate (or point to a folder that updates automatically), with periodic reports, and advice that includes how to shoot to match a style they like.
* After the feasibility research, I chose a web app with uploads, no accounts, and data stored in the user's browser. Accounts are a mid-term goal. The target user is any photography hobbyist.
* After the competitor research (Claude's research, I accepted the conclusion), I decided to make reference-based coaching the main feature and to demote the change report to a lower priority.

**Next:** Rewrite the proposal and specification around the new main feature, then have Claude Code build a demo.

**Evidence:** proposal v1, developer specification v1, competitor notes, the Drive exercise conversation.


## Week 4 (Oct 19 to 25): Revised documents and the first build

**Done**

* **Between Oct 18 and 22 (exact date not recorded).** Wrote proposal v2 and developer specification v2: moved reference coaching to the top priority, reordered the milestones, added a recipe data model, and added a recipe validator that rejects advice with no evidence.
* **About Oct 22.** Gave the v2 specification to Claude Code. It reported building a demo: a server that holds the API key and forwards requests, a browser front end, local storage, camera data reading, duplicate detection, image shrinking, a recipe generator, a validator, a downloadable recipe card, rate limits, and export and delete of data.

**Worked**

* The specification gave Claude Code enough structure to produce a working layout in one pass.

**Did not work / concerns**

* The computer had no Node installed, so Claude Code replaced the planned React and TypeScript stack with plain JavaScript and a Python server. My specification said to ask before changing the stack, and it did not ask.
* The validator checks focal length, aperture, and reference settings by keyword matching, which is weaker than a real meaning check. Since my main promise is that the app never invents settings, this is a risk to test.
* Only the server startup was confirmed. Image analysis and recipe generation have not been run with a real API key.

**Not built yet:** change report, thumbnails, a written profile summary, automated tests.

**Next:** Run the app with a real key and test it.



## Week 5 (Oct 26 to Nov 1)

Spent pretty much the entire week studying like crazy for midterms... No project progress to report.

The mid-quarter update instructions came out toward the end of the week, but I was too swamped with exams to work on them right away, so I pushed that to Week 6.


## Week 6 (Nov 2 to 8, in progress; last updated Wednesday Nov 4)

**Done**
- Read the mid-quarter update rubric, listed my weakest areas, and set up this repository, the journal and the README.
- **Nov 4, first real runs of the app** with a live API key. Three recipes were generated within about 40 minutes (run 1 at 17:14, run 2 at 17:37, run 3 at 17:51 local time).
- Ran a comparison against a general chat assistant using the same photos.
- Designed, but did not build, a new feature: a comparison of my own photos over time using their timestamps.

**Bugs found and what I learned**
1. **"No EXIF" on every photo.** I noticed before generating any recipe that the page said none of my photos had camera data, although I knew they should. Claude Code first suspected the library had not loaded, then that my photos had been compressed. Both were ruled out (the library loaded, and it read a 7.3 MB original in the browser console). It then scanned 151 photos in my folder: 150 had full camera data. It reproduced the failure in a real browser and found the cause: passing a `pick` option to the library's read function throws an error in this library version, and an empty `catch {}` hid the error, so the page just showed "no EXIF". The fix was to read everything and choose the fields in our own code. After re-uploading, the camera data appeared. Lesson: a silent failure looked like a normal result, so I had no way to tell "no data" from "could not read".
2. **JSON error, then truncated output.** The first recipe attempt failed with a JSON parse error. Claude Code added a check for why the model stopped and printed the raw text. The real cause was that the output was cut off at the length limit. The limits were raised (photo analysis 700 to 1500, recipe 2500 to 6000). Lesson: ask the model for long structured output and the length budget matters; diagnose before changing parameters.

**What the three recipes showed**
- **Run 1** (13 photos, 9 references): no gear advice, because the camera data was empty.
- **Run 2** (15 photos, 10 references): gear advice appeared after the fix. Problems found: two validator warnings that look like false alarms (keyword matching), specific exposure numbers such as "-0.7 EV" labeled as measured although the model had guessed them, confidence ratings that looked too high for such small samples, and photo IDs that changed between uploads.
- **Run 3** (after Claude Code's changes in response to these problems): photo IDs are now stable and files are shown by name, specific numbers go in a separate "starting point" field, confidence is set by code from sample size, and the wording is plain English. New issues: fewer gear suggestions than run 2, and the diagnosis of what holds my photos back became more general ("pale, wide frames") and lost the more useful point about tiny subjects.
- The reference photos have consecutive file numbers, so they may come from a single shoot. If so, differences like "darker and more vertical" may reflect that shoot, not a style I can learn from. I have not resolved this.

**Comparison with a general chat assistant (15 photos, 10 references, one run each)**
- Condition A was a plain request. Condition B gave the chat assistant the same rules as FrameCoach.
- A did not use file names and presented guesses about the references as facts. B followed the rules about as well as FrameCoach run 3.
- FrameCoach found two gaps that B missed (vertical frames and colour), both measured by code, and it used my actual lens range. B gave a sharper diagnosis of my main weakness, covered more of my photos, and covered topics FrameCoach did not (depth of field, empty sky).
- Conclusion for now: at this size, FrameCoach clearly beats an unguided request but does not clearly beat a well-prompted chat assistant. This rests on one run per condition, so it is a first result, not a finding.

**New idea: change over time**
- I asked for advice that compares my own photos over time using their timestamps, not only against the references. Claude Code's design: the code splits the photos into periods and measures the trends, the model only explains in plain words, the output describes what changed and whether it is moving toward the references, and it does not say I "improved" or "got worse" because photos cannot measure skill. Photos without a date are counted and reported, since a camera clock can be wrong (one of my files is dated 2019).
- Risks I noted: changes may come from different places, seasons or cameras rather than from my habits; the 100 photos I choose are not a random sample; periods with few photos cannot support a trend; editing in Lightroom can change what the code measures.
- Status: design only. Nothing is built or tested.

**Not yet verified**
- The test page for the validator (I have not recorded its result).
- Whether the recipe's descriptions of my photos are true (I have not checked them against the photos).
- Whether results repeat: each recipe was run once under changing settings, so I cannot yet separate the effect of the changes from randomness.

**Decisions**
- Based on my feedback, Claude Code changed the recipe to plain language, limited advice to things done while shooting, and removed the "share of photos with people" measure.
- I decided to run the scale test in week 7 rather than now, because the update is due Saturday and the checks above come first.

**Next (this week)**
- Hand-check descriptions in the recipe against my photos and record right and wrong.
- Record the validator test result and take screenshots of the fixed EXIF display.
- Write the update, annotate 2 to 4 conversations, and record the video once the Saturday question is released.

**Open question:** the Saturday-section video question is not released yet.


## Week 7 plan: scale test (planned, not yet done)

**Question:** Does FrameCoach handle a large collection of photos better than a chat assistant?

**What I have seen so far:** in my first attempt to upload photos to the chat assistant, I found it accepts at most 20 images in one upload. I do not yet know the total it will hold in one conversation, whether it actually sees every photo, or whether its answers get worse as the number grows. Sources I read disagree: the help page says 20 files per chat, while other sources describe 100 files per conversation with 20 images per message.

**My prediction (to be tested, not a conclusion):** because uploads are limited to 20 at a time, a collection of about 100 photos will need at least five batches in the chat assistant, while FrameCoach can take the whole set at once and also uses camera data and timestamps that the chat assistant cannot read reliably. So I expect FrameCoach to be better for large, accumulated collections.

**How I will test it**
1. Start a fresh chat. Upload the same 100 photos in batches of 20, asking after each batch for a count and the file names. Record the point where uploads fail, the exact error message (with a screenshot), the number of batches, and the time spent.
2. If all photos upload, check whether the assistant truly saw all of them: ask for the full file list and ask about a few randomly chosen photos.
3. Ask the same advice question at about 20, 50 and 100 photos, and compare the specificity and accuracy of the answers.
4. Ask the assistant how my style has changed over time, and see whether it can without camera dates.
5. Run FrameCoach on the same 100 photos and record time, cost (from the API console), whether every photo was analyzed, and any errors.
6. Repeat each condition three times if time allows, and record which model and plan I used.

**What would count as support or not**
- Supported if FrameCoach covers all 100 photos with accurate results and the chat assistant clearly needs much more effort or loses accuracy at that size.
- Not supported if the chat assistant handles all 100 photos about as well. In that case I will say so and report that FrameCoach's advantage lies elsewhere (for example measured camera data, stable file references, or time comparison), or that I did not find one.
- A 20-image upload limit alone does not prove an advantage. It only matters if it makes the task slower or less accurate.


## Week 7 (Nov 9 to 15): Chat assistant limit test (reconstructed on Dec 3)

**Status:** the chat-assistant half of the scale test was done in week 7. The FrameCoach half (100+ photos) was not (see week 8). This entry was reconstructed afterwards.

**Done**
- Tested how many files the Claude chat assistant accepts. Result: **at most 20 files**. This confirms the limit I saw in my first attempt, and it settles the disagreement between the sources I read in week 6 for the setup I used.
- Tested whether the chat assistant remembers anything between conversations. Result: **it has no long-term memory.**

**What this shows**
- A collection of about 100 photos cannot go into the chat assistant in one upload. It needs at least five uploads of 20 (100 / 20 = 5).
- Because it keeps nothing between conversations, every new conversation starts from zero, so it cannot build a history of my photos over time. This is the gap FrameCoach's history comparison is meant to fill.

**What this does not show**
- It does not show that the limit makes the answers slower to get or less accurate. As I wrote in the plan, a 20-file limit alone does not prove FrameCoach is more useful.

**Not done from the week 7 plan**
- I have no record of steps 3 to 6 (the same question at 20, 50 and 100 photos, the question about change over time, FrameCoach on 100 photos, and three repeats), so I treat them as not done.



## Week 8 (Nov 16 to 22): FrameCoach on 100+ photos and history comparison (not done in week 8)

**Status: not done this week.** I did not run FrameCoach on 100 or more photos, and I did not test the history comparison, which was built in week 6 and never tested. **Reason:** I was travelling for part of weeks 7 and 8 (the capture dates of my new test photos run from Nov 12 to Nov 23), so I did not get to it. The test is moved to week 9. Its results and real dates will be written in the week 9 entry, not here.

**Test protocol (written now, to be followed in week 9)**

*Prediction, written before the test:* FrameCoach analyzes every photo of a 100+ photo collection without losing any, and its history comparison gives trends that match what I see in my own photos. The chat assistant cannot do the same in one session.

*Steps*
1. Choose 100 or more of my own photos that span at least three years, and include at least one photo with no date and one with a wrong date (the 2019 file).
2. Upload them all to FrameCoach. Record the time, the API cost from the console, and the number of photos done, failed and skipped. Compare the count on screen with the real number of files.
3. Upload the same files again and check that duplicate detection skips all of them.
4. Upload 3 to 10 reference photos, ideally not from one shoot, and generate a recipe. Save the recipe file and a screenshot.
5. Run steps 2 and 4 three times in total, and save the raw output of each run.
6. Open the history comparison and check:
   - undated photos are counted and reported;
   - a period with too few photos gets no trend;
   - the output never uses the words improve, improvement, better, worse or skill (search the text);
   - each trend matches what I see when I look through the photos myself;
   - the 2019-dated file is handled in a way I can explain.
7. Ask the chat assistant the same question ("how has my style changed over time") and record what it can and cannot use, in particular dates.

*Decided in advance: what counts as support*
- Supported: every photo is analyzed, and at least most of the trends match my own check, while the chat assistant cannot take the whole set or cannot use the dates.
- Not supported: photos are lost, trends are mostly wrong, or the chat assistant answers the time question about as well. In that case I will say so.
- Whatever the result, I will name the confounds that apply: different places, seasons or cameras, my own selection of photos, and Lightroom edits.

**Evidence:** none for this week.


## Week 9 (Nov 30 to Dec 6, in progress; last updated Thursday Dec 3): The 100+ photo test and the history comparison

This is the test I planned for week 8 and did not run then. It was run on **Dec 3, 2026**, in week 9. The week 8 entry above stays as written.

**Done**
- Uploaded 100 of my own photos to FrameCoach in one go and added 10 reference photos (IMG_5070, IMG_5071 and IMG_5281 to IMG_5288).
- Result of the upload: **all 100 photos were analyzed, 0 failed.** The page first showed "100 photos, 98 done, 2 analyzing, 0 failed" and then "100 photos, 100 done, 0 analyzing, 0 failed". The whole analysis took less than a minute.
- Uploaded the same 100 photos a second time. The page showed "100 photos · 100 done · 0 analyzing · 0 failed · 100 already seen (last upload)", so duplicate detection recognized all 100 and nothing was analyzed twice.
- Generated a recipe from the 100 photos and 10 references (recipe-v4, Sonnet 5.5). Its output includes the history comparison I built in week 6 and had not tested until now.

**What the recipe's history section said**
- It split my photos into two periods, "Earlier (2026-06 to 2026-07)" and "Recent (2026-10 to 2026-10)", and wrote five notes:
  1. More tall (vertical) frames now, which is closer to the references.
  2. Recent photos are lighter and airier, which is further from the darker references.
  3. Richness of colour has not changed, and the references are still richer.
  4. Shooting moved from mostly morning to mostly night, which is a different direction from the references.
  5. Subjects that are too small in the frame still appear about as often as before.
- The recipe also gave seven things to try on the next shoot, each tied to named photos of mine. One of them (the dusk idea) is labelled "A guess" with low confidence because it rests only on how the references look.

**What I checked in the output**
- The words improve, better and worse do not appear anywhere. The word "skill" appears once, in the fixed footnote at the end of the history section ("Photos alone cannot measure skill"). That sentence is written by the code, not by the model, so the model's own wording follows the rule.
- Each note says whether it moves toward, away from, or neither relative to the references, as designed.
- I went through my own photos by hand and compared them with the five notes. At first I judged all five correct. Later the same day, the chat assistant comparison made me look again at the time stamps, and I found that the "morning to night" note was wrong: my camera clock keeps another time zone, so photos I took in the daytime in the US are stored with night hours. The other four notes held up. See "Change made after the comparison" below.
- The numbers I was worried about (for example "-0.7 EV") appear only in the separate "starting point" lines, which are labelled "a rule of thumb, not measured". This is the fix from week 6 and it held.

**What the result shows and what it does not show**
- It shows FrameCoach can take a collection of 100 photos in a single upload and analyze every one in under a minute. The chat assistant takes at most 20 files at a time and keeps nothing between conversations (week 7), so it cannot do this in one session and cannot build a history across sessions.
- It shows the history comparison runs end to end, produces notes in the form I specified, and that in this run four of the five notes matched my own photos (the fifth, time of day, was an artifact of my camera clock).
- It shows duplicate detection works at this size: a second upload of the same 100 photos was skipped completely.
- The two periods cover only about five months of 2026, and the recent period is a single month (October). The trends therefore compare two short windows, so they say little about how my photography changed over a longer time.
- The first recipe was a single run. I repeated it once the same day (see "Second run" below).

**Evidence**
- `result/framecoach-recipe_20261203v1.md` and `evidence/framecoach-recipe_20261203v1.md`: the full recipe from the first run.
- `evidence/week9_scale_test_20261203/`: four screenshots (analysis in progress with 98 of 100 done, analysis finished with 100 of 100 done, the 10 reference photos, and the second upload with 100 already seen).


**Second run of the recipe (same 100 photos, same 10 references), Dec 3**

I generated the recipe a second time from the same photos and references. The first is `framecoach-recipe_20261203v1.md`, the second `framecoach-recipe_20261203v2.md` (the v1/v2 in the file names are runs on this date, not prompt versions; both used recipe-v4 with Sonnet 5.5).
- **History section:** the five notes in v1 reappear in v2 with the same direction and the same confidence (more tall frames, lighter recent photos, colour richness unchanged, morning to night, small subjects unchanged). v2 added a sixth note: empty or dull skies still show up about as often as before.
- **Advice items:** both runs gave seven. Six of the seven ideas repeat: shoot upright frames; expose a little darker (both at about -0.7 EV); wait for low warm side light for richer colour; use warm lights against the blue sky at dusk; step closer to small subjects; keep the sky to a narrow band. One item is only in v1 (a puddle reflection on a rainy street) and one only in v2 (use leaves or an arch to frame the edge of the scene).
- **One inconsistency:** the dusk item was labelled "A guess, low" in v1 and "From your photo data, high" in v2, for essentially the same advice and the same measured gap (dominant colours). So the confidence of an item can change between runs.
- Two runs is still a small number, so this shows the recipe is fairly stable here, not that it always is.

**Comparison with the chat assistant, same day (Dec 3)**

I uploaded 20 of my photos to the chat assistant (model shown in the app: Sonnet 5.5) and asked how my style changed over time. Prompt A was a plain question. Prompt B gave it the same rules as FrameCoach (describe changes only, cite file names, separate what it reads from what it guesses, say so if it cannot answer). I did not tell it FrameCoach's findings. The full answers are in `evidence/week9_chat_comparison_20261203/`. Both saw only 20 of my 100 photos, because of the 20-file limit.

I compared each answer with the five notes from FrameCoach's history section, which I had checked by hand against my photos. Four were correct; the time-of-day note turned out to be wrong because of my camera clock (see below).

| Note | FrameCoach | Chat A (plain) | Chat B (rules) |
|---|---|---|---|
| More tall frames recently | Yes | Not mentioned | Not mentioned |
| Recent photos are lighter | Yes | Not mentioned | Said the later group looks darker (a guess), the opposite |
| Colour richness unchanged | Yes | Implied a change (heavy grading early, natural later) | Implied a change (stronger grading later) |
| Morning to night | Said yes, but wrong: a time zone artifact | Could not read dates, not addressed | Could not establish; correctly warned the Sony clock looked unreliable |
| Small subjects persist | Yes | Yes ("small figures in big space") | Not mentioned |

- **Chat A** could not see dates and said so. It guessed the order from file-name prefixes (RXM first, then DSC, then IMG). That conflicts with the dates B read from the files (IMG_1062 is from June 12, IMG_0397 from October 8) and with FrameCoach, which lists RXM files as examples of the recent period. A did warn that its order might be wrong. Its writing was fluent and confident, and it gave seven general-sounding suggestions, several of which did not rest on any measured data.
- **Chat B** followed the rules well: it separated what it read from what it guessed, cited file names, listed what it could not answer, and gave advice tied to real exposure values. It also noticed something FrameCoach does not: two Sony timestamps look wrong (one image of a train interior in daylight is stamped 02:04, and a Lightroom time is earlier than the capture time).
- **B could read camera data from only 4 of the 20 files.** It said the other 16 had no EXIF. But FrameCoach shows camera data for at least one of those files (DSC00682.jpg: 79 mm, f/5.6, ISO 100). So the metadata was lost in the chat upload, not in my file. FrameCoach reads it in the browser from the original file before resizing. This is a structural difference, not a difference in how well the prompt was written.
- **A real problem for FrameCoach:** B's warning that the Sony clock looked wrong was right. I travel between time zones and my camera clock keeps the other zone, so FrameCoach's "morning to night" note was an artifact. It trusted the hour in the time stamp and gave it a high confidence. B, which could not rely on the stamps, said so, and FrameCoach did not.

**What this comparison shows and does not show**
- With 20 photos and the same detailed rules, the chat assistant produced an honest, well-structured answer, as I found in week 6. Its answer was much weaker on the actual trends: by my count it matched 1 of the 4 reliable notes (A) or none (B), and it contradicted two of them.
- The advantage here comes from things the chat assistant cannot do: analyze all 100 photos, read the camera data and dates from the original files with code, and compute the trends. It is not a better-written answer.
- This is one run per prompt with one set of 20 photos that I chose. The 20-photo sample is itself part of the reason the chat assistant did worse, so this is a comparison at the size the chat assistant allows, not a test of its best case.

**Evidence**
- `result/` and `evidence/`: `framecoach-recipe_20261203v2.md` (second run).
- `evidence/week9_chat_comparison_20261203/`: the full text of answers A and B and a screenshot of each conversation.
- `result/` and `evidence/`: `framecoach-recipe_20261203v3.md` (third run, after the time-of-day fix).
- `evidence/week9_browser_tests_20261203/`: the test page output and a screenshot (70 passed, 0 failed, run after the time-of-day change). This also records the result of the validator test page that I had left unrecorded since week 6: the validator rules (reference-settings claims, numbers outside the starting-point field, gear range, unknown photo ids, more than 7 items, and the progress notes) all behave as designed on these cases.


**Change made after the comparison (Dec 3)**

The comparison exposed two things.
1. **A strength of FrameCoach.** The chat assistant loses the camera data when photos are uploaded (it read it from only 4 of 20 files), while FrameCoach reads it in the browser from the original file before anything is resized. Having the real camera data is what makes the gear advice and the lens range possible.
2. **A weakness of FrameCoach.** It relied too much on the time stamp. The hour of day in a photo comes from the camera clock, which has no time zone, and mine is set to another one. So the "time of day" trend was wrong, and the recipe stated it with high confidence.

What I changed in the code (`web/lib.js`, `web/app.js`, `web/index.html`):
- Time of day is now **off by default.** It is analyzed only if I tick a box saying my camera clocks show the local time where I shot.
- When it is off, the history section and the downloaded recipe card say so in a sentence written by the code: "Time of day was not analyzed: a camera clock often keeps the home time zone...". The profile table shows "not analyzed".
- Dates are still used to put photos in order and to split them into periods. A time zone offset moves a date by at most one day, which does not matter for periods of months. A badly wrong date (for example a clock reset to a default year) would still distort the periods, and I have not handled that.
- I added five tests (time of day off by default; dates still split the periods when it is off; morning to night is reported when it is on; the recipe card carries the note only when it is off). All 70 tests pass, both when run in Node and in the browser test page (`localhost:8000/tests.html`: "70 passed, 0 failed").

The two recipes saved above (v1 and v2) were made with the old code, so their "morning to night" note should be disregarded.

**Check of the fix: third recipe (v3)**

After the change I generated the recipe a third time from the same 100 photos and 10 references, with the time-of-day box left unticked (`framecoach-recipe_20261203v3.md`).
- The "morning to night" note is gone. The history section now has five notes: more tall frames (closer to the references), lighter recent photos (further from them), colour richness unchanged, small subjects unchanged, and empty or dull skies unchanged.
- The sentence written by the code appears under the history section: "Time of day was not analyzed: a camera clock often keeps the home time zone, so the hour stored in a photo can be wrong. Dates are still used to put your photos in order."
- The other notes keep the same direction and confidence as in v1 and v2, so removing the time-of-day analysis did not disturb the rest of the history comparison.
- The word "skill" appears once, in the fixed footnote written by the code, as before. "Improve", "better" and "worse" do not appear.
- This confirms the fix for this set of photos only. I have not tested the case where the box is ticked on real photos, only on the test data.

**Why this bug matters (written Dec 3, after fixing it).** FrameCoach produced a confident, wrong finding because it trusted a time stamp that has no time zone. I only found it because I compared against another tool, and the chat assistant's cautious answer pointed at the clock. The fix does not make the analysis smarter; it stops the app from claiming something it cannot know, which is the same principle as the week 6 fix where the model had presented guessed exposure numbers as measured.


**Recipe test: plan and success criteria (written on Dec 3, before running the comparison and before my friend sees any photos)**

The question the midterm feedback asked me to answer: does following FrameCoach's shooting advice actually help someone take photos that look more like the references? I followed the shooting recipe myself on a shoot during the Thanksgiving break (the Dec 3 recipes above did not exist yet, so I used the recipe I had then, one of the Nov 4 recipes in `result/`). I have not yet compared the new photos with my old ones, and no one else has seen them. The results entry will name which recipe version I followed and which recipe items I did and did not manage to do.

*Prediction:* my new photos look more like the reference photos than my older photos of similar scenes.

*Part 1: my own comparison*
- Item by item: for each recipe item, did I do it, which new photos came from it, and did the change the item predicted show up (yes, no, cannot tell). Items I could not do are recorded with the reason.
- With code: upload the new photos on their own and compare their brightness, colour richness and share of tall frames with the same numbers for my earlier 100 photos and for the references. This measures "closer to the references by the numbers". It does not measure whether the photos are better.

*Part 2: blind choice by a friend*
- I choose 5 scene types, and from each one old photo and one new photo of a similar scene. The two photos are picked by a random draw within each scene type, not by me looking for the best-looking ones. The selection is made once and not repeated.
- File names and camera data are removed, the photos get random codes, and the left and right positions are randomised, so nothing shows which photo is new. I keep the answer key.
- My friend is shown the reference photos and does not know which photos are new, what the recipe said, or what I expect. For each pair, my friend picks the photo that looks more like the references. Then, as a separate question, my friend says which photo they like better.

*What I decide in advance counts as support:* my friend picks the new photo as closer to the references in at least 4 of the 5 pairs, and at least 2 of the 3 measured numbers (brightness, colour richness, tall-frame share) moved closer to the references. Anything less is reported as not supported. I report the result in either case.

*What I know already about the limits of this test:*
- One friend and five pairs is too small for a statistical claim. Four out of five can happen by chance with a fair coin, so a good result would be a first observation, not proof.
- I designed the recipe, took the new photos on purpose to follow it, and chose the scene types, so there is room for bias. The blind choice and the random draw reduce it but do not remove it.
- The old and new photos were taken on different days and in different light.
- "Looks more like the references" is what the recipe aims at. Which photo my friend likes better is reported separately and is not part of the success criterion.


**Amendment to the recipe test plan (Dec 3, still before my friend has seen any photos or I have run the comparison)**

The plan above said 5 pairs, drawn at random within 5 scene types. What I actually have is **10 pairs**, with an old photo and a new photo that share the same number (TestOld/1 and TestNew/1, and so on). I assembled these pairs myself; they were not drawn at random. I also noticed, when I checked the pack, that in at least one pair the old and new photos show different places, so the pairs are matched by number and not always by scene. The question therefore changes slightly: it is no longer "did I improve the same kind of scene", but "which photo looks more like the references". The pairs are what I will use; I will not swap pairs after seeing results.

I am keeping all ten pairs and scaling the success criterion in advance, instead of dropping five:
- **Support:** my friend picks the new photo as closer to the references in at least **8 of the 10** pairs (the same 80% as 4 of 5), and at least 2 of the 3 measured numbers move closer to the references.
- For context, with a fair coin 8 or more out of 10 happens about 5.5% of the time (56 in 1024), so a result at the threshold would be unlikely by chance for one rater, but it is still one friend and my own choice of pairs.
- Everything else in the plan stays as written. The photos given to my friend are re-saved at the same size with no file names or camera data, in random order and random left and right positions. I keep the answer key.
- Added limit: some new photos are tall frames and some old ones are wide, and the references are mostly tall. A friend may pick tall photos partly because of that. Tall frames are part of what the recipe recommends, so this is not a flaw in the test, but it means a "closer to the references" result is partly a result about orientation.


**Correction to the recipe test plan (Dec 3): when the new photos were taken**

The plan above says I followed the recipe "on a shoot during the Thanksgiving break". That was wrong. I took the new photos **while travelling**, and the capture dates in the files of my 10 new test photos run from **Nov 12 to Nov 23, 2026** (week 7 to the start of Thanksgiving week), not only the break. The 10 old test photos were taken between Jun 12 and Oct 8, 2026 (one has no date). These dates come from the camera clock, which I now know is on another time zone, so a date can be off by a day. The recipe I followed was therefore one of the Nov 4 recipes, and I travelled for part of weeks 7 and 8. The original text above is left unchanged.


**Result of part 2 of the recipe test: blind choice by two friends (Dec 3)**

Two friends, both Booth MBA 2027 students, each looked at the 10 reference photos and then at the 10 anonymous pairs and answered the two questions in the plan. I did not see their answers before I had set the criteria, and I kept the answer key. Their replies are in `evidence/week9_blind_choice_20261203/friends_replies.md` and the scored table is in `results_table.csv` in the same folder.

| | Friend 1 | Friend 2 | Both |
|---|---|---|---|
| Q1: new photo picked as looking more like the references | 8 of 10 | 9 of 10 | 17 of 20 |
| Q2: new photo picked as liked better | 6 of 10 | 6 of 10 | 12 of 20 |

- The criterion I set in advance for this part was at least 8 of 10. Friend 1 met it exactly and friend 2 exceeded it.
- Both friends picked the new photo in 8 of the 10 pairs. Pair 02 was the only pair where neither did: one friend wrote that the new photo in that pair was "basically just black".
- The two friends gave the same answer to Q1 in 9 of the 10 pairs, but only 6 of the 10 for Q2. They agreed more on what looks like the references than on what they like.
- On what they liked better, the new photos were chosen only 12 times out of 20, about even. So the recipe moved my photos toward the look of the references, but this test does not show that people like the new photos more.
- Their reasons for Q1 mostly name features of the references: framing by branches, arches or trees, warm backlight, warm colour against a cool sky, deep shadows, and small figures that give scale.

**What this result does not show**
- It is two raters, who are my friends, and ten pairs that I put together myself. Several pairs show different places, so it does not show that the same scene came out better.
- 8 or more out of 10 by chance has a probability of about 5.5% for one rater, and 17 or more out of 20 about 0.13%. That makes luck an unlikely explanation for the picks, but it does not rule out the effect of my choice of pairs, or of tall frames: many new photos are tall and so are the references.
- The overall success criterion also needs part 1: at least 2 of 3 measured numbers (brightness, colour richness, share of tall frames) closer to the references. I have not run that yet, so the overall result is not "supported" yet. Part 2 alone is met.
- I published the answer key together with the results, so these pairs can no longer be used for another blind test.


**Result of part 1 of the recipe test: the numbers (Dec 3)**

I ran the 10 old test photos (`TestOld`) and the 10 new test photos (`TestNew`) through FrameCoach separately, each time on its own and with the same 10 references and the time-of-day box unticked. The two recipes are in `result/` and `evidence/` as `framecoach-recipe_20261203old.md` and `framecoach-recipe_20261203new.md`, with the Profile and recipe screenshots in `evidence/week9_recipe_test_20261203/`.

| Measured by the code | Old 10 | New 10 | The references |
|---|---|---|---|
| Brightness (0 to 1) | 0.417 | 0.347 | darker than the old set (flagged as a gap for the old set; not flagged for the new set) |
| Colour richness (0 to 1) | 0.342 | 0.384 | richer than both (flagged as a gap for both) |
| Tall (vertical) frames | 6 of 10 | 8 of 10 | mostly tall (flagged as a gap for the old set; not flagged for the new set) |
| Gaps FrameCoach reports against the references | 5 | 3 | |

- **All three numbers moved toward the references**: the new photos are darker, richer in colour and more often tall than the old ones. The criterion I set in advance was at least 2 of 3, so this part is met with 3 of 3.
- The two gaps that disappeared for the new set, brightness and tall frames, are the two things the recipe asked for most clearly: turn the camera upright and expose a little darker. The colour gap shrank but is still there (the new set is still paler than the references), which matches the "pale or flat colours" weakness in the new recipe.
- A new gap appeared for the new set: it shows more "landscape" than the references. The new recipe turns that into advice to put a clear subject closer in the frame.
- The app does not display the reference values. I recomputed them myself with the same method: roughly 0.30 for brightness, 0.42 for colour richness and 9 of 10 tall. My recomputation matched the app for brightness and for the share of tall frames and was about 0.02 lower for colour richness, so I use these reference figures only as a rough guide and rely on the app's own gap messages.
- Change over time could not be shown for either set: the old set has 8 dated photos and the new set 10, and the app needs 12.

**Overall result of the recipe test**

Both parts of the criterion I wrote before running anything are met:
1. Blind choice: both friends picked the new photo as looking more like the references in at least 8 of 10 pairs (8 and 9).
2. Measured numbers: 3 of 3 moved toward the references (needed: 2 of 3).

So the prediction, that my new photos look more like the reference photos than my older photos, is supported under the criteria I set in advance. I am treating it as a first, small observation and not as proof that the recipe works:
- Two friends and ten pairs I assembled myself; ten photos in each set, compared by their averages.
- The new photos were taken on purpose to follow the recipe by the person who built it, and the old and new photos were taken on different days, places and light. Many new photos are tall, as are the references.
- "More like the references" is not "better". The friends liked the new photos better in only 12 of 20 choices, about even.
- The recipe I followed was one of the Nov 4 recipes, not the later ones in `result/`.


## Week 10 (Dec 7 to 13, in progress; started Friday Dec 11): Making the project a working public link

**Why this week's work exists.** The professor's feedback on submissions: a link must open a *working* project. An HTML file or a source repository is not one, and graders will not compile or install anything. The workflow itself (not just the screens) must run for them, and any special inputs or API keys the project needs must be provided. FrameCoach so far ran only with `python server.py` on my own computer with my own API key, so as submitted it would have failed that test. I decided to host it publicly.

**Done (Dec 11)**

* Read the final-project rubric and compared it with the repository. Gaps found: no 3 to 5 page summary, no walkthrough video, no single-folder Drive submission, no hosted link, and the rubric's evaluation, approach and real-world-readiness criteria need to be written up in the summary.
* **Decision (mine): host on Render, deploying automatically from GitHub.** Reasons: the app needs a server that holds the API key, so GitHub Pages (static files only) cannot run it; the API key must not be in the browser or the repository. I wanted "what I change on GitHub is what is live" with no manual upload step. Claude suggested Render and explained the free-tier sleep behaviour (the first visit after about 15 idle minutes takes roughly 30 to 60 seconds); I accepted it.
* Cloned the latest repository (the older local `framecoach` folder was out of date and not a git repository) and changed it locally:
  * `server.py`: listens on all addresses when the host provides a `PORT` (still 127.0.0.1 locally); reads the visitor's real address from `X-Forwarded-For` behind the host's proxy, so the per-IP rate limit counts visitors separately instead of treating everyone as one.
  * `render.yaml`: Render blueprint with auto-deploy on every push to `main`, and a daily call cap as a spending limit. The API key is set in Render's dashboard and is never stored in GitHub.
  * `.gitignore` (keeps `.env` out of the repository) and `.env.example`.
  * "Load sample photos and references" button, so a grader with no photos can run the whole workflow through the real pipeline (real model calls). Reads `web/sample/manifest.json`.
* **Not published, on purpose:** my ten reference images are screenshots from another platform, with watermarks and other people's account names. I will not put them in a public repository.\n* **Decision (mine): the public sample set is only my own photos.** I made a TestPublic folder with 15 example photos and 5 reference photos (my own November travel photos standing in as references). Claude checked the contact sheets for clear faces and found none. Copies in the repository were resized to 1600 px, GPS removed, other camera data kept so the pipeline still has real EXIF. Two example photos have no capture date (a camera file and a WeChat export), which also exercises the undated-photo case.\n* Checked locally that the server serves the page, the sample manifest and the sample images, and answers the model route with an error when no key is set. Not yet run end to end with a key.

**Not done yet (as of this entry)**

* The Render service is not created and nothing is deployed, so there is no public link yet. Changes are local and not pushed.
* Not yet tested: the hosted version, the sample button, behaviour after the server sleeps.
* Still to do for the final: 3 to 5 page summary, decision log for weeks 7 to 10, video, Drive folder.

**Lesson so far:** I had tested the product's quality carefully but not whether a stranger could open it. "Works on my computer" was never defined as a success criterion; it is now.

**Update, Dec 11 (later the same day): deployed.** Created the Render service from the blueprint and set the API key in Render's dashboard. Live at https://framecoach.onrender.com. Checked from outside: the page, sample files and test page load (under 2 seconds while awake), and a real photo sent to the live model route came back with a valid description, so the hosted key works. Not yet checked: the full sample run in a browser, and a first visit after the server has slept.

**Browser check, Dec 11:** I ran the sample set on the live site myself: no errors. It was slower than I expected. Loading and analyzing the sample takes about 10 to 20 seconds and generating the recipe about 30 seconds, so a full walk-through is about a minute. I added these times to the README and to the sample box in the app so a grader does not think it has hung.
**Update, Dec 11 (evening):**

* **Keep-awake monitor.** The free Render server sleeps after about 15 idle minutes, so I set up an UptimeRobot monitor (HTTP check of https://framecoach.onrender.com every 5 minutes). It showed the site up, 100% at the first check. I will pause it after grading. I did this myself in UptimeRobot's dashboard; it runs outside my computer.
* **Wait times stated.** README and the in-app sample box now say loading and analysis take 10 to 20 seconds and Generate recipe about 30 seconds, about a minute in all (commit a1d6a70).
* **Journal repair.** In the Week 4 entry one sentence had been cut off and the next heading pasted into it (...have no# Project Journal), since the Nov 4 edit. I restored the original sentence and the two lines after it from the first version of the file (commit 75aef1a). No other text was changed.
* **Mid-quarter feedback, reread.** The grader's comments (91/100) asked for: (1) testing whether the recommendations help someone, with new photos compared to the references; (2) showing what makes FrameCoach more useful than asking Claude directly, since detailed instructions gave similar results; (3) feedback from a few other photographers on whether they would use the advice; (4) a larger sample and consistency checks; (5) validating the history comparison before adding features; (6) including the weekly journal. Weeks 9 and 10 addressed 1, 2, 4, 5 and 6. Number 3 (other photographers) is not done and is listed as a limit.
* Started the 3 to 5 page project summary.

**Feedback from three other photographers (Dec 11).** The mid-quarter comment I had not yet acted on was to get a few other photographers' reaction. I sent three people the recipe card from the 100-photo run (`framecoach-recipe_20261203v3.md`): a hobby photographer who shoots a Sony and a Hasselblad, a college friend from a photo club who shoots landscapes, and a former colleague who shoots on a phone. Their replies, pasted exactly, and my check of each comment against the card are in `evidence/week10_photographer_feedback_20261211/replies_and_reading.md`.

* **What the first round is not.** They read my recipe, made from my photos. They had not run the app on their own photos or shot with the advice (see the follow-up below: two of them then did). So this says what readers found clear or unclear, not whether the advice improves anyone's photos. Three friends, informal replies.
* **What they said that was positive.** All three found parts useful: "most of these make sense", the framing tips ("especially the one with leaves"), "mostly clear to me", and one preferred the change-over-time section ("quite interesting to see how my photos changed"). None said in these replies whether they would use it regularly.
* **Defects they found (I checked each against the card; all are real).**
  1. Internal field names (meanLuminance, meanSaturation, verticalShare, dominantColors) appear in the "evidence" line of four items. The plain-English rule applies to the model's writing; these lines come from code and were never translated.
  2. Items 1 and 2 contradict each other (item 1 says shoot on a hazy day, item 2 says skip hazy days). My validator checks that each item has evidence but never compares items with each other.
  3. "Moving neither toward nor away from the references" is unclear.
  4. Item 5 (a puddle with lamps at dusk) is labeled "A guess", confidence low, yet is still too specific to act on. An honest label does not make a tip useful.
  5. The -0.7 and -0.3 EV starting points are not explained (which applies when).
  6. Seven tips are too many to remember; one reader asked for two or three.
  7. One reader shoots RAW and edits exposure afterwards. The app cannot tell, and edits change the brightness it measures. This was already on my limits list (JPEG only).
* **Not changed yet.** The app is live and tested as it stands, and any change to the prompt would need the checks re-run. Whether to fix any of these before submission is not decided. Items 1 and 3 (wording) look cheap and safe to fix; 2 and 6 need a prompt change and a re-test. They are listed as known problems in the summary.
* **What I take from it.** Of the problems my own testing found, none were these. Three outside readers found defects (field names in the card, contradictory tips) that my own testing had not recorded in the weeks I spent looking at my own output. That is the argument for asking other people.

**Follow-up from the same photographers: two of them tried the app (Dec 11).** The hobbyist with the Sony and Hasselblad and the landscape shooter from the photo club then used FrameCoach on their own photos. Their replies, pasted exactly, with my check of each comment, are added to `evidence/week10_photographer_feedback_20261211/replies_and_reading.md`. Both ran an earlier local version of the app (not the hosted one) on their own computers; nothing was sent to me. The first uploaded 25 of their own photos and 5 references, the second 30 of their own photos and 9 references. How long they used it was not recorded.

* **Positive.** One learned that the photos they like are "much darker" than what they usually take (the gap the app is built to show), tried shooting more vertical frames on a weekend trip, and "can see myself using this after each trip". The other liked comparing old and new photos ("never really compared my own photos in this way") and will try with more photos. For one it was more useful as a beginner tool.
* **What it does not show.** The one who shot more vertical frames said "not sure if my photos are getting better yet, probably need more time". Wanting to use it, and "paying depends on how much", are intentions; no price was tested. This is still two friends.
* **New problems, each checked.**
  1. **Season.** One noted that their two batches were summer and autumn, so the change may be the season. The app has no season check or warning, and nothing in the code mentions it. I had listed seasons as a risk in week 6 and never built anything for it. It applies to my own result: my earlier period was June to July and the recent one October. I should not describe a change over time as a change in my habits without saying that.
  2. **Edited references.** They doubted a reference's look can come from how you shoot, because many references look heavily edited. The app gives shooting advice only and cannot tell what came from editing. With the RAW comment from round one, the app cannot separate capture from editing.
  3. **Gear.** The Hasselblad owner said some tips, like the zoom one, do not work with their camera. I did not see their photos or their recipe, and they used an earlier version, so I cannot check why. Unverified.
* **Effect on the earlier summary.** I had written that none of the readers had used the advice. That was true for the first round only, so the summary now says two of them later tried the app and one shot vertical frames, without measuring any result.

**What I changed because of this feedback (Dec 11; app version recipe-v5).** The mid-quarter comment was to validate before expanding, so I changed only what the feedback showed to be wrong and that I could check with a test. The version of the code before these changes is saved in `snapshots/` as `*_recipe-v4`.

* **Plain names on the card.** The downloaded card no longer shows meanLuminance, meanSaturation, verticalShare or dominantColors; it says "overall brightness", "colour richness", "share of tall frames" and "dominant colours" (and the same for the change-over-time keys). (`plainKey` in `web/lib.js`.)
* **Clearer wording for a note that did not change.** "Moving neither toward nor away from the references" now reads "staying about the same", on the screen and on the card.
* **Time-of-year note.** When the earliest and latest periods share no month of the year, the app now adds a note under the change-over-time section and on the card: part of what changed may be the time of year, not the photographer's habits. It is decided by code from the dates, not by the model. The wording says "different times of year" and avoids season names, because I did not want to assume a hemisphere. This also now applies to my own result (June to July against October).
* **One new prompt rule: tips must not contradict each other** (for example, seek hazy light in one tip and avoid it in another; if conditions are opposite, each tip must say which situation it applies to). Prompt version is now `recipe-v5`.
* **Tests.** 10 new automatic tests (season note shown and not shown, plain names, no internal field names on the card, the new wording). All 80 pass. I ran them in Node with a stub for the page, because the test page itself needs a browser; it is the same test file. I have not yet run `/tests.html` in a browser.
* **Not verified.** The new prompt rule is untested: I have not generated a recipe with it. A rule in a prompt can fail quietly, so the check is to generate recipes on the sample set and read them for contradictions. Until that is done, I am not claiming the contradiction is fixed.
* **Deliberately not changed.** Seven tips at most (one reader wanted two or three); the item that was too specific (it was already labeled a guess); the Hasselblad and zoom comment (cannot reproduce); references that look edited and RAW editing (these are limits of the idea, not bugs; the summary says so). Each of these would need a new test and I would rather keep the tested behavior.

## Week 10, second experiment on the fixed version (Dec 12)

**What I ran.** After the Dec 11 changes I generated two recipes on the hosted app (https://framecoach.onrender.com) with the built-in sample set (15 example photos, 5 reference photos), to see the new version working. Recipe `20261211v1` was deliberate: I pressed **Generate recipe** early, while only 7 of the 15 photos had been analyzed, to see what the app does with half a set. Recipe `20261211v2` was made after all 15 were done. Both are in `result/`. I read both cards with Claude and checked each Dec 11 change against them.

**What worked, checked on the cards**

* No internal field names on either card; the evidence lines say "overall brightness", "colour richness", "share of tall frames", "dominant colours", and `how often "autumn" appears`.
* A note that did not change now reads "Staying about the same".
* The time-of-year note appeared on v2 (earlier period June to August, recent period October) and, correctly, not on v1, which had no timeline.
* Confidence followed the code rule: all "low" for the 7-photo run, some "medium" for the 15-photo run.
* **Contradictory tips:** none in either recipe, and each tip said which situation it applied to (for example "on hazy days, move in on something close; on sunny days, expose for the sky"). Two recipes are a small sample, and I do not know how often a contradiction appeared before the rule, so I am not claiming the rule is what prevented it.

**Two small things the experiment turned up, both fixed on Dec 12**

1. **A wording problem in my own Dec 11 change.** When I replaced "in a different direction" I wrote "changing in a way the references do not show". On v2 it sat under notes such as "hazy light shows up in more of your recent photos", which have nothing to do with the references, so it read oddly. Notes that are about the user's own photos and not compared with the references now say "a change in your own photos, not compared with the references".
2. **Generating too early gave no warning.** v1 was built from 7 of 15 photos, and nothing on the page said so. Now, if photos are still being analyzed when the button is pressed, the app asks whether to generate anyway or wait, and the recipe card records "N more were still being analyzed when this was generated". Generating early is still allowed, since that is how v1 was made.

**Tests.** 5 new automatic tests; 85 pass (70, then 80, now 85). Run in Node with a stub for the page; I then checked the live site in a browser: the early-generation prompt appears when I press Generate recipe while photos are still being analyzed.

**A correction.** The Dec 11 commit message says feedback from "five photographers"; it was three.

