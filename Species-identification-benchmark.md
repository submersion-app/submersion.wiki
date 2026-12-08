Submersion identifies the marine life in dive photos and videos with a model that runs entirely on the device. We wanted a measured answer to an obvious question: would a frontier vision model in the cloud simply do better? So we built a repeatable benchmark that puts the app's on-device model and three Claude 5.5 models (Haiku, Sonnet and Opus) on the same held-out photos, grades them the same way, and prices the difference.

**Summary**

- **Top-1 accuracy is a tie between the on-device model and Opus:** 65.2% against 64.2% (McNemar p = 0.62). Sonnet reaches 45.3% and Haiku 26.9% (both p < 0.001).
- **The on-device model is better at knowing when it's right.** At the on-device model's operating point (87% precision) it names 64% of photos; held to the same precision, Opus names 51%, Sonnet 22%, Haiku 5%.
- **On the 1,013 photos of species in the on-device model's catalogue, it leads Opus,** 69% against 65% (p = 0.04).
- **The errors are complementary.** The on-device model and Opus are each right on about 200 photos the other gets wrong; together they get 83% right.
- **Opus wins on small, camouflaged and undetected subjects,** which is exactly where the on-device model's detect-then-classify design is weakest.
- **As a second opinion on the photos the on-device model isn't sure of, Opus lifts coverage from 64% to 75% at 89% precision,** for $2.46 per 500 photos at batch prices.

<img width="800" alt="Right species on the first guess: on-device 65%, Opus 64%, Sonnet 45%, Haiku 27%" src="https://raw.githubusercontent.com/wiki/submersion-app/submersion/images/bench-01-top1.png" />

### The two pipelines

<img width="1000" alt="The on-device pipeline (two detectors, crop, BioCLIP 2, location and naming layer) and the cloud pipeline (photo and prompt to Claude, structured output)" src="https://raw.githubusercontent.com/wiki/submersion-app/submersion/images/bench-00-pipelines.png" />

**On-device model** (species pack 2026.11.20.0513: the bundle of models the app downloads once, about 600 MB; Core ML on Apple platforms, ONNX Runtime elsewhere)

1. **Detection.** Two detectors run on each photo at 640 px: the Community Fish Detector (RF-DETR nano) and FathomNet's MegaLodon (YOLO11x). Their boxes are merged at IoU 0.5, up to 8 per photo.
2. **Crop.** Each box gets 10% padding and a centre crop to 224 px.
3. **Embedding.** BioCLIP 2 (ViT-L/14) embeds the crop, and it is compared with text embeddings of 9,151 candidate species.
4. **Location.** Candidates are narrowed to species GBIF has recorded in the photo's 5° grid cell and its neighbours.
5. **Naming layer.** A small layer trained on photos turns the scores into a confidence. A name is shown at 0.47 or more (the "Surer" level) and can be tagged automatically at 0.93 or more.

**Cloud: Claude via the Messages API**

- Models `claude-haiku-5-5`, `claude-sonnet-5-5` and `claude-opus-5-5`, effort `medium`, `max_tokens` 16,000, no fallback on refusal.
- The whole photo is sent, with this system prompt:

  > You identify marine life in underwater photos for a dive log app. Name the main animal (or coral, or plant) the photo is of. Give the scientific name at species level when you can. Your confidence is the probability, from 0 to 1, that your species is right. Be calibrated: a wrong answer given with high confidence is worse than a low-confidence one.

- The user turn is the photo plus one line built from the test row, with nothing that hints at the label:

  ```text
  Region: red sea, near latitude 27, longitude 34.
  What species is this?
  ```

- Answers come back through structured output against a JSON schema: `{"scientific_name": string, "confidence": number}`. A confidence outside 0 to 1 is marked invalid and never counted.
- Full runs go through the Message Batches API at half price, split under the 256 MB batch limit. Answers are stored per photo fingerprint, so a rerun only pays for what's new.

Both sides get the same thing: the whole photo, the region, and the position rounded to whole degrees. The comparison is "photo in, name out", each side running its whole pipeline.

### The test set

- **1,075 underwater photos** from iNaturalist, each with a research-grade identification, licensed CC0, CC BY or CC BY-SA.
- **Seven regions:** Coral Triangle (210), Red Sea (195), Caribbean (163), Hawaii (159), California (131), Great Barrier Reef (129) and Mediterranean (88).
- **Groups:** fish (819), sea snails and nudibranchs (146), sharks and rays (29), crabs (26), sea stars (26), coral (20) and octopus (9).
- **No training leakage on the on-device side.** BioCLIP 2's training data came from a GBIF download made on 2024-05-01. The test set only takes observations created from 2024-07-01 (two months' margin); these photos run from 2024-07-02 to 2026-11-15.
- **Held out from tuning.** The natural sample is split into two fixed halves. The on-device model's confidence bars are tuned on one half, and this benchmark uses only the other.
- **Fingerprinted.** Every photo's SHA-256 is committed (`testdata/photo_hashes.csv`). A missing, changed or unreadable photo is left out of both sides. One photo, a 10 MB animated GIF that no model accepts, was left out this way.

### Grading and statistics

- **Grading through GBIF.** The label and each answer are resolved to GBIF's accepted species key, so a synonym of the right species counts as right. Genus is graded the same way. GBIF's answers are cached in a committed file (`benchmarks/gbif_cache.json`), so a rerun grades exactly as before.
- **Intervals** are 95% Wilson intervals. **Paired comparisons** use an exact two-sided McNemar test on the photos where only one side is right.
- **Matched comparisons.** The on-device model has one operating point (64% coverage, 87% precision). For each cloud model we find the confidence cut-off that matches the on-device model's coverage, and the one that matches its precision, and report what the model reaches there.
- **Cross-fitting.** Cut-offs are chosen on one fold of photos and applied to the other, then pooled. A cut-off is never chosen on the photos it's scored on, and every breakdown reuses the same cut-offs, so the parts add up to the whole.
- **Cost** uses each answer's actual input and output tokens at Anthropic's list prices (checked 2026-12-07), with the batch discount shown separately.

### Results

| | Top-1 species | Top-1 genus | Coverage at 87% precision | Precision at 64% coverage | Confidently wrong | p (top-1 against on-device) |
| --- | --- | --- | --- | --- | --- | --- |
| **On-device model** | **65% (62 to 68)** | 72% | **64%** | **87%** | 0.7% | |
| Claude Opus 5.5 | 64% (61 to 67) | 73% | 51% | 83% | 1% | 0.62 |
| Claude Sonnet 5.5 | 45% (42 to 48) | 60% | 22% | 69% | 4.5% | < 0.001 |
| Claude Haiku 5.5 | 27% (24 to 30) | 42% | 5% | 41% | 0.7% | < 0.001 |

95% intervals in brackets. On the 1,013 photos of species in the on-device model's catalogue: on-device 69%, Opus 65% (p = 0.04), Sonnet 47%, Haiku 27%.

**Agreement between the on-device model and Opus** on top-1:

| | Opus right | Opus wrong |
| --- | --- | --- |
| **On-device right** | 497 | 204 |
| **On-device wrong** | 193 | 181 |

The 204 and 193 are almost equal, which is why top-1 is a tie, but they are different photos. An oracle choosing the better of the two would be right on 894 photos (83%). That gap is the room a second opinion has to work in. 162 photos (15%) beat every model, the on-device model included: hard photos, and probably some wrong labels.

### Coverage against precision

Top-1 ignores confidence. In the app, what matters is the trade-off between how many photos get a name and how many of those names are right.

<img width="800" alt="Coverage against precision: the on-device model's Surer point (64%, 87%) sits above every Claude curve; its auto-tag point (22%, 97%) sits on Opus's curve" src="https://raw.githubusercontent.com/wiki/submersion-app/submersion/images/bench-05-coverage-precision.png" />

- At the on-device model's **Surer** level (names shown to the user) it sits well above every Claude curve: 64% coverage at 87% precision, where Opus manages 83% precision.
- At the on-device model's **auto-tag** level (0.93) it names 22% of photos at 97% precision, which is right on Opus's curve. At the very confident end the two are level.
- Sonnet and Haiku are below the on-device model everywhere.

### Calibration

The system prompt asks for a calibrated probability. How well do the models deliver?

<img width="800" alt="Reliability diagram: Opus sits above the diagonal (underconfident), Sonnet close to it, Haiku below it in the middle range" src="https://raw.githubusercontent.com/wiki/submersion-app/submersion/images/bench-04-calibration.png" />

| Stated confidence | Opus: photos, right | Sonnet: photos, right | Haiku: photos, right |
| --- | --- | --- | --- |
| under 0.3 | 107, 12% | 185, 9% | 287, 7% |
| 0.3 to 0.5 | 322, 42% | 387, 21% | 411, 17% |
| 0.5 to 0.7 | 246, 66% | 140, 59% | 274, 41% |
| 0.7 to 0.8 | 79, 90% | 25, 72% | 34, 68% |
| 0.8 to 0.9 | 181, 95% | 146, 81% | 52, 87% |
| 0.9 and over | 140, 97% | 190, 89% | 17, 94% |

- **Opus is consistently underconfident.** When it says 0.73 it is right 90% of the time, and at 0.84 it is right 95% of the time. Its ranking is good, so a cut-off chosen on held-out photos (as the benchmark does) recovers it.
- **Sonnet is closest to the diagonal but uses the top of the scale freely.** 190 answers come in at 0.9 or more, and 11% of those are wrong. That is where its 4.5% confidently-wrong rate comes from.
- **Haiku is overconfident in the middle.** At a stated 0.35 it is right 17% of the time.
- Sonnet refused two photos (stop reason `refusal`). Both are counted as wrong; Haiku and Opus answered everything.

### Where each side is stronger

**Subject size.** "Box size" is the side of the on-device model's detection box in pixels: roughly how big the animal is in the photo.

<img width="800" alt="Top-1 by subject size: the on-device model leads at 256 px and over, Opus leads below 128 px and on photos where nothing was detected" src="https://raw.githubusercontent.com/wiki/submersion-app/submersion/images/bench-02-subject-size.png" />

| Box size | Photos | On-device | Opus | Sonnet | Haiku |
| --- | --- | --- | --- | --- | --- |
| 256 px and over | 607 | **75%** | 66% | 45% | 29% |
| 128 to 255 px | 297 | **64%** | 62% | 47% | 26% |
| 64 to 127 px | 115 | 46% | **65%** | 46% | 23% |
| under 64 px | 25 | 12% | **44%** | 32% | 20% |
| no box | 31 | 0% | **65%** | 45% | 10% |

This is the clearest result in the benchmark. Once the detector has a good box, a specialist embedding over a 224 px crop beats a general model looking at the whole frame. When the box is small, the crop is upsampled from very few pixels. When the box is wrong or missing, the on-device model has nothing to name. Claude reasons over the whole scene, so it degrades much more gently. The on-device model's weakness is upstream of classification: it's in detection.

**Region.**

<img width="800" alt="Top-1 by region for all four: the on-device model and Opus are within a few points in every region" src="https://raw.githubusercontent.com/wiki/submersion-app/submersion/images/bench-06-regions.png" />

The on-device model and Opus are within five points of each other in every region. The on-device model leads in Hawaii, the Caribbean, the Coral Triangle and California; Opus leads in the Red Sea, the Mediterranean and on the Great Barrier Reef, the on-device model's weakest region (51%). Sonnet and Haiku trail everywhere.

**Group** (small samples outside fish, so read these as hints):

| Group | Photos | On-device | Opus | Sonnet | Haiku |
| --- | --- | --- | --- | --- | --- |
| Fish | 819 | 65% | 64% | 46% | 27% |
| Sea snails and nudibranchs | 146 | **63%** | 55% | 28% | 13% |
| Sharks and rays | 29 | 66% | **86%** | 79% | 59% |
| Crabs | 26 | 46% | 54% | 46% | 19% |
| Sea stars | 26 | 88% | 88% | 62% | 54% |
| Coral | 20 | 70% | 60% | 65% | 20% |
| Octopus | 9 | 78% | 78% | 56% | 78% |

Nudibranchs stand out: the on-device model is eight points ahead of Opus, and Sonnet and Haiku collapse. Telling nudibranchs apart is mostly about fine colour and pattern detail that a close crop keeps and a whole-frame view loses.

### Examples

<img width="1200" alt="Six test photos. Top: a camouflaged crocodilefish, a Moorish idol through the surface, and a coral the on-device model named as the wrasse beside it, all right for Opus only. Bottom: a wunderpus Opus called a mimic octopus, a Paraflabellina Opus called Flabellina affinis, and a juvenile rockmover wrasse Sonnet called a lionfish at 0.93" src="https://raw.githubusercontent.com/wiki/submersion-app/submersion/images/bench-07-examples.jpg" />

1. **Crocodilefish** (*Papilloculiceps longiceps*), Red Sea. Neither detector found it, so the on-device model named nothing. Opus: right, at 0.75.
2. **Moorish idol** (*Zanclus cornutus*), Hawaii, seen through a rippling surface. The detector's box covered a 44 px fragment and the on-device model named a Hawaiian sergeant. Opus: right, at 0.80.
3. **Great star coral** (*Montastraea cavernosa*), Caribbean. From a 61 px box, the on-device model named a bluehead wrasse, and there is a small wrasse at the edge of the frame: most likely the right answer about the wrong subject. Opus named the coral.
4. **Wunderpus** (*Wunderpus photogenicus*), Coral Triangle. The on-device model was right and confident; Opus said mimic octopus at 0.55, the classic look-alike.
5. ***Paraflabellina ischitana*** against *Flabellina affinis*, a Mediterranean look-alike pair. The on-device model was right and confident; Opus was wrong at 0.88.
6. **Juvenile rockmover wrasse** (*Novaculichthys taeniourus*), Hawaii. The on-device model and Opus were right; Sonnet said *Dendrochirus barberi*, a lionfish, at 0.93.

Photos from iNaturalist: (1) Selim Türeli, CC BY; (2) Lexi Amico, CC BY; (3) CC0; (4) CC0; (5) Donald Davesne, CC BY; (6) eklemp, CC BY.

### Claude as a second opinion

A replacement is the wrong frame, given complementary errors. The benchmark also measures a second opinion: the on-device model keeps every name it's confident of, the cloud model is asked only about the rest, and its answer is used only above a cut-off where its names are at least as accurate as the on-device model's own.

<img width="800" alt="Second opinion: the on-device model alone names 64% of photos; with Opus, 75% at 89% precision" src="https://raw.githubusercontent.com/wiki/submersion-app/submersion/images/bench-03-second-opinion.png" />

| | Sent to the cloud | Coverage | Precision | Extra right names | p | Cost per 500 photos (batch / list) | Per extra right name (batch) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| On-device model alone | | 64% | 87% | | | | |
| + Haiku | 841 | 65% | 87% | 3 | 0.51 | $0.07 / $0.14 | $0.051 |
| + Sonnet | 841 | 69% | 87% | 40 | < 0.001 | $0.64 / $1.21 | $0.035 |
| + Opus | 841 | **75%** | **89%** | **115** | < 0.001 | $2.46 / $4.70 | $0.046 |

Opus adds 115 right names across the 1,075 photos, and precision goes up rather than down. Sonnet is cheaper per extra name but adds a third as many. Haiku adds nothing measurable.

### Tokens and cost

| | Input tokens per photo | Output tokens per photo | List price per MTok (input / output) | Per photo (list) | Per 500 photos, every photo (list) |
| --- | --- | --- | --- | --- | --- |
| Haiku 5.5 | 1,311 | 438 | $0.10 / $0.50 | $0.0003 | $0.17 |
| Sonnet 5.5 | 1,311 | 61 | $2.00 / $10.00 | $0.0032 | $1.62 |
| Opus 5.5 | 1,311 | 326 | $4.00 / $20.00 | $0.0118 | $5.88 |

Input is the same for all three: the image and a short prompt. Output varies a lot at the same effort setting. Sonnet answers in a median of 30 tokens; Haiku and Opus spend several hundred. The on-device model costs nothing per photo once its 600 MB are downloaded, and it never sends a photo anywhere.

### Threats to validity

- **Training overlap on the Claude side isn't measured.** The on-device model's classifier can't have seen these photos (they post-date its training data). The Claude models' training data isn't public, and iNaturalist is a likely source. The benchmark can split results at each model's training cutoff, but those cutoffs aren't recorded yet, so this run doesn't split. Any leakage would favour Claude, so the tie is, if anything, conservative for the on-device model.
- **One prompt, one effort setting, one run.** Effort `high`, a different prompt, or a crop hint could move Claude's numbers. Any change of prompt starts a new series in the benchmark history rather than overwriting this one.
- **Research-grade labels are filtered by identifiability.** Photos the iNaturalist community could identify are probably easier than an average dive photo. Some of the 162 photos every model got wrong are probably mislabelled.
- **Small groups.** Outside fish, groups have 9 to 146 photos, and their intervals are wide.
- **Box size is the on-device model's view.** Breakdowns by box size use the on-device model's detector, so "no box" is by definition an on-device failure.

### Reproducing it

The benchmark lives in [submersion-app/species-pack](https://github.com/submersion-app/species-pack), and every full run is appended to [`benchmarks/history.jsonl`](https://github.com/submersion-app/species-pack/blob/main/benchmarks/README.md).

```bash
python3.14 -I fetch_testset.py photos-from-csv
python3.14 -I score.py --pack PACK
python3.14 -I benchmark.py fingerprint
python3.14 -I benchmark.py run --pack PACK --models claude:claude-haiku-5-5,claude:claude-sonnet-5-5,claude:claude-opus-5-5 --limit 60
python3.14 -I benchmark.py run --pack PACK --models claude:claude-haiku-5-5,claude:claude-sonnet-5-5,claude:claude-opus-5-5
```

The run prints an estimated cost and asks before any paid call (`--max-usd` sets a ceiling). `--limit` trials call the API directly and stay out of the history. The full run, by batches, cost about $9 for all three models.

### Takeaways

- A 600 MB specialist pipeline matches the strongest Claude model on top-1, beats it on precision at useful coverage, and is clearly ahead of Sonnet and Haiku.
- The on-device model's remaining errors are mostly detection errors: small, camouflaged or obscured subjects. That's the part of the pipeline with the most headroom.
- A frontier model as a second opinion, only on the photos the on-device model isn't sure of, is the one configuration in which the cloud adds clear value: +11 points of coverage at slightly higher precision.

See also: [How to identify the species in your dive photos and videos](How-to-identify-the-species-in-your-dive-photos-and-videos).
