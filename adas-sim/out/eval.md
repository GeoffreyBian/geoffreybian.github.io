# Perception pipeline evaluation

Two Argoverse 2 logs from Pittsburgh (scene: 150 frames on a shopping street at about 9 m/s; scene2: 150 frames pulling away from a stop and then braking behind a slowing car), 7 ring cameras at 10 Hz. All numbers are on the corrected frames: the first conversion undistorted images that AV2 had already rectified, and both scenes were regenerated before this run (the 2D detections were recomputed on the new frames).

The pipeline reads only the camera calibration and images from scene_gt.json. It runs D-FINE-S on all 7 cameras, lifts each box to the ground with the camera geometry and a class height prior, merges duplicates across cameras, tracks in a ground-fixed frame and applies the GT threat rule. GT is used only here. A GT object counts when it is a car, truck, bus, pedestrian, cyclist or motorcycle, within 50 m, and its centre projects into at least one camera. Visibility is not occlusion-aware, so GT hidden behind a parked car or a bus still counts as a miss.

Precision is reported two ways. AV2 only labels objects on or near the drivable area, so cars in parking lots and the gas-station forecourt in scene have no GT. Using the log's own drivable-area map, unmatched predictions more than 3 m off it are counted separately ("off map"); "Precision" excludes them and "Precision incl. off map" does not. Matching is per frame on BEV centre distance: 2 m for vehicles and 1 m for pedestrians and riders, and separately 10 % of range (1 m floor). Lifting is judged by range error on a looser match.

Headline: cars are found at about 60 % recall and 61 to 66 % precision at the strict threshold, range error is 0.2 to 0.8 m inside 20 m and 1.6 to 2.3 m at 30 to 50 m with little bias, and the scene2 braking event warns at frame 79 against GT 77 (0.2 s late, one frame of it is the hysteresis) with 10 of 12 warn frames hit and no false warns on scene. Pedestrians are the weak class (14 to 22 % recall).

## Detection (class-agnostic)

| Scene | Threshold | TP | FP (on map) | FP off map | FN | Precision | Precision incl. off map | Recall |
|---|---|---|---|---|---|---|---|---|
| scene | 2 m veh / 1 m ped | 2600 | 1618 | 843 | 2785 | 0.62 | 0.51 | 0.48 |
| scene | 10 % of range | 3152 | 1117 | 795 | 2233 | 0.74 | 0.62 | 0.58 |
| scene2 | 2 m veh / 1 m ped | 1762 | 1025 | 613 | 2072 | 0.63 | 0.52 | 0.46 |
| scene2 | 10 % of range | 2137 | 863 | 367 | 1697 | 0.71 | 0.64 | 0.56 |

## Per class (class must match)

| Scene | Class | Precision (fixed) | Recall (fixed) | Precision (10 %) | Recall (10 %) |
|---|---|---|---|---|---|
| scene | car | 0.61 | 0.62 | 0.73 | 0.72 |
| scene | truck | 0.28 | 0.60 | 0.30 | 0.65 |
| scene | bus | n/a | 0.00 | n/a | 0.00 |
| scene | pedestrian | 0.61 | 0.22 | 0.77 | 0.31 |
| scene | cyclist | 0.15 | 0.03 | 0.40 | 0.12 |
| scene2 | car | 0.66 | 0.59 | 0.72 | 0.64 |
| scene2 | truck | 0.25 | 0.51 | 0.20 | 0.40 |
| scene2 | bus | 0.00 | n/a | 0.00 | n/a |
| scene2 | pedestrian | 0.70 | 0.14 | 0.89 | 0.34 |
| scene2 | cyclist | 0.00 | n/a | 0.00 | n/a |

## Range error by range bin

Matched class-agnostic within max(3 m, 25 % of range). Signed = predicted minus GT range (negative = we place objects too close). Recall uses the fixed threshold.

| Scene | Bin (m) | n | Median abs error (m) | Median signed (m) | Recall |
|---|---|---|---|---|---|
| scene | 0-10 | 483 | 0.34 | 0.06 | 0.74 |
| scene | 10-20 | 1080 | 0.52 | 0.00 | 0.65 |
| scene | 20-30 | 897 | 0.94 | -0.51 | 0.52 |
| scene | 30-50 | 1504 | 1.57 | -0.75 | 0.32 |
| scene2 | 0-10 | 551 | 0.23 | 0.14 | 0.92 |
| scene2 | 10-20 | 710 | 0.76 | 0.34 | 0.59 |
| scene2 | 20-30 | 835 | 1.61 | 0.43 | 0.26 |
| scene2 | 30-50 | 801 | 2.33 | 0.03 | 0.31 |

## Tracking and velocity

| Scene | ID switches | GT tracks matched at least once | Velocity error, moving GT (m/s) | Velocity error, static GT (m/s) |
|---|---|---|---|---|
| scene | 149 | 75 | 0.86 | 0.88 |
| scene2 | 45 | 29 | 0.99 | 0.62 |

## Threat

| Scene | GT warn frames | Predicted warn frames | GT first warn | Predicted first warn | Warn frames hit | False warn frames | GT caution or warn | Predicted caution or warn | False caution frames | Frame level agreement |
|---|---|---|---|---|---|---|---|---|---|---|
| scene | none | none | n/a | n/a | 0 of 0 | 0 | none | 93-95 | 3 | 0.98 |
| scene2 | 77-88 | 79-90 | 77 | 79 | 10 of 12 | 2 | 72-91 | 72-93 | 2 | 0.96 |

The scene2 event is a lead car (GT id 33) braking from about 5 m/s to a stop while the ego car approaches at 8 m/s, so the gap closes at 6.4 m/s and GT TTC falls just under 2.7 s from frame 77 to 88. The first version of the tracker warned at frame 86 (0.9 s late, 3 of 12 frames). The cause was the closing speed, not the range: the front camera lift of that car stayed within about 0.5 m of GT the whole time, and the car was seen by one camera only, so there was no merge flipping. The constant-velocity Kalman filter needs about 1 s to follow a car that starts braking, and its closing speed was 3.4 m/s against 6.4 m/s at frame 77 (TTC 5.3 s against 2.65 s). Raising the process noise from 3 to 6 m/s^2 moved the first warning only to frame 85 and made velocities noisier overall.

The fix is the single-camera TTC the ADAS v1 design already uses: for an in-lane object within 35 m that has 4 recent untruncated boxes from one camera, the closing speed is the camera-to-object distance times the growth rate of the box (d ln s / dt, a least-squares slope over 0.4 s). That estimate followed the GT closing speed within about 0.5 m/s with a lag of 1 to 2 frames. It read about 8 % low until the distance used was set 0.8 m behind the bumper (the box top is the roof and its width the wheel arches, both set back from the bumper). That setback was chosen from the geometry and checked on this one event, so treat it as fitted to one car. Result: first warn 79 against 77, caution from 72 exactly as GT, 10 of 12 warn frames, 2 trailing warn frames (89 and 90, while GT TTC climbs through 3.1 to 3.4 s and the hysteresis holds), and still no false warns on scene. The plot of range, closing speed and TTC for this car is in the pipeline agent's scratchpad (lead_before.png, lead_after.png).

The 3 false caution frames on scene (93 to 95) come from the extra pedestrian/rider lane-entry rule: a cyclist at 11 m, 7 m to the right, was given a lateral velocity toward the lane. GT has no such rule, so some of these are by design, but this one is noise in the rider's mono velocity.

## Ablations

Each variant re-runs the geometric stages from the same cached detections. The camera-count rows drop cameras from the pipeline but still score against GT visible in any of the 7 cameras, so lost coverage shows up as lost recall.

| Variant | Scene | P | R | P (10 %) | R (10 %) | Range MAE 10-20 | 20-30 | 30-50 | ID switches | First warn | Warn frames hit | False warn frames |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| default: 7 cameras, ground + height, box-scale TTC | scene | 0.62 | 0.48 | 0.74 | 0.58 | 0.52 | 0.94 | 1.57 | 149 | n/a | 0 | 0 |
| default: 7 cameras, ground + height, box-scale TTC | scene2 | 0.63 | 0.46 | 0.71 | 0.56 | 0.76 | 1.61 | 2.33 | 45 | 79 | 10 | 2 |
| + depth cue (DA-V2-S) | scene | 0.61 | 0.48 | 0.74 | 0.59 | 0.52 | 1.01 | 1.70 | 138 | n/a | 0 | 0 |
| + depth cue (DA-V2-S) | scene2 | 0.62 | 0.45 | 0.70 | 0.56 | 0.78 | 1.62 | 2.35 | 48 | 79 | 10 | 2 |
| Kalman-only TTC (no box-scale) | scene | 0.62 | 0.48 | 0.74 | 0.58 | 0.52 | 0.94 | 1.57 | 149 | n/a | 0 | 0 |
| Kalman-only TTC (no box-scale) | scene2 | 0.63 | 0.46 | 0.71 | 0.56 | 0.76 | 1.61 | 2.33 | 45 | 86 | 3 | 0 |
| no tracking (merged detections) | scene | 0.67 | 0.43 | 0.78 | 0.51 | 0.52 | 1.14 | 1.54 | 1751 | n/a | 0 | 0 |
| no tracking (merged detections) | scene2 | 0.68 | 0.43 | 0.75 | 0.52 | 0.77 | 1.66 | 2.50 | 970 | 69 | 11 | 8 |
| 5 cameras (no front_left/right) | scene | 0.60 | 0.40 | 0.71 | 0.48 | 0.68 | 1.10 | 1.55 | 130 | n/a | 0 | 0 |
| 5 cameras (no front_left/right) | scene2 | 0.61 | 0.39 | 0.71 | 0.47 | 0.78 | 1.66 | 2.32 | 40 | 79 | 10 | 2 |
| 4 cameras (front, sides, rear_right) | scene | 0.59 | 0.31 | 0.70 | 0.37 | 0.58 | 1.26 | 1.55 | 92 | n/a | 0 | 0 |
| 4 cameras (front, sides, rear_right) | scene2 | 0.67 | 0.30 | 0.72 | 0.35 | 0.80 | 1.81 | 2.26 | 30 | 79 | 10 | 2 |

Camera count: recall by bearing sector (fixed threshold) against GT visible in any of the 7 cameras, and time per frame.

| Variant | Scene | Front | Left | Right | Rear | Overall R | M4 ms | Orin NX 8 GB ms (est.) | 8 GB Super mode ms (est.) |
|---|---|---|---|---|---|---|---|---|---|
| default: 7 cameras, ground + height, box-scale TTC | scene | 0.44 | 0.51 | 0.47 | 0.53 | 0.48 | 737 | 65.5 | 44.8 |
| default: 7 cameras, ground + height, box-scale TTC | scene2 | 0.40 | 0.99 | 0.41 | 0.42 | 0.46 | 621 | 65.5 | 44.8 |
| 5 cameras (no front_left/right) | scene | 0.31 | 0.43 | 0.34 | 0.53 | 0.40 | 527 | 47.4 | 32.7 |
| 5 cameras (no front_left/right) | scene2 | 0.28 | 0.78 | 0.29 | 0.42 | 0.39 | 444 | 47.4 | 32.7 |
| 4 cameras (front, sides, rear_right) | scene | 0.31 | 0.41 | 0.34 | 0.27 | 0.31 | 421 | 38.3 | 26.5 |
| 4 cameras (front, sides, rear_right) | scene2 | 0.29 | 0.76 | 0.29 | 0.24 | 0.30 | 354 | 38.3 | 26.5 |

Depth Anything V2 Small (2 cameras per frame, scaled to metres with a per-camera ground-plane fit) did not help: recall and precision moved by less than 0.01 and range error got slightly worse at 20 to 50 m. Per detection it was about as good as the ground cue for vehicles inside 20 m, much worse beyond 30 m, and useless for pedestrians (the middle of a thin box is mostly background). It would cost about 34 ms per frame on the Orin NX 8 GB (28 ms on the 16 GB module scaled by clock), half the whole budget, so it is off by default (run.py --depth turns it on).

Tracking costs some precision (0.62 against 0.67 untracked, from coasted and low-score tracks) and buys 5 points of recall, an order of magnitude fewer ID switches, and the velocities the threat rule needs: untracked detections have no velocity, so the threat rule sees every car as stationary and warns 8 frames early with 8 false warn frames.

Box-scale TTC changes nothing outside the threat columns; it is what moves the scene2 first warning from 86 to 79.

Cameras: dropping front_left and front_right (5 cameras) cuts front-sector recall from 0.44 to 0.31 (scene) and 0.40 to 0.29 (scene2) and side-sector recall too, because those cameras cover the 45 degree corners. Dropping rear_left as well (4 cameras) halves rear recall. The scene2 warning is unchanged because the lead car is in front_center in every subset. Each camera costs about 8.4 ms of detector time on the Orin NX 8 GB, so 5 cameras fit in about 47 ms and 7 cameras in about 66 ms.

## Timing per 7-camera frame (ms)

| Stage | M4 measured, scene (MPS FP32) | M4 measured, scene2 | Orin NX 8 GB estimate (TensorRT INT8/FP16) | Orin NX 8 GB Super mode estimate |
|---|---|---|---|---|
| decode resize | 65.5 | 25.6 | 4.0 | 4.0 |
| det forward | 626.4 | 571.9 | 58.8 | 38.3 |
| det postprocess | 29.9 | 15.9 | 0.6 | 0.4 |
| lift | 2.0 | 1.3 | 0.5 | 0.5 |
| merge track | 13.2 | 6.2 | 1.5 | 1.5 |
| threat | 0.1 | 0.1 | 0.1 | 0.1 |
| total | 737.1 | 621.0 | 65.5 | 44.8 |

The M4 numbers are medians over 150 frames, PyTorch on MPS in FP32, on a machine shared with other work (plus or minus 20 %, and decode/resize on scene was slowed by other load). They show the pipeline runs at about 0.6 to 0.75 s per frame in the sim; they say nothing about real time.

The Orin NX column is an estimate for the product module, the Jetson Orin NX 8 GB (70 TOPS sparse INT8, GPU 765 MHz), with TensorRT and a mixed INT8/FP16 detector. research.md derived its numbers for the 16 GB module (918 MHz); here the GPU stages are scaled by 918/765 = 1.2, which assumes they are clock-bound (memory bandwidth is the same 102.4 GB/s on both, so this leans pessimistic). The Super mode column is the same module on JetPack 6.2 with the GPU at 1173 MHz. CPU stages (lift, merge, tracking, threat) are assumptions, not measurements, and the 8 GB module has 6 CPU cores instead of 8. With 7 cameras at 10 Hz the detector alone is about 59 ms of the 100 ms budget (38 ms in Super mode); there is room for the tracker and the rest of the product, but not for dense depth on all cameras. research.md itself still quotes the 16 GB figures.

## What is weak

- Recall is low overall (46 to 48 % strict, 56 to 59 % at 10 % of range) and drops fast with range: 74 to 92 % inside 10 m, 59 to 65 % at 10 to 20 m, 26 to 52 % at 20 to 30 m, about 31 % at 30 to 50 m. Part of the far misses is the 2 m threshold against 1.6 to 2.3 m median range error; part is small and occluded objects in long rows of parked cars, which the GT counts as visible because visibility here is not occlusion-aware.
- Pedestrians: 14 to 22 % recall strict, 31 to 34 % at 10 % of range. Most missed pedestrians are either undetected (behind parked cars, in groups) or placed more than 1 m off. The ground cue for people on a kerb or a raised plaza reads long; a fixed 0.12 m kerb lift and a weaker weight help on scene but scene2 still has +1 to +3 m errors at 10 to 30 m.
- Cyclists are nearly never right (3 % recall on scene): the bicycle plus rider merge works in 2D, but few rider boxes survive (the rider and bike are often detected with low scores or not together), and those that do are often more than 1 m off. This was not investigated further.
- Trucks: precision 25 to 28 %. D-FINE labels some vans and SUVs as truck, which AV2 probably labels as cars, so they miss in the per-class match (class-agnostic matching does not have this problem). Box vans get a 3 m height prior that is wrong for them. The one bus on scene is never matched as a bus; it was not looked at in detail.
- Range at 20 to 50 m: the ground cue assumes a flat road at the ego car's plane. Pittsburgh streets change grade, which shows as -0.5 to -0.75 m bias on scene at 20 to 50 m and as scatter on scene2. Nothing estimates road grade or vehicle pitch.
- The ego frame's origin is at rear-axle height, not on the road. The road plane is taken as z = -0.33 m (a fixed vehicle constant, read off the GT box bottoms, which sit at -0.30 to -0.35 m at every range in both logs). Using z = 0 made every ground range about 20 % short. On a real install this would be measured once per car.
- Velocity error is about 0.6 to 1.0 m/s median for both moving and parked objects. Parked cars can still get a velocity heading and show rotated boxes for a few frames.
- ID switches: 149 on scene and 45 on scene2 over 150 frames, mostly far objects and pedestrians in groups.
- Precision counts every unlabelled real object off the drivable area as don't-care, but unlabelled cars on the map (driveways at the kerb) still count as FP, so precision is a lower bound.
- The box-scale TTC parameters (0.4 s window, 0.8 m setback, 35 m limit) and the detector threshold (0.55, swept from 0.35) were tuned on these two logs, and the warning result rests on one braking event. It needs more events before it means much.
- Threat hysteresis costs one frame on every new warning and holds warnings one frame after they should end (frames 89 to 90 on scene2).

## Method

Detection: D-FINE-S (Objects365 then COCO, Apache-2.0) at 640x640 on all 7 cameras in one batch. COCO car, truck and bus keep their class, person becomes pedestrian, and a bicycle or motorcycle box with a person box over it becomes one cyclist or motorcycle box (the person is dropped; parked bikes are dropped). Boxes at or above 0.25 are kept; tracks start only from boxes at or above 0.55 and lower ones can only extend existing tracks (ByteTrack style). Boxes touching the bottom edge whose top is in the lowest quarter of the image are the ego car's own bonnet or rear quarter and are dropped. Same-camera boxes with IoU above 0.5 and the same class group are one object with two labels; only the higher score is kept.

Lifting: per box, the ray through the bottom-centre pixel. Cue 1 intersects it with the road plane z = -0.33 m (pedestrians: 0.12 m higher for the kerb). Cue 2 is the class height prior (car 1.55, truck 3.0, bus 3.2, pedestrian and rider 1.7 m) over the box pixel height times fy. Each cue becomes a distance to the object centre with its own offset (the ground cue sees the tyre contact line, about 0.9 m inside the bumper for a car; the height cue sees the near face), and they are combined by inverse variance. The ground cue's sigma grows with range squared (4 px of box-bottom error); the height cue's is 12 % of range. A cut-off bottom edge drops the ground cue and a cut-off top edge drops the height cue. Size comes from class priors, z is half the height above the road plane, and yaw comes from the track velocity once a vehicle moves faster than 2.5 m/s with a settled velocity; otherwise yaw follows the ego heading.

Merge: greedy clustering in the ego frame, vehicles as one group (radius 2.5 m or 12 % of range) and people and riders as others (1.5 m), weighted by each detection's range sigma. Two different boxes from the same camera never merge.

Tracking: constant-velocity Kalman filter per track in an odometry frame integrated from the frame's ego speed and yaw rate, so the state velocity is ground-relative like the GT. Association is Hungarian on Mahalanobis distance using each detection's anisotropic noise (large along the viewing ray, small across it). Tracks are confirmed after 2 hits, reported while missed for up to 2 frames, and deleted after 4 to 6 misses.

Threat: the GT rule (x > 0, |y| < 1.5 m, TTC from closing speed, below 2.7 s warn, below 4 s caution), with box-scale closing speed for in-lane objects (see Threat above), plus a rule that a pedestrian or rider within 15 m whose lateral motion brings it into the lane within 2 s is at least caution, plus 2-frame hysteresis.

Scoring: Hungarian matching per frame in BEV; ID switches are counted when a GT object's matched track id changes between matched frames. Range error uses a looser match, max(3 m, 25 % of range). Reproduce with `python run.py ../data/scene --cache DIR`, the same for scene2, then `python evaluate.py --ablate --cache DIR`.
