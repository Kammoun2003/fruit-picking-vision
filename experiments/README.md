# Experiment log

One entry per training or evaluation run. Every run gets a new name; old runs are never overwritten.

## Detector runs

| Run | Question it answers | State |
|---|---|---|
| `annotation01` | Is a model trained on the seed set (S1 + S2) good enough to pre-label the other sessions? | ✅ yes, 82 % of its boxes kept unchanged |
| `fruit01` | Main detector, trained on all reviewed sessions, validated on a whole held-out session | ✅ mAP50 0.984 on S4 |
| `fruit02` | Do longer training (150 epochs) and more varied scenes improve box precision? | planned |
| `fruit01` on S7 | Final score on a new session never used for any decision | planned |

How the datasets were built: [docs/training.md](../docs/training.md).

### `annotation01` (2026-11-07)

- **Goal:** helper model to pre-label S3–S6.
- **Data:** seed set S1 + S2, 100 images, mixed split (every 5th image → val): 80 train / 20 val. Boxes: apple 57, potato 52, pepper 49, banana 12, battery 0.
- **Command:** training package defaults, from pretrained YOLOv5s, 100 epochs, batch 4, image size 640.
- **Hardware / time:** GTX 1650 Ti 4 GB, 18 min.

| Class | P | R | mAP50 | mAP50-95 |
|---|---|---|---|---|
| all | 0.987 | 1.000 | 0.995 | 0.907 |
| banana | 0.984 | 1.000 | 0.995 | 0.786 |
| pepper | 0.987 | 1.000 | 0.995 | 0.976 |
| potato | 0.987 | 1.000 | 0.995 | 0.915 |
| apple | 0.990 | 1.000 | 0.995 | 0.951 |

- **Observations:** the val images are neighbouring frames of train images, so these scores are optimistic. Banana has the least precise boxes (9 training boxes). Battery cannot be detected (no training boxes). Curves: [results/annotation01/results.csv](../results/annotation01/results.csv).
- **Next step:** use it to pre-label S3–S6 and measure it by the review.

### Pre-label review (S3–S6)

`annotation01` proposed 1 602 boxes on the 195 images of S3–S6 (confidence ≥ 0.25). Every image was then reviewed by hand. Matching proposals to the final labels (IoU ≥ 0.5):

| Outcome | Boxes | Share of proposals |
|---|---|---|
| kept unchanged (IoU ≥ 0.9) | 1 314 | 82 % |
| box adjusted | 69 | 4 % |
| class changed | 174 | 11 % |
| deleted (false or duplicate) | 45 | 3 % |
| added by hand (missed) | 96 | – |

- **Class changes:** batteries proposed as pepper (116) or potato (34) make up 150 of the 174; the model had never seen a battery. Between the food classes there were only 23 changes (mostly pepper ↔ apple).
- **Missed objects:** potato 53, battery 31, banana 7, apple 4, pepper 1.
- **Duplicates:** 34 objects got two boxes with different classes, because YOLOv5's NMS only merges boxes of the same class.
- **S6** (empty table with non-target objects): all 10 proposals were false and deleted; the 12 images are kept as background examples.
- **Final labels S3–S6:** apple 375, potato 368, banana 365, pepper 363, battery 182.
- **Conclusion:** apart from the unknown battery class, the helper was right about 90 % of the time; reviewing was much faster than drawing.

### `fruit01` (2026-11-08)

- **Goal:** detector for the robot.
- **Data:** all 295 reviewed images. Split by whole session: train S1, S2, S3, S5, S6 (244 images, 1 361 boxes); val **S4** (51 images, 462 boxes: banana 102, pepper 99, potato 101, apple 109, battery 51).
- **Command:** same settings as `annotation01`, again from pretrained YOLOv5s (not from `annotation01`).
- **Hardware / time:** GTX 1650 Ti 4 GB, 54 min; best epoch 97 of 100.

| Class | P | R | mAP50 | mAP50-95 |
|---|---|---|---|---|
| all | 0.991 | 0.985 | 0.984 | 0.876 |
| banana | 0.999 | 0.990 | 0.995 | 0.859 |
| pepper | 0.969 | 1.000 | 0.972 | 0.872 |
| potato | 0.990 | 1.000 | 0.995 | 0.890 |
| apple | 0.999 | 0.936 | 0.962 | 0.905 |
| battery | 0.999 | 1.000 | 0.995 | 0.854 |

- **Observations:**
  - Confusion matrix ([results/fruit01/confusion_matrix.png](../results/fruit01/confusion_matrix.png)): about **6 % of apples are predicted as pepper** and 1 % as potato, hence apple recall 0.94. Few misses (pepper 3 %, banana and potato 1 %), few false boxes on the background (mostly pepper).
  - Battery: 51 / 51 found, no confusion.
  - Slightly lower than `annotation01`, but measured on a whole unseen scene, so much more trustworthy.
  - mAP50-95 was still rising at the end (0.77 at epoch 50 → 0.87 at epoch 100): longer training may give tighter boxes.
  - S4 also selected `best.pt`, so the score is slightly optimistic; no settings were tuned on it.
  - The same model through [detector/fruit_detector.py](../detector/fruit_detector.py) on S4: 454 correct, 5 false, 8 missed, mean IoU 0.93, ~13 ms per image.
- **Next step:** integration on the robot; a new session S7 as the final test; possibly `fruit02`.

## Voice intent runs (2026-11-03)

Model `doubao-seed-2-1-pro-260628` (Volcengine Ark), `temperature=0`, thinking disabled, test set [tests/intent_test_set.csv](../tests/intent_test_set.csv) (60 sentences: 38 EN, 22 ZH). Result files are in [results/](../results/).

| Run | Change | Command acc. | Exact | Unsafe | Missed | Median latency |
|---|---|---|---|---|---|---|
| v1 | first prompt | 96.7 % | 96.7 % | 0 | 1 | not measured |
| v2 | START_SINGLE examples, COUNT for several classes, reply language; test #42 relabelled | 98.3 % | 98.3 % | **1** | 0 | 4.0 s |
| v3 | vague requests ("take something") are NONE | **100 %** | **100 %** | 0 | 0 | 4.5 s (max 13.4 s) |

- **v1 errors:** #12 "抓取一个" → NONE (the model found "grab one" too vague); #42 "How many apples and bananas?" → `COUNT null`, which the test expected as NONE. The spec now allows `COUNT null` for several classes (it moves nothing and answers the question), so #42 was relabelled.
- **v2 error:** the new "pick one object" examples made "Take something." look like `START_SINGLE` — an **unsafe** error, introduced by fixing another one. v3 adds an explicit rule for vague requests.
- **v3 checks beyond the score:** 0 / 56 replies in the wrong language (v1 answered "Give me an orange." in Chinese), 0 COUNT replies stating a number, 0 replies claiming an action was done.
- **Caveat:** the prompt was tuned on this same test set, so 100 % is optimistic. A new, unseen set of sentences is needed for an honest final score.
- **Latency:** 4–5 s median per LLM call is slow for a spoken command. Next: compare a lighter model on the same set.

## Hold-out set and model comparison (2026-11-03/04)

The hold-out set [tests/intent_holdout_set.csv](../tests/intent_holdout_set.csv) has 31 new sentences (18 EN, 13 ZH) written after prompt v3 was frozen. Every model below was run **once** on each set with prompt v3, without any further change.

| Model | Tuning set (60) | Hold-out set (31) | Unsafe | Median latency tuning / hold-out |
|---|---|---|---|---|
| `doubao-seed-2-1-pro-260628` | 60/60 | **31/31** | 0 | 4.5 s / 4.9 s |
| `doubao-seed-2-1-lite-260915` | 59/60 | 30/31 | **1** | 4.8 s / 3.7 s |
| `doubao-seed-2-0-mini-260428` | 60/60 | **31/31** | 0 | **3.1 s / 2.2 s** |

- **Prompt v3 generalises:** 31/31 on sentences it was never tuned on, with the pro model and with the mini model. The 100 % on the tuning set was not only overfitting.
- **lite errors:** "How many batteries are there?" → `NONE` (missed), and "Apple." → `PICK apple` (**unsafe**: a one-word request was treated as a motion).
- **mini** was as accurate as pro and the fastest, **but its replies are in the wrong language** (see the correction below). This comparison only scored the command and object, not the reply.
- `doubao-seed-1-6-flash-250828` and `doubao-1-5-lite-32k-250115` are listed by the API but return HTTP 404 for this account (not activated).
- **Limits:** one run per model and set; latency includes the network and varies over the day. Before choosing mini for good, repeat both runs at another time of day.

### Correction: reply language (2026-11-16)

A live test of the web demo with mini answered "give me an apple" in Chinese. Re-checking the saved results of the comparison above (answers from the model only; the bilingual stop/status shortcut replies are excluded):

| Model | Tuning set: replies in the wrong language | Hold-out set |
|---|---|---|
| `doubao-seed-2-1-pro-260628` (v3) | 0 / 56 | 0 / 31 |
| `doubao-seed-2-1-lite-260915` | 0 / 56 | 0 / 31 |
| `doubao-seed-2-0-mini-260428` | **33 / 56** | **17 / 31** |

So the earlier conclusion "mini is the candidate" was incomplete: mini picks the right command, but answers almost every English request in Chinese, despite the prompt rule.

**Fix:** instead of tuning the prompt again (which would invalidate the frozen v3 results), `intent.match_language()` checks the reply after validation. If a request without Chinese characters gets a reply with Chinese, or the other way round, the reply is replaced by a fixed sentence in the request's language (e.g. "OK, I will hand you the apple."). The command and object are never changed, and the fixed sentences follow the reply rules (no "done", no numbers).

**Check:** replaying every saved answer through the guard leaves **0** wrong-language replies in all runs; the command scores are unchanged by construction. The self-test has 4 new cases (27/27). `evaluate.py` now reports `model_wrong_language` (how often the model was wrong) and `reply_wrong_language` (what is left after the guard) for every new run.

**Choice for the demo:** mini with the language guard (accurate, fastest, replies fixed by code); pro remains the choice if natural model-written replies matter more than speed.

## On the robot: World coordinates and the full chain (2026-11-16)

Setup: the robot's Jetson AGX Orin (GPU), `fruit01` through [detector/fruit_localizer.py](../detector/fruit_localizer.py) in a separate Python environment, head camera at 1280×720 with depth aligned to color, a colleague's preliminary eye-to-hand calibration of the head camera (`T_world_camera`, robot World frame). The head stayed in its calibration pose. **The arm did not move** in any of these tests.

### Position checks without the arm

| Check | How | Result |
|---|---|---|
| Depth | camera-to-apple distance vs a tape measure | `depth_m` 0.468 m matched the tape measure |
| Camera axes | object moved right / down in the image | camera X / Y increased as expected |
| Calibration applied correctly | World point recomputed by hand from `xyz_camera` and the matrix | identical to the program's result |
| Flat table | four objects spread over the table (two apples, two peppers) | the two apples, 23 cm apart: World Z −0.3055 and −0.3058 m (**0.3 mm** apart); peppers 1–2 cm higher (taller objects; depth is measured on the top surface) |
| Distances | two pairs measured with a ruler | apples 22.6 cm, peppers 36.3 cm from the camera; the ruler agreed |
| Repeatability | the same apple measured twice, about 4 h apart | (−0.0748, −0.3793, −0.3055) and (−0.0748, −0.3802, −0.3073) m: within **1–2 mm** |

Axis directions on the table, useful for grasp planning: +X towards the image's left, −Y away from the robot, +Z up; the table lies about 0.3 m below the World origin.

- **Conclusion:** depth, intrinsics and the rotation part of the calibration are consistent. The **absolute position** (does World (x, y) really match the arm?) can only be checked with the arm: next step, the reference-point check ([robot/refpoint_check.py](../robot/refpoint_check.py)).

### Full chain in dry-run

[robot/fruit_server.py](../robot/fruit_server.py) on the robot (real camera, dry-run motion), commands through [voice/robot_bridge.py](../voice/robot_bridge.py), then through the voice web page running on the robot:

| Command | Result |
|---|---|
| `COUNT` | "2 pepper, 2 apple": matched the table |
| `PICK apple` | most confident apple; planned 10 cm above → 2 cm below its top surface → up → hand-over |
| `REMOVE battery` (no battery on the table) | refused: "no battery found on the table"; no move sent |
| `REMOVE battery` (battery added) | grasp planned at its position → waste bin |
| `SORT apple` | grasped the remaining apple → apple box → asked again → none left → stopped |
| `START_AUTO` | both peppers into the pepper box on its own, then back to manual mode |
| Voice page: "give me an apple" + Confirm | `set_work_mode → grasp_object(apple) → move_object_to(apple, hand_over)`, shown as DONE |

- **Not yet tested at that point:** real arm motion, the microphone on the robot, the speed of a full sorting run (real motion: next section).

## Real grasping on the robot (2026-11-20 to 11-26)

Same chain, now with the robot-side motion module (a colleague's `fruit_motion.py`: grasp from the side at about 50°, three measured reference grasps, a taught hand gesture per class, recorded joint positions for the places), speed 5 % then 10 %, supervisor approval and the hardware emergency stop at hand.

| Test | Result |
|---|---|
| Calibration against the real arm (colleague, 3 apple positions) | predicted arm position within 0.4–0.7 cm |
| `hover` mode (stop 10 cm before an apple) | the hand stopped in front of the apple |
| `grasp` mode (grasp, lift, put back) | apple grasped, lifted and put back |
| `full` mode, apple and pepper with `grasp_object` + `move_object_to` | each grasped and placed in its box |
| Voice page: "sort the peppers", other fruits on the table | peppers in the middle of the table sorted into their box; other fruits left in place |
| Questions and refusals (count, a class without a destination) | correct answers, refusals before any motion |

Problems met and how they were handled (details in [robot/README.md](../robot/README.md#on-the-real-robot-2026-11-20-to-11-26)):

- **Wrong arm configuration:** with a pose-only joint move the controller reached the approach point with the wrist turned (129° from the measured grasp). Fixed by computing the approach joints with inverse kinematics from the nearest measured grasp and moving there in joint space.
- **The SDK's kinematics library vs the controller:** forward kinematics of the measured joints gave the measured poses shifted by a constant (+4.2 cm in x and z) for all three references (spread 0.07 mm). The shift is measured at every connection and applied; the library then reproduces the measured grasps within 2°.
- **Same configuration:** checked by continuity (hand moved in 40 steps, largest joint step about 2°, limit 5°) instead of a fixed distance to the reference, which wrongly refused fruit 12 cm from a reference.
- **Wrist singularity:** the back-right reference grasp has joint 5 ≈ 7°; a pepper there made a joint jump 12° in one step and was refused before moving. A new reference grasp for that area is needed.
- **Lighting:** one session detected nothing until the room lighting was restored (the training images have little lighting variation).
- **Banana:** the controller refused the straight move to the banana (`CONTROLLER_DATA_RETURN_FALSE`); the colleague re-tuned the banana grasp, and bananas were then sorted.
- **Hand-over:** "give me an apple" grasped the apple, then failed with "place not recorded": the `hand_over` position was recorded but missing from the motion module's place list. Added to the list.
- **Automatic mode stopped early:** a battery 23 cm from the nearest reference grasp (limit 22 cm) was refused, and automatic mode stops at a failed grasp. The server's work area was reduced to the taught area (x −0.12…0.16, y −0.46…−0.27 m), so such objects are skipped instead.

Final test (2026-11-26), all classes on the table, automatic mode: battery to the waste bin, pepper to `box_1`, apple and banana to `box_2`, about 20 s per fruit (grasp start to drop). A potato and a pepper just outside the reduced work area were left on the table, as designed. Not measured: a counted success rate over a long series, the microphone on the robot, and a final detector test on a new session (S7).

## Entry template

### `<run name>`

- **Goal:**
- **Data:** train sessions / val sessions, image and box counts per class
- **Command:**
- **Hardware / time:**

| Class | P | R | mAP50 | mAP50-95 |
|---|---|---|---|---|
| all | | | | |

- **Observations:** weak classes, confusions (confusion matrix), typical misses and false positives
- **Next step:**
