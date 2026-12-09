Submersion can now find and name the marine life in your photos and videos. It all runs on your own device: your photos and videos are never uploaded. This walkthrough covers everything the feature does, from the download to confirming what it found.

<img width="1600" alt="Labels following a Black margate, two Schoolmaster Snappers and a Spanish Hogfish during playback" src="https://raw.githubusercontent.com/wiki/submersion-app/submersion/images/species-01-live-labels.png" />

### What you need

- **Mac, iPhone, iPad, Android, Windows or Linux.** Linux identifies species in photos only; the others do photos and videos.
- **8 GB of memory** on iPhone, iPad, Android, Windows and Linux. Macs have no minimum. A device below it says "This device does not have enough memory to run the model."
- **About 600 MB of space** for the model, downloaded once. After that everything works offline.
- **The browser version** can't run the model, but it shows the labels and tags your other devices found, because they sync with your logbook.

### 1. Download the model

There are several ways in, and they all lead to the same place:

- **Setup:** a new install offers a **Species identification** step, with **Download** or **Skip**.
- **Home:** once your logbook has photos or videos, a banner says **Identify species in your photos and videos**. The same offer appears on the Species page and on a dive's Species card.
- **Settings:** **Settings > Data > Photos & videos > Species identification**, then **Download**. The app shows the size and asks **Download the model?** before it starts. On Windows it may also download an engine for your graphics card or NPU from Microsoft.

If the download is interrupted, **Continue download** picks up where it stopped. **Remove model** frees the space again; suggestions it already found are kept.

### 2. Choose how it works

The same Settings page holds every option:

<img width="800" alt="The Species identification settings" src="https://raw.githubusercontent.com/wiki/submersion-app/submersion/images/species-03-settings.png" />

- **Identify species when I open a photo or video** (on by default). Each photo or video is analysed the first time you look at it.
- **How readily to suggest a species.** **Surer** gives the fewest names, about 85% right. **Balanced** gives more names, about 80% right. Those accuracy figures were measured on real dive photos, and they're shown for the model you have installed. (An **Eager** level, with the most names, arrives with a later model update.)
- **Tag confident matches automatically** (off by default). The app tags the matches it's sure of by itself, and you confirm each one later in Species to review. If the installed model isn't sure enough of any species yet, the switch says so and stays off; some models only do this for photos and videos with a location.
- **Log sightings for these tags.** **When I confirm the tag** (the default) adds the species to the dive only after you've checked it. **Straight away** adds it as soon as the app tags it.
- **Suggestions kept on this device**, with **Clear suggestions** to remove every suggestion and its cropped image on every device that syncs this logbook. Species you've tagged aren't affected.
- **Credits and licences** for the models and data inside it.

### 3. Open a photo or video

Open any photo or video from a dive. Names appear on the image, each with a line to the animal it belongs to. In a video they follow each fish as it plays, even in a busy group:

<img width="1600" alt="Five Sergeant Majors, each with its own label" src="https://raw.githubusercontent.com/wiki/submersion-app/submersion/images/species-02-live-school.png" />

The **fish button** at the top right shows where analysis is up to: plain means not analysed yet, a ring means it's analysing, amber means partly analysed or out of date, and green means done. Tap it for the labels menu:

<img width="1600" alt="The labels menu: 167 found, Names, All life, Off, Analyse again" src="https://raw.githubusercontent.com/wiki/submersion-app/submersion/images/species-04-labels-menu.png" />

- The first line says how many it found ("167 found").
- **Names** shows the names (the default). **All life** also puts a dot on every animal it found but couldn't name. **Off** hides everything.
- **Analyse** finishes a video that was only partly scanned, and **Analyse again** starts over, for example after a model update.

<img width="1600" alt="All life: white dots on the fish it found but didn't name" src="https://raw.githubusercontent.com/wiki/submersion-app/submersion/images/species-05-all-life.png" />

**Videos** are scanned in the background as soon as you open them, starting around the part you're watching. The scrub bar shows which stretches are done, and scanning pauses if you switch away from the app. When you pause, a dot marks each unnamed fish that was followed long enough to be worth naming.

### 4. Read the suggestions

The strip under the photo or video lists every species found, with the app's confidence: "Black margate 99%". Tap the extra count at the end (such as "+8") to see the whole list:

<img width="800" alt="Species in this video, with app tags and suggestions" src="https://raw.githubusercontent.com/wiki/submersion-app/submersion/images/species-07-species-sheet.png" />

- A **dashed chip with a sparkle** is a tag the app added by itself and you haven't confirmed yet.
- A **chip with a plus** is a suggestion, waiting for you to add it.
- A **pin** means the species has been recorded within 5 km of the dive site (from GBIF's public records). It's a helpful hint when it's there; a missing pin doesn't mean the name is wrong, only that nobody has recorded that species nearby.
- A **filled label** on the picture is a species you've tagged; an **outlined** one is the app's suggestion.

Use the percentages and pins together. A high score with a pin is very likely right; a low score with no pin (like the 43% "Indo-Pacific sailfish" above, an open-ocean fish that a shore dive on a Bonaire reef almost certainly didn't film) is the app saying it isn't sure.

### 5. Add, correct or dismiss

Tap the **lock** at the top to start editing. Then:

- Tap a **label** to open **Possible matches**: a close-up of the animal, the top candidates with their scientific names, confidence and "Recorded nearby", an **Add** button for each, **Other species...** to search for the right one yourself, and **Dismiss suggestion**.
- Tap a **dot** ("Unnamed fish, tap to name") to name a fish the app found but couldn't identify.
- In the species list, **Add** or dismiss each suggestion, or **Add all**.

<img width="600" alt="Possible matches for a Black margate: 99%, with two other candidates" src="https://raw.githubusercontent.com/wiki/submersion-app/submersion/images/species-06-possible-matches.png" />

Nothing changes until you tap **Save**; **Cancel** leaves everything as it was.

### 6. Check a whole dive at once

Every dive has a **Species** card listing what you saw. **Find species in photos** analyses every photo and video on that dive in one go, so you don't have to open them one by one.

<img width="800" alt="A dive's Species card, with Find species in photos and 40 species to review" src="https://raw.githubusercontent.com/wiki/submersion-app/submersion/images/species-08-dive-species-card.png" />

- It shows its progress ("Finding species: 3 of 19") and can be cancelled.
- If some photos or videos aren't on this device, it asks first and offers **Download and find**.
- It pauses if the device gets too warm, and waits its turn if another dive is already being checked.
- When it's done, it tells you what it checked, what it tagged and how many species are waiting for review.
- Later, **Check again** runs it again (for example after a model update). Your tags stay, and suggestions you dismissed come back.

### 7. Review and confirm

**Species to review** collects everything in one list. Open it from a dive's Species card ("40 species to review") or from the banner at the top of the Species page, which covers all your dives.

<img width="1000" alt="Species to review: tags to confirm, then suggestions to add" src="https://raw.githubusercontent.com/wiki/submersion-app/submersion/images/species-09-review.png" />

- **Tagged by the app, not yet confirmed:** **Confirm** or **Remove** each one, or **Confirm all**.
- **Suggested:** **Add** each one, or dismiss it with the X.
- Each row says how many photos or videos it's in and how sure the app is. Tap a row to see each photo or video it came from.
- Changed your mind? Every decision has **Undo**, and nothing is kept until you tap **Save**.
- Items are grouped by dive, then site photos, then photos that aren't linked to a dive.

### What a tag does

Tagging or confirming a species on a dive's photo or video adds it to that dive's species list, if it isn't there already, and the photo shows up on that species' page. Removing a tag never deletes a sighting you logged yourself. Removing a tag the app added only removes the sighting the app created for it.

### Privacy

- Photos and videos are analysed on your device and never uploaded.
- The model downloads once, from the project's GitHub.
- "Recorded nearby" looks up public species records around the dive site's position, not your photos.
- Your tags and suggestions, with a small crop of each named animal (about 12 KB), sync with the rest of your logbook through the sync you already use, so all your devices see the same results.

### Tips

- Dives with a GPS position get better names, because the app uses the location to rule out species that don't live there.
- Fish are its strong suit. It names corals and other life less often.
- Treat every name as a suggestion. That's why everything goes through review before it's final.

How accurate is it? See the [species identification benchmark](Species-identification-benchmark), which compares the on-device model with Claude Haiku, Sonnet, Opus and Fable on 1,075 underwater photos.
