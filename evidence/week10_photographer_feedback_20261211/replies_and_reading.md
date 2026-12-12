# Feedback from three other photographers (Dec 11, 2026)

I sent each person the recipe card `result/framecoach-recipe_20261203v3.md` (built from my 100 photos and 10 references, after the time-of-day fix) and asked for their reaction. In this first round they saw my recipe, not one made from their own photos, and none of them had shot with it. Two of them then tried the app themselves; see the follow-up below. Replies are pasted exactly as sent, in the order received. Names are left out.

## 1. Booth MBA '26, hobby photographer (carries a Sony and a Hasselblad)

> Yeah I think most of these make sense. For the first one do you mean like -0.3 or -1 EV? Also I normally shoot RAW so sometimes I just adjust the exposure afterwards. Not sure if the app can tell the difference.
> The framing suggestions are quite useful though, especially the one with leaves. Btw what is meanLuminance lol

## 2. College friend, former photo club member, shoots landscapes

> Mostly clear to me. But why 1 tells me what to do on hazy days and 2 tells me to avoid hazy days 😂
> No.5 is a bit too specific haha. Where can I find a puddle with lamps around exactly at dusk...

## 3. Former consulting colleague, phone only

> I like the first part more actually, quite interesting to see how my photos changed over time.
> For the tips I think I can try some of them, like putting leaves on the sides. But probably next time when I take photos I already forget most of these 😂 Can you just give me 2-3 things to try?
> Also not really sure what moving neither toward nor away means.

## My reading, checked against the recipe card

| Comment | What the card actually says | Verdict |
|---|---|---|
| "-0.3 or -1 EV?" (1) | Item 1 says about -0.7 EV, item 2 about -0.3 EV. Both are labeled as a rule of thumb to try. | Unclear which applies to which; the range is not explained. |
| Shoots RAW and edits exposure later (1) | The app reads JPEGs only and cannot tell whether exposure was changed afterwards. | Real limit, already listed (JPEG only). Editing also changes the brightness numbers the code measures. |
| "what is meanLuminance" (1) | The "evidence" line under items 1, 2, 3 and 7 shows internal names: meanLuminance, meanSaturation, verticalShare, dominantColors. | Real defect: the writing rule says plain English, but these lines come from code, not the model, and were not translated. |
| Item 1 says go to hazy days, item 2 says skip hazy days (2) | Item 1: "At a lookout on a hazy or overcast day ... make the picture a little darker". Item 2: "Skip the flat, hazy middle of the day." | Real contradiction. The validator checks that each item has evidence; it does not compare items with each other. |
| No. 5 is too specific (2) | Item 5 (puddle with lamps at dusk) is labeled "A guess", confidence low. | The label was honest, but the item is still impractical. Labeling a guess does not make it useful. |
| Prefers the change-over-time section (3) | The card has that section above the tips. | Supports keeping it. One reader, so weak evidence. |
| Would forget most tips, wants 2 to 3 (3) | Seven items. | Real tension: the app allows up to seven. |
| "neither toward nor away" unclear (3) | Wording the code uses for a trend that did not change. | Real wording problem. |

# Follow-up: two of them tried the app themselves (Dec 11, 2026)

The first and second person above then used FrameCoach on their own photos. These replies are pasted exactly. I added the following afterwards, from what I was told: both used an earlier local version of the app (not the hosted one), run on their own computers and not shared with me. Person 1 uploaded 25 of their own photos and 5 reference photos; person 2 uploaded 30 of their own photos and 9 reference photos. How long they used it was not recorded.

## 1. Booth MBA classmate, hobby photographer (Sony and Hasselblad)

> Pretty cool actually! I tried shooting more vertical photos during my weekend trip. Never realized before that the photos I like are actually much darker than what I usually take. This part was quite interesting.
> Not sure if my photos are getting better yet haha, probably need more time. Some tips don't really work with my Hasselblad though, like the zoom one.
> I can see myself using this after each trip when I go through my photos. Paying for it... depends on how much 😂

## 2. College friend, former photo club, shoots landscapes

> I quite like the part comparing my old and new photos! Never really compared my own photos in this way before. Though one batch was taken in summer and the other in autumn, so maybe the difference is just the season lol.
> Some tips are things I already know (yes yes I know my skies are too empty 😂). And I feel some of the reference photos have quite a lot of editing, not sure I can get that look just by changing how I shoot.
> But overall quite interesting, especially for someone just starting photography. I'll try with more photos next time and see what it tells me.

## My reading

| Comment | Check | Verdict |
|---|---|---|
| Learned that the photos they like are much darker than what they usually take (1) | This is the "measured gap" the app is built to show. | Supports the core idea, from a real user, in their own words. One person. |
| Tried more vertical photos on a trip; not sure they are better yet (1) | One tip followed, no measurement. | Not evidence that the advice helps. Honest answer from the user: "probably need more time". |
| Would use it after each trip (1); would pay "depends on how much" (1) | Stated intention, not behavior. | A stated intention, weak evidence of demand. No price was tested. |
| Some tips do not work with a Hasselblad, e.g. the zoom one (1) | The recipe is meant to keep focal lengths within the gear range read from the photos' camera data. They ran an earlier local version on their own computer; I did not see their photos or their recipe, so I cannot check it. | Unverified. Possible cause not checked: the photos' camera data did not describe a fixed-lens body, or the rule did not catch it. |
| Summer batch against autumn batch, so the difference may be the season (2) | The app splits photos into periods by date and says what changed. It has no season check and no warning. I wrote down "seasons" as a risk in week 6, but never built anything for it. | Real, and it applies to my own result too: my earlier period was June to July and the recent one October. |
| Some of the reference photos look heavily edited; not sure the look can come from how they shoot (2) | The app only gives advice on shooting and the prompt forbids suggesting editing. It cannot tell which of a reference's qualities came from editing. | Real limit. Together with "I shoot RAW and edit later" in round one, the app cannot separate capture from editing. |
| Some tips they already know (2) | | Expected for an experienced photographer. They called it more useful to someone starting out. |
| Will try again with more photos (2) | | Positive, but only an intention. |