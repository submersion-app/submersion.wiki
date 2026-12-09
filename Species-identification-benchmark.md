Submersion identifies the marine life in dive photos and videos with a model that runs entirely on the device. We wanted a measured answer to an obvious question: would a frontier vision model in the cloud simply do better, and what would it cost? So we built a repeatable benchmark that puts the app's on-device model and twelve Claude configurations on the same held-out photos and grades them the same way: Haiku 5.5, Sonnet 5.5, Opus 5.5 and Fable 5.2, each at medium, high and max effort.

**Summary**

- **Claude Fable 5.2 at high effort is the first model to clearly beat the on-device model:** 75% right on the first guess against 65% (McNemar p < 0.001), and 78% at max effort. It wins at every coverage level, on the species in the on-device model's own catalogue (76% against 69%), and in every region.
- **No other Claude model does.** Opus 5.5 ties the on-device model at medium and high effort (64% and 65%) and edges ahead only at max (68%, p = 0.20, not significant), at about 14 times the cost of high. Sonnet 5.5 reaches 54% at max, and Haiku 5.5 stays at 25% to 27% whatever the effort.
- **Effort matters most for Fable.** Medium effort gives 65%, a tie; high gives 75% for about $6 per 500 photos at batch prices. Max adds three more points for about $28.
- **The on-device model is still better calibrated than every Claude model except Fable,** and free, offline and private: at its operating point (87% precision) it names 64% of photos; only Fable names more at that precision (68% at high, 74% at max).
- **The errors are complementary.** Used only as a second opinion on the photos the on-device model isn't sure of, Fable at high effort lifts coverage from 64% to 83% at 88% precision, for $5.12 per 500 photos at batch prices.

<img width="800" alt="Right species on the first guess for twelve Claude configurations against the on-device model's 65%: Fable max 78%, Fable high 75%, Opus max 68%, the rest at or below 65%" src="https://raw.githubusercontent.com/wiki/submersion-app/submersion/images/bench-01-top1.png" />

### The two pipelines

<img width="1000" alt="The on-device pipeline (two detectors, crop, BioCLIP 2, location and naming layer) and the cloud pipeline (photo and prompt to Claude, structured output)" src="https://raw.githubusercontent.com/wiki/submersion-app/submersion/images/bench-00-pipelines.png" />

**On-device model** (species pack 2026.11.20.0513: the bundle of models the app downloads once, about 600 MB; Core ML on Apple platforms, ONNX Runtime elsewhere)

1. **Detection.** Two detectors run on each photo at 640 px: the Community Fish Detector (RF-DETR nano) and FathomNet's MegaLodon (YOLO11x). Their boxes are merged at IoU 0.5, up to 8 per photo.
2. **Crop.** Each box gets 10% padding and a centre crop to 224 px.
3. **Embedding.** BioCLIP 2 (ViT-L/14) embeds the crop, and it is compared with text embeddings of 9,151 candidate species.
4. **Location.** Candidates are narrowed to species GBIF has recorded in the photo's 5° grid cell and its neighbours.
5. **Naming layer.** A small layer trained on photos turns the scores into a confidence. A name is shown at 0.47 or more (the "Surer" level) and can be tagged automatically at 0.93 or more.

**Cloud: Claude through the Message Batches API**

- Models `claude-haiku-5-5`, `claude-sonnet-5-5`, `claude-opus-5-5` and `claude-fable-5-2`, each at effort `medium`, `high` and `max`; `max_tokens` 64,000; no fallback on refusal.
- The whole photo is sent, with this system prompt:

  > You identify marine life in underwater photos for a dive log app. Name the main animal (or coral, or plant) the photo is of. Give the scientific name at species level when you can. Your confidence is the probability, from 0 to 1, that your species is right. Be calibrated: a wrong answer given with high confidence is worse than a low-confidence one.

- The user turn is the photo plus one line built from the test row, with nothing that hints at the label:

  ```text
  Region: red sea, near latitude 27, longitude 34.
  What species is this?
  ```

- Answers come back through structured output against a JSON schema: `{"scientific_name": string, "confidence": number}`. A confidence outside 0 to 1 is marked invalid and never counted.
- Full runs go through the Message Batches API at half price. Answers are stored per photo fingerprint, so a rerun only pays for what's new.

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
- **Matched comparisons.** The on-device model has one operating point (64% coverage, 87% precision). For each cloud configuration we find the confidence cut-off that matches the on-device model's coverage, and the one that matches its precision, and report what the model reaches there.
- **Cross-fitting.** Cut-offs are chosen on one fold of photos and applied to the other, then pooled. A cut-off is never chosen on the photos it's scored on, and every breakdown reuses the same cut-offs, so the parts add up to the whole.
- **Non-answers count as wrong.** At 64,000 output tokens, 8 Opus max answers, 2 Sonnet max answers and 1 Fable max answer were still cut off mid-thought; Sonnet at medium refused 2 photos (stop reason `refusal`, category `reasoning_extraction`). Every other request in all twelve configurations returned an answer.
- **Cost** uses each answer's actual input and output tokens at Anthropic's list prices (checked 2026-12-08), halved for batches.

### Results

| | Effort | Top-1 species | Top-1 genus | Precision at 64% coverage | Coverage at 87% precision | Confidently wrong | p (top-1 against on-device) | Per 500 photos (batch) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **On-device model** | | 65% (62 to 68) | 72% | 87% | 64% | 0.7% | | Free |
| **Fable 5.2** | max | **78% (75 to 80)** | **84%** | **93%** | **74%** | 1% | < 0.001 | $28.04 |
| | high | **75% (72 to 78)** | 82% | 92% | 68% | 1% | < 0.001 | $5.98 |
| | medium | 65% (62 to 68) | 76% | 86% | 56% | 4% | 1.00 | $3.17 |
| Opus 5.5 | max | 68% (65 to 70) | 78% | 84% | 54% | 1% | 0.20 | $42.50 |
| | high | 65% (62 to 68) | 74% | 82% | 45% | 1% | 0.88 | $3.22 |
| | medium | 64% (61 to 67) | 73% | 83% | 51% | 1% | 0.62 | $2.94 |
| Sonnet 5.5 | max | 54% (51 to 57) | 68% | 74% | 37% | 1% | < 0.001 | $15.82 |
| | high | 51% (48 to 54) | 65% | 70% | 31% | 3% | < 0.001 | $1.46 |
| | medium | 45% (42 to 48) | 60% | 69% | 22% | 4% | < 0.001 | $0.81 |
| Haiku 5.5 | max | 27% (24 to 30) | 43% | 42% | 9% | 1% | < 0.001 | $1.24 |
| | high | 25% (22 to 28) | 42% | 39% | 7% | 1% | < 0.001 | $0.10 |
| | medium | 27% (24 to 30) | 42% | 41% | 5% | 1% | < 0.001 | $0.09 |

95% intervals in brackets. "Precision at 64% coverage" and "coverage at 87% precision" are the matched comparisons; the on-device row shows its own operating point. Confidences come in steps, so a cut-off matched to 64% coverage actually reaches 62% to 64% for Opus and Fable and 57% to 60% for Sonnet.

On the 1,013 photos of species in the on-device model's catalogue the picture is the same: on-device 69%, Fable max 79% and Fable high 76% (both p < 0.001), Opus max 69% (p = 0.84).

**Agreement between the on-device model and Fable at max effort** on top-1:

| | Fable right | Fable wrong |
| --- | --- | --- |
| **On-device right** | 594 | 107 |
| **On-device wrong** | 241 | 133 |

Fable is right on 241 photos the on-device model gets wrong, but the on-device model is still right on 107 that Fable gets wrong. Together they get 88% right. 85 photos (8%) beat all thirteen configurations: hard photos, and probably some wrong labels.

### Accuracy against cost, and what effort buys

<img width="800" alt="Accuracy against cost per 500 photos on a log scale: Fable climbs from 65% at $3 to 75% at $6 and 78% at $28; Opus stays near 65% until max at $42; Sonnet climbs from 45% to 54%; Haiku stays near 26%" src="https://raw.githubusercontent.com/wiki/submersion-app/submersion/images/bench-08-cost-accuracy.png" />

| | Mean output tokens per photo (medium / high / max) | Top-1 (medium / high / max) |
| --- | --- | --- |
| Fable 5.2 | 55 / 336 / 2,542 | 65% / 75% / 78% |
| Opus 5.5 | 326 / 382 / 8,237 | 64% / 65% / 68% |
| Sonnet 5.5 | 61 / 320 / 6,067 | 45% / 51% / 54% |
| Haiku 5.5 | 438 / 557 / 9,660 | 27% / 25% / 27% |

Input is about 1,311 tokens per photo for every model (the image and a short prompt). The models spend effort very differently:

- **Fable** answers at medium effort in a median of 30 output tokens, essentially without deliberating, and ties the on-device model. At high it thinks for a few hundred tokens and gains ten points. That step is the best value in the benchmark.
- **Opus** thinks about as much at medium as at high and gets the same answers. Max writes about 25 times as many tokens (median 4,058, and a tenth of answers over 22,000) for three points.
- **Sonnet** gains steadily with effort but stays well below the on-device model.
- **Haiku** spends nearly 10,000 output tokens per photo at max effort and gets nothing for them. Its limit is recognition, not reasoning.

Max effort is also slow and long-tailed: the slowest tenth of Opus max answers took over 22,000 output tokens. With the original 16,000-token limit, 5% to 7% of max-effort answers were cut off in a trial; the benchmark now allows 64,000.

### Coverage against precision

Top-1 ignores confidence. In the app, what matters is the trade-off between how many photos get a name and how many of those names are right.

<img width="800" alt="Coverage against precision: Fable max sits above the on-device model's operating point; Opus max passes just below it; Sonnet and Haiku are well below" src="https://raw.githubusercontent.com/wiki/submersion-app/submersion/images/bench-05-coverage-precision.png" />

- At the on-device model's **Surer** level (names shown to the user, 64% coverage at 87% precision), only Fable does better: 92% to 93% precision at the same coverage. Opus max reaches 84%, Sonnet max 74%.
- At the on-device model's **auto-tag** level (22% of photos at 97% precision), Opus and Fable are level with it or slightly above. At the very confident end, the three agree.

### Calibration

The system prompt asks for a calibrated probability.

<img width="800" alt="Reliability diagram, each model at its most accurate effort: Fable, Opus and Sonnet sit on or above the diagonal at high confidence; Haiku is below it in the middle range" src="https://raw.githubusercontent.com/wiki/submersion-app/submersion/images/bench-04-calibration.png" />

| Stated confidence | Fable max: photos, right | Opus max | Sonnet max | Haiku medium |
| --- | --- | --- | --- | --- |
| under 0.3 | 28, 4% | 90, 24% | 197, 17% | 287, 7% |
| 0.3 to 0.5 | 130, 43% | 268, 43% | 310, 35% | 411, 17% |
| 0.5 to 0.7 | 323, 67% | 265, 67% | 255, 61% | 274, 41% |
| 0.7 to 0.8 | 85, 84% | 97, 85% | 70, 81% | 34, 68% |
| 0.8 to 0.9 | 231, 94% | 170, 95% | 117, 91% | 52, 87% |
| 0.9 and over | 277, 99% | 177, 97% | 124, 97% | 17, 94% |

- **Fable is confident often and right when it is:** 277 answers at 0.9 or more, 99% of them right. At high effort it is the same (281 answers, 99%).
- **Opus is slightly underconfident** at every effort: a stated 0.73 is right 85% of the time at max.
- **Sonnet's calibration improves with effort.** At medium, 11% of its answers at 0.9 or more were wrong (its 4.5% confidently-wrong rate); at max, 3%.
- **Haiku is overconfident in the middle** at every effort: a stated 0.35 is right 17% of the time.

### Where each side is stronger

**Subject size.** "Box size" is the side of the on-device model's detection box in pixels: roughly how big the animal is in the photo.

<img width="800" alt="Top-1 by subject size: Fable max leads at every size; the on-device model is ahead of Opus max only at 256 px and over" src="https://raw.githubusercontent.com/wiki/submersion-app/submersion/images/bench-02-subject-size.png" />

| Box size | Photos | On-device | Opus max | Fable high | Fable max |
| --- | --- | --- | --- | --- | --- |
| 256 px and over | 607 | 75% | 69% | 79% | **81%** |
| 128 to 255 px | 297 | 64% | 65% | 73% | **74%** |
| 64 to 127 px | 115 | 46% | 70% | 68% | **71%** |
| under 64 px | 25 | 12% | 48% | **56%** | **56%** |
| no box | 31 | 0% | 74% | 68% | **84%** |

Once the detector has a good box, the on-device model is competitive: on large subjects it beats Opus even at max effort (75% against 69%), and trails Fable by four to six points. When the box is small, the crop is upsampled from very few pixels; when it's wrong or missing, the on-device model has nothing to name. Claude reasons over the whole scene, so it degrades much more gently. The on-device model's weakness is upstream of classification: it's in detection.

**Region.**

<img width="800" alt="Top-1 by region: Fable max leads in every region; the on-device model and Opus max are within a few points of each other except on the Great Barrier Reef and in the Mediterranean" src="https://raw.githubusercontent.com/wiki/submersion-app/submersion/images/bench-06-regions.png" />

| Region | Photos | On-device | Opus max | Fable high | Fable max |
| --- | --- | --- | --- | --- | --- |
| Red Sea | 195 | 75% | 76% | 82% | **85%** |
| Caribbean | 163 | 70% | 71% | 76% | **82%** |
| Hawaii | 159 | 69% | 68% | 76% | **79%** |
| Coral Triangle | 210 | 63% | 64% | 70% | **71%** |
| California | 131 | 62% | 63% | 79% | **82%** |
| Mediterranean | 88 | 59% | 67% | **74%** | 73% |
| Great Barrier Reef | 129 | 51% | 63% | 70% | **71%** |

Fable leads everywhere, by the most in California (+20 points over the on-device model) and on the Great Barrier Reef (+20). The Great Barrier Reef is the on-device model's weakest region.

**Group** (small samples outside fish, so read these as hints):

| Group | Photos | On-device | Sonnet max | Opus max | Fable high | Fable max |
| --- | --- | --- | --- | --- | --- | --- |
| Fish | 819 | 65% | 55% | 68% | 74% | **77%** |
| Sea snails and nudibranchs | 146 | 63% | 42% | 58% | 77% | **79%** |
| Sharks and rays | 29 | 66% | 79% | 90% | 90% | **93%** |
| Crabs | 26 | 46% | 50% | 58% | 73% | **85%** |
| Sea stars | 26 | 88% | 77% | 88% | **96%** | 92% |
| Coral | 20 | **70%** | 60% | **70%** | 65% | 55% |
| Octopus | 9 | 78% | 67% | **89%** | **89%** | 78% |

Nudibranchs show the biggest difference between the Claude models. Telling them apart is mostly fine colour and pattern detail: the on-device model's close crop handles that better than Opus and Sonnet, but Fable is ahead of all of them. Coral is the one group where the on-device model is not behind, on only 20 photos.

### Examples

<img width="1200" alt="Six test photos. Top: a camouflaged crocodilefish, a Moorish idol through the surface, and a coral the on-device model named as the wrasse beside it, all right for Fable only. Bottom: a Klunzinger's bird wrasse Fable called its sister species, a Chromodoris nudibranch Fable called a look-alike, and a peacock blenny Fable called a razorfish" src="https://raw.githubusercontent.com/wiki/submersion-app/submersion/images/bench-07-examples.jpg" />

1. **Crocodilefish** (*Papilloculiceps longiceps*), Red Sea. Neither detector found it, so the on-device model named nothing. Every Claude model above Haiku got it, Fable at 0.90.
2. **Moorish idol** (*Zanclus cornutus*), Hawaii, seen through a rippling surface. The detector's box covered a 44 px fragment and the on-device model named a Hawaiian sergeant.
3. **Great star coral** (*Montastraea cavernosa*), Caribbean. From a 61 px box, the on-device model named a bluehead wrasse, and there is a small wrasse at the edge of the frame: most likely the right answer about the wrong subject.
4. **Klunzinger's bird wrasse** (*Gomphosus klunzingeri*), Red Sea. Fable named its Indian Ocean sister species, *G. caeruleus*, at 0.80 despite the Red Sea location; the on-device model, which filters candidates by where they've been recorded, got it right.
5. ***Chromodoris alcalai***, Coral Triangle. Fable said *C. dianae* at 0.72, a close look-alike; the on-device model was right and confident.
6. **Peacock blenny** (*Salaria pavo*), Mediterranean. Fable said *Xyrichtys novacula*, a razorfish from another family, at 0.80.

Photos from iNaturalist: (1) Selim Türeli, CC BY; (2) Lexi Amico, CC BY; (3) CC0; (4) CC0; (5) CC0; (6) Gavin Skeen, CC BY.

### Claude as a second opinion

Given complementary errors, the benchmark also measures a second opinion: the on-device model keeps every name it's confident of, the cloud model is asked only about the rest, and its answer is used only above a cut-off where its names are at least as accurate as the on-device model's own.

<img width="800" alt="Second opinion: the on-device model alone names 64% of photos; with Opus at medium 75%, with Fable at high 83%, with Fable at max 84%" src="https://raw.githubusercontent.com/wiki/submersion-app/submersion/images/bench-03-second-opinion.png" />

| | Coverage | Precision | Extra right names | Per 500 photos (batch / list) | Per extra right name (batch) |
| --- | --- | --- | --- | --- | --- |
| On-device model alone | 64% | 87% | | | |
| + Haiku, any effort | 64% to 65% | 86% to 87% | 0 to 4 | | |
| + Sonnet, high | 70% | 87% | 53 | $1.21 / $2.31 | $0.049 |
| + Opus, medium | 75% | 89% | 115 | $2.46 / $4.70 | $0.046 |
| + Opus, max | 76% | 88% | 116 | $37.07 / $72.18 | $0.687 |
| + Fable, medium | 77% | 86% | 111 | $2.65 / $5.04 | $0.051 |
| + **Fable, high** | **83%** | **88%** | **179** | **$5.12 / $9.78** | **$0.061** |
| + Fable, max | 84% | 89% | 198 | $24.95 / $48.85 | $0.271 |

Fable at high effort is the sweet spot: 179 extra right names across the 1,075 photos, nearly a fifth more photos named, with precision a little higher than the on-device model's own, for about $5 per 500 photos. Max adds 19 more names for five times the price; Opus max adds nothing over Opus medium.

### Tokens and cost

| | List price per MTok (input / output) | Per 500 photos, every photo (batch) |
| --- | --- | --- |
| Haiku 5.5 | $0.10 / $0.50 | $0.09 / $0.10 / $1.24 |
| Sonnet 5.5 | $2.00 / $10.00 | $0.81 / $1.46 / $15.82 |
| Opus 5.5 | $4.00 / $20.00 | $2.94 / $3.22 / $42.50 |
| Fable 5.2 | $8.00 / $40.00 | $3.17 / $5.98 / $28.04 |

Costs are medium / high / max effort, from each answer's actual tokens. Fable is twice Opus's price per token, but at medium and high effort it writes so few tokens that it costs about the same per photo; at max it is cheaper than Opus because it thinks far less. The on-device model costs nothing per photo once its 600 MB are downloaded, and it never sends a photo anywhere.

### Threats to validity

- **Training overlap on the Claude side isn't measured, and it matters more now.** The on-device classifier can't have seen these photos (they post-date its training data). The Claude models' training data isn't public, and iNaturalist is a likely source; photos from 2024 and 2025 may be in Fable 5.2's training data. The benchmark can split results at each model's training cutoff, but those cutoffs aren't recorded yet, so this run doesn't split. Any leakage would favour Claude, so Fable's lead is an upper bound until that split is run.
- **One prompt, one run per configuration.** A different prompt or a crop hint could move Claude's numbers. Any change of prompt starts a new series in the benchmark history rather than overwriting this one.
- **Research-grade labels are filtered by identifiability.** Photos the iNaturalist community could identify are probably easier than an average dive photo. Some of the 85 photos every configuration got wrong are probably mislabelled.
- **Small groups.** Outside fish, groups have 9 to 146 photos, and their intervals are wide.
- **Box size is the on-device model's view.** Breakdowns by box size use the on-device model's detector, so "no box" is by definition an on-device failure.

### Reproducing it

The benchmark lives in [submersion-app/species-pack](https://github.com/submersion-app/species-pack), and every full run is appended to [`benchmarks/history.jsonl`](https://github.com/submersion-app/species-pack/blob/main/benchmarks/README.md).

```bash
python3.14 -I fetch_testset.py photos-from-csv
python3.14 -I score.py --pack PACK
python3.14 -I benchmark.py fingerprint
python3.14 -I benchmark.py run --pack PACK --models claude:claude-fable-5-2:effort=high,claude:claude-opus-5-5:effort=max --limit 60
python3.14 -I benchmark.py run --pack PACK --models claude:claude-fable-5-2:effort=high,claude:claude-opus-5-5:effort=max
```

The run prints an estimated cost and asks before any paid call (`--max-usd` sets a ceiling on the estimate, not on what is actually spent). `--limit` trials call the API directly and stay out of the history; a trial is worth running first, because the estimate for a configuration with no stored answers is a guess, and max effort uses far more tokens than it assumes. All twelve configurations together cost about $233.

### Takeaways

- **Claude Fable 5.2 at high effort beats a 600 MB specialist pipeline** by ten points on the first guess and at every coverage level, for about $6 per 500 photos. It is the only Claude model that does.
- **More effort is not the same as more accuracy.** It helped Fable and Sonnet, barely moved Opus, and did nothing for Haiku. Opus at max costs seven times Fable at high and is seven points behind.
- **The on-device model's remaining errors are mostly detection errors:** small, camouflaged or obscured subjects. That's the part of its pipeline with the most headroom.
- **The on-device model is still the only option that is free, offline and private,** and it runs live on video, which a per-photo cloud call can't. Combined with Fable at high effort as a second opinion only on the photos it isn't sure of, 83% of photos get a name at 88% precision.

See also: [How to identify the species in your dive photos and videos](How-to-identify-the-species-in-your-dive-photos-and-videos).
