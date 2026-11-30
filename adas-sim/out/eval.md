# Perception pipeline evaluation

Two Argoverse 2 logs from Pittsburgh (scene: 150 frames on a shopping street at about 9 m/s; scene2: 150 frames pulling away from a stop and then braking behind a slowing car), 7 ring cameras at 10 Hz. All numbers are on the corrected frames: the first conversion undistorted images that AV2 had already rectified, and both scenes were regenerated before this run (the 2D detections were recomputed on the new frames).

The pipeline reads only the camera calibration and images from scene_gt.json. It runs D-FINE-S on all 7 cameras, lifts each box to the ground with the camera geometry and a class height prior, merges duplicates across cameras, tracks in a ground-fixed frame and applies the GT threat rule. GT is used only here. A GT object counts when it is a car, truck, bus, pedestrian, cyclist or motorcycle, within 50 m, and its centre projects into at least one camera. Visibility is not occlusion-aware, so GT hidden behind a parked car or a bus still counts as a miss.

Precision is reported two ways. AV2 only labels objects on or near the drivable area, so cars in parking lots and the gas-station forecourt in scene have no GT. Using the log's own drivable-area map, unmatched predictions more than 3 m off it are counted separately ("off map"); "Precision" excludes them and "Precision incl. off map" does not. Matching is per frame on BEV centre distance: 2 m for vehicles and 1 m for pedestrians and riders, and separately 10 % of range (1 m floor). Lifting is judged by range error on a looser match.

Headline: cars are found at 58 to 62 % recall and 66 to 69 % precision at the strict threshold, range error is 0.3 to 0.7 m inside 20 m and 1.4 to 2.3 m at 30 to 50 m, and the scene2 braking event warns at frame 79 against GT 77 (0.2 s late, one frame of it is the hysteresis) with 10 of 12 warn frames hit and no false warns on scene. Duplicate boxes on one object, the most visible fault in the viewer, are down from 6.5 % and 4.7 % of GT objects to 3.8 % and 2.6 % (see Duplicates and out/iterations.md). Pedestrians are the weak class (14 to 22 % recall). Four 62 degree cameras reach 0.36 to 0.41 recall against 0.45 to 0.48 for seven (see Four cameras).

## Detection (class-agnostic)

| Scene | Threshold | TP | FP (on map) | FP off map | FN | Precision | Precision incl. off map | Recall |
|---|---|---|---|---|---|---|---|---|
| scene | 2 m veh / 1 m ped | 2578 | 1394 | 832 | 2807 | 0.65 | 0.54 | 0.48 |
| scene | 10 % of range | 3151 | 870 | 783 | 2234 | 0.78 | 0.66 | 0.58 |
| scene2 | 2 m veh / 1 m ped | 1735 | 853 | 611 | 2099 | 0.67 | 0.54 | 0.45 |
| scene2 | 10 % of range | 2127 | 697 | 365 | 1707 | 0.75 | 0.67 | 0.56 |

## Per class (class must match)

| Scene | Class | Precision (fixed) | Recall (fixed) | Precision (10 %) | Recall (10 %) |
|---|---|---|---|---|---|
| scene | car | 0.66 | 0.62 | 0.79 | 0.73 |
| scene | truck | 0.28 | 0.52 | 0.35 | 0.67 |
| scene | bus | n/a | 0.00 | n/a | 0.00 |
| scene | pedestrian | 0.61 | 0.22 | 0.77 | 0.31 |
| scene | cyclist | 0.15 | 0.03 | 0.40 | 0.12 |
| scene2 | car | 0.69 | 0.57 | 0.77 | 0.64 |
| scene2 | truck | 0.27 | 0.49 | 0.22 | 0.41 |
| scene2 | bus | 0.00 | n/a | 0.00 | n/a |
| scene2 | pedestrian | 0.70 | 0.14 | 0.89 | 0.34 |
| scene2 | cyclist | 0.00 | n/a | 0.00 | n/a |

## Range error by range bin

Matched class-agnostic within max(3 m, 25 % of range). Signed = predicted minus GT range (negative = we place objects too close). Recall uses the fixed threshold.

| Scene | Bin (m) | n | Median abs error (m) | Median signed (m) | Recall |
|---|---|---|---|---|---|
| scene | 0-10 | 459 | 0.30 | 0.08 | 0.71 |
| scene | 10-20 | 1071 | 0.50 | 0.02 | 0.65 |
| scene | 20-30 | 893 | 1.02 | -0.67 | 0.51 |
| scene | 30-50 | 1475 | 1.44 | -0.58 | 0.32 |
| scene2 | 0-10 | 548 | 0.32 | 0.10 | 0.91 |
| scene2 | 10-20 | 708 | 0.73 | 0.37 | 0.59 |
| scene2 | 20-30 | 835 | 1.65 | 0.45 | 0.26 |
| scene2 | 30-50 | 785 | 2.32 | 0.13 | 0.29 |

## Tracking and velocity

| Scene | ID switches | GT tracks matched at least once | Velocity error, moving GT (m/s) | Velocity error, static GT (m/s) |
|---|---|---|---|---|
| scene | 102 | 73 | 0.84 | 0.75 |
| scene2 | 39 | 29 | 1.00 | 0.54 |

## Duplicates

The viewer used to show two boxes for one car fairly often. Two measures: the duplicate rate is the share of counted GT objects that have 2 or more predictions of their group assigned to them (each prediction goes to its nearest GT within max(2.5 m, 12 % of range) for vehicles, 1.2 m for people and riders); overlap pairs are same-group predictions whose rotated BEV footprints overlap (IoU above 0.1) or, for vehicles, whose centres are closer than 0.6 of a body length. Each output object now carries its provenance (`cams`: cameras of its last measurement, `coast`: frames since then), which gives the cause: tracker (one of the two is coasting), same camera (both measured this frame by one camera in separate boxes), or cross-camera. The full diagnosis and every iteration are in out/iterations.md.

| Scene | Dup rate (all) | Vehicles | People and riders | Duplicated GT | Overlap pairs per frame | Cross-camera | Same camera (two boxes) | Same camera, label pair | Tracker |
|---|---|---|---|---|---|---|---|---|---|
| scene | 3.8 % | 5.2 % | 1.6 % | 204 of 5385 | 1.55 | 9 | 114 | 30 | 51 |
| scene2 | 2.6 % | 3.8 % | 0.2 % | 100 of 3834 | 0.78 | 3 | 72 | 17 | 8 |

Before the fixes the rates were 6.5 % (vehicles 9.6 %) on scene and 4.7 % (6.8 %) on scene2, with 3.6 and 1.8 overlap pairs per frame; ablation row "first-version merge and tracker" reproduces them. The real duplicates came from two places. Tracker: a parked car beside the ego car is seen truncated by the side and corner cameras, its measurement jumps at each camera handover, a new track is born, and the old one kept being drawn while it coasted. Cross-camera: a car right beside the ego car is cut by the edges of two cameras, each lifted the centre of the part it saw, and the two landed about 2.5 m apart, outside the fixed merge radius. Fixes: a side-cut vehicle box now places the centre half a body length from its visible end (when the camera sees the vehicle's side; seen end-on, the cut removes width and only adds lateral variance), the cross-camera merge gates on both detections' covariances plus a calibrated per-camera range bias, capped at max(body length, 12 % of range), a coasting track is not drawn when it overlaps a track updated this frame, and two tracks that overlap for 3 frames become one unless one camera measured them in separate boxes. Most of what still counts is the same-camera category, which image crops showed is mostly two different cars in a queue or a parked row at 25 to 45 m placed close together by the range error, not two boxes on one car. Remaining real duplicates: a truck longer than the 7.5 m prior seen by two cameras shows as two boxes end to end, and rare near-car detector double boxes (whole car plus its rear half in one camera).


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

| Variant | Scene | P | R | P (10 %) | R (10 %) | Range MAE 10-20 | 20-30 | 30-50 | ID switches | Dup rate | Overlap pairs per frame | First warn | Warn frames hit | False warn frames |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| default: 7 cameras, ground + height, box-scale TTC | scene | 0.65 | 0.48 | 0.78 | 0.58 | 0.50 | 1.02 | 1.44 | 102 | 3.8 % | 1.55 | n/a | 0 | 0 |
| default: 7 cameras, ground + height, box-scale TTC | scene2 | 0.67 | 0.45 | 0.75 | 0.56 | 0.73 | 1.65 | 2.32 | 39 | 2.6 % | 0.78 | 79 | 10 | 2 |
| first-version merge and tracker (before duplicate fixes) | scene | 0.62 | 0.48 | 0.74 | 0.58 | 0.52 | 0.94 | 1.57 | 149 | 6.5 % | 3.57 | n/a | 0 | 0 |
| first-version merge and tracker (before duplicate fixes) | scene2 | 0.63 | 0.46 | 0.71 | 0.56 | 0.76 | 1.61 | 2.33 | 45 | 4.7 % | 1.79 | 79 | 10 | 2 |
| + depth cue (DA-V2-S) | scene | 0.65 | 0.48 | 0.79 | 0.59 | 0.51 | 1.11 | 1.53 | 107 | 3.8 % | 1.69 | n/a | 0 | 0 |
| + depth cue (DA-V2-S) | scene2 | 0.66 | 0.45 | 0.74 | 0.55 | 0.74 | 1.62 | 2.32 | 40 | 2.8 % | 0.84 | 79 | 10 | 2 |
| Kalman-only TTC (no box-scale) | scene | 0.65 | 0.48 | 0.78 | 0.58 | 0.50 | 1.02 | 1.44 | 102 | 3.8 % | 1.55 | n/a | 0 | 0 |
| Kalman-only TTC (no box-scale) | scene2 | 0.67 | 0.45 | 0.75 | 0.56 | 0.73 | 1.65 | 2.32 | 39 | 2.6 % | 0.78 | 86 | 3 | 0 |
| no tracking (merged detections) | scene | 0.68 | 0.43 | 0.81 | 0.51 | 0.54 | 1.10 | 1.52 | 1730 | 2.7 % | 1.19 | n/a | 0 | 0 |
| no tracking (merged detections) | scene2 | 0.70 | 0.43 | 0.78 | 0.52 | 0.77 | 1.67 | 2.49 | 938 | 2.2 % | 0.67 | 69 | 11 | 8 |
| 5 cameras (no front_left/right) | scene | 0.62 | 0.40 | 0.75 | 0.48 | 0.66 | 1.12 | 1.51 | 95 | 3.6 % | 1.49 | n/a | 0 | 0 |
| 5 cameras (no front_left/right) | scene2 | 0.63 | 0.39 | 0.73 | 0.47 | 0.82 | 1.67 | 2.31 | 35 | 2.4 % | 0.73 | 79 | 10 | 2 |
| 4 cameras (front, sides, rear_right) | scene | 0.61 | 0.31 | 0.74 | 0.38 | 0.65 | 1.34 | 1.55 | 82 | 2.9 % | 1.09 | n/a | 0 | 0 |
| 4 cameras (front, sides, rear_right) | scene2 | 0.68 | 0.30 | 0.74 | 0.36 | 0.82 | 1.80 | 2.26 | 25 | 0.8 % | 0.34 | 79 | 10 | 2 |
| best 4 cameras (front_center, front_left, rear_left, rear_right) | scene | 0.68 | 0.36 | 0.82 | 0.44 | 0.52 | 0.90 | 1.39 | 67 | 2.1 % | 0.81 | n/a | 0 | 0 |
| best 4 cameras (front_center, front_left, rear_left, rear_right) | scene2 | 0.65 | 0.41 | 0.74 | 0.49 | 0.76 | 1.79 | 2.32 | 34 | 2.7 % | 0.67 | 79 | 10 | 2 |

Camera count: recall by bearing sector (fixed threshold) against GT visible in any of the 7 cameras, and time per frame.

| Variant | Scene | Front | Left | Right | Rear | Overall R | M4 ms | Orin NX 8 GB ms (est.) | 8 GB Super mode ms (est.) |
|---|---|---|---|---|---|---|---|---|---|
| default: 7 cameras, ground + height, box-scale TTC | scene | 0.44 | 0.49 | 0.48 | 0.52 | 0.48 | 771 | 65.5 | 44.8 |
| default: 7 cameras, ground + height, box-scale TTC | scene2 | 0.40 | 0.99 | 0.40 | 0.41 | 0.45 | 634 | 65.5 | 44.8 |
| 5 cameras (no front_left/right) | scene | 0.30 | 0.43 | 0.34 | 0.53 | 0.40 | 559 | 47.4 | 32.7 |
| 5 cameras (no front_left/right) | scene2 | 0.29 | 0.77 | 0.27 | 0.41 | 0.39 | 460 | 47.4 | 32.7 |
| 4 cameras (front, sides, rear_right) | scene | 0.30 | 0.41 | 0.34 | 0.28 | 0.31 | 440 | 38.3 | 26.5 |
| 4 cameras (front, sides, rear_right) | scene2 | 0.29 | 0.76 | 0.27 | 0.24 | 0.30 | 359 | 38.3 | 26.5 |
| best 4 cameras (front_center, front_left, rear_left, rear_right) | scene | 0.35 | 0.35 | 0.08 | 0.50 | 0.36 | 421 | 38.3 | 26.5 |
| best 4 cameras (front_center, front_left, rear_left, rear_right) | scene2 | 0.34 | 0.93 | 0.12 | 0.40 | 0.41 | 357 | 38.3 | 26.5 |

The duplicate fixes (default against "first-version merge and tracker") halve the duplicate rate (6.5 to 3.8 % on scene, 4.7 to 2.6 % on scene2) and the overlapping box pairs (3.6 to 1.6 and 1.8 to 0.8 per frame), raise precision by 3 to 4 points and cut ID switches from 149 to 102 and 45 to 39, for 0.4 and 0.7 points of recall. The 20 to 30 m range error on scene reads 1.02 m against 0.94 m, but on the same GT/frames (where the first version had a single candidate box) it is 0.69 against 0.68 m: with duplicates present the scorer could pick whichever of two boxes was closer. The near-range error on scene2 is a real 7 cm worse (0.28 against 0.21 m), from placing truncated cars beside the ego car with the 4.4 m car length prior. See out/iterations.md.

Depth Anything V2 Small (2 cameras per frame, scaled to metres with a per-camera ground-plane fit) still does not help: recall and precision move by less than 0.01 and range error is worse at 20 to 50 m. Per detection it was about as good as the ground cue for vehicles inside 20 m, much worse beyond 30 m, and useless for pedestrians (the middle of a thin box is mostly background). It would cost about 34 ms per frame on the Orin NX 8 GB, half the whole budget, so it is off by default (run.py --depth turns it on).

Tracking costs some precision (0.65 against 0.68 untracked) and buys 5 points of recall, an order of magnitude fewer ID switches, and the velocities the threat rule needs: untracked detections have no velocity, so the threat rule sees every car as stationary and warns 8 frames early with 8 false warn frames.

Box-scale TTC changes nothing outside the threat columns; it is what moves the scene2 first warning from 86 to 79.

Cameras: dropping front_left and front_right (5 cameras) cuts front-sector recall from 0.44 to 0.30 (scene) and 0.40 to 0.29 (scene2) and side-sector recall too, because those cameras cover the 45 degree corners. The four-camera layouts are covered in "Four cameras" below. Each camera costs about 8.4 ms of detector time on the Orin NX 8 GB, so 5 cameras fit in about 47 ms and 7 cameras in about 66 ms.

## Four cameras

Every 4-camera subset of the 7 AV2 ring cameras (35), every 5-camera subset (21) and the full ring were run through the final pipeline from the cached detections and scored against GT visible in ANY of the 7 cameras, so a gap in coverage shows up as lost recall. Sector recall (front within 45 degrees of straight ahead, rear beyond 135, left and right between) is the mean of the two logs. Ranked by mean overall recall, with layouts that lose the scene2 braking warning (first warn later than frame 79) or add false warns on scene listed last. Orin NX 8 GB time scales the detector, decode and postprocess stages per camera (about 8.4 ms per camera, 5.5 ms in Super mode); the CPU stages are assumptions, as in the timing section. Generated by `evaluate.py --four-cams` into out/four_cameras.json.

| Rank | Cameras | R scene | R scene2 | Front | Left | Right | Rear | Dup rate (mean) | scene2 first warn, hits, false | scene false warns | Orin NX 8 GB ms | Super mode ms |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | front_center, front_left, rear_left, rear_right | 0.36 | 0.41 | 0.34 | 0.64 | 0.10 | 0.45 | 2.4 % | 79, 10, 2 | 0 | 38.3 | 26.5 |
| 2 | front_center, front_right, rear_left, rear_right | 0.38 | 0.37 | 0.37 | 0.23 | 0.30 | 0.45 | 2.4 % | 79, 10, 2 | 0 | 38.3 | 26.5 |
| 3 | front_center, front_left, front_right, rear_left | 0.37 | 0.38 | 0.42 | 0.64 | 0.22 | 0.31 | 2.2 % | 79, 10, 2 | 0 | 38.3 | 26.5 |
| 4 | front_center, side_left, rear_left, rear_right | 0.35 | 0.37 | 0.29 | 0.60 | 0.10 | 0.46 | 2.5 % | 79, 10, 2 | 0 | 38.3 | 26.5 |
| 5 | front_center, side_right, rear_left, rear_right | 0.36 | 0.35 | 0.29 | 0.23 | 0.31 | 0.46 | 2.7 % | 79, 10, 2 | 0 | 38.3 | 26.5 |
| 6 | front_center, front_left, side_right, rear_left | 0.34 | 0.36 | 0.35 | 0.64 | 0.30 | 0.32 | 2.4 % | 79, 10, 2 | 0 | 38.3 | 26.5 |
| 7 | front_center, front_right, side_left, rear_left | 0.36 | 0.34 | 0.37 | 0.60 | 0.22 | 0.32 | 2.3 % | 79, 10, 2 | 0 | 38.3 | 26.5 |
| 8 | front_center, front_right, side_right, rear_left | 0.35 | 0.32 | 0.37 | 0.23 | 0.43 | 0.31 | 2.4 % | 79, 10, 2 | 0 | 38.3 | 26.5 |
| 9 | front_center, side_left, side_right, rear_left | 0.34 | 0.33 | 0.30 | 0.60 | 0.30 | 0.32 | 2.5 % | 79, 10, 2 | 0 | 38.3 | 26.5 |
| 10 | front_center, front_right, side_left, rear_right | 0.33 | 0.33 | 0.37 | 0.58 | 0.30 | 0.25 | 1.6 % | 79, 10, 2 | 0 | 38.3 | 26.5 |
| 11 | front_center, front_left, side_left, rear_left | 0.31 | 0.35 | 0.34 | 0.74 | 0.00 | 0.31 | 2.2 % | 79, 10, 2 | 0 | 38.3 | 26.5 |
| 12 | front_center, front_left, front_right, rear_right | 0.33 | 0.33 | 0.42 | 0.40 | 0.30 | 0.24 | 1.3 % | 79, 10, 2 | 0 | 38.3 | 26.5 |
| 13 | front_center, front_left, side_left, rear_right | 0.29 | 0.33 | 0.34 | 0.72 | 0.10 | 0.25 | 1.5 % | 79, 10, 2 | 0 | 38.3 | 26.5 |
| 14 | front_center, side_left, side_right, rear_right | 0.31 | 0.30 | 0.30 | 0.58 | 0.31 | 0.26 | 1.8 % | 79, 10, 2 | 0 | 38.3 | 26.5 |
| 15 | front_center, front_left, side_right, rear_right | 0.30 | 0.31 | 0.35 | 0.40 | 0.31 | 0.25 | 1.5 % | 79, 10, 2 | 0 | 38.3 | 26.5 |
| 16 | front_center, front_right, side_right, rear_right | 0.32 | 0.27 | 0.37 | 0.00 | 0.44 | 0.25 | 1.5 % | 79, 10, 2 | 0 | 38.3 | 26.5 |
| 17 | front_center, front_left, front_right, side_left | 0.27 | 0.25 | 0.42 | 0.72 | 0.22 | 0.01 | 1.4 % | 79, 10, 2 | 0 | 38.3 | 26.5 |
| 18 | front_center, front_right, side_left, side_right | 0.28 | 0.22 | 0.37 | 0.58 | 0.43 | 0.01 | 1.7 % | 79, 10, 2 | 0 | 38.3 | 26.5 |
| 19 | front_center, front_left, front_right, side_right | 0.27 | 0.22 | 0.42 | 0.40 | 0.43 | 0.00 | 1.4 % | 79, 10, 2 | 0 | 38.3 | 26.5 |
| 20 | front_center, front_left, side_left, side_right | 0.24 | 0.23 | 0.35 | 0.72 | 0.30 | 0.01 | 1.7 % | 79, 10, 2 | 0 | 38.3 | 26.5 |
| 21 | front_left, front_right, rear_left, rear_right | 0.37 | 0.36 | 0.24 | 0.64 | 0.30 | 0.45 | 1.9 % | n/a, 0, 0 | 0 | 38.3 | 26.5 |
| 22 | front_left, front_right, side_right, rear_left | 0.34 | 0.31 | 0.24 | 0.64 | 0.43 | 0.32 | 1.8 % | n/a, 0, 0 | 0 | 38.3 | 26.5 |
| 23 | front_left, side_right, rear_left, rear_right | 0.33 | 0.32 | 0.12 | 0.64 | 0.31 | 0.46 | 2.1 % | n/a, 0, 0 | 0 | 38.3 | 26.5 |
| 24 | front_right, side_left, rear_left, rear_right | 0.32 | 0.32 | 0.13 | 0.60 | 0.30 | 0.45 | 2.1 % | n/a, 0, 0 | 0 | 38.3 | 26.5 |
| 25 | front_left, front_right, side_left, rear_left | 0.32 | 0.31 | 0.24 | 0.74 | 0.22 | 0.31 | 1.7 % | n/a, 0, 0 | 0 | 38.3 | 26.5 |
| 26 | front_left, side_left, rear_left, rear_right | 0.29 | 0.32 | 0.12 | 0.74 | 0.10 | 0.45 | 1.9 % | n/a, 0, 0 | 0 | 38.3 | 26.5 |
| 27 | front_right, side_right, rear_left, rear_right | 0.31 | 0.29 | 0.13 | 0.23 | 0.44 | 0.46 | 2.2 % | n/a, 0, 0 | 0 | 38.3 | 26.5 |
| 28 | front_left, front_right, side_left, rear_right | 0.30 | 0.29 | 0.24 | 0.72 | 0.30 | 0.25 | 1.0 % | n/a, 0, 0 | 0 | 38.3 | 26.5 |
| 29 | front_left, front_right, side_right, rear_right | 0.30 | 0.26 | 0.24 | 0.40 | 0.44 | 0.25 | 0.9 % | n/a, 0, 0 | 0 | 38.3 | 26.5 |
| 30 | front_right, side_left, side_right, rear_left | 0.29 | 0.26 | 0.13 | 0.60 | 0.43 | 0.32 | 2.1 % | n/a, 0, 0 | 0 | 38.3 | 26.5 |
| 31 | side_left, side_right, rear_left, rear_right | 0.27 | 0.28 | 0.00 | 0.60 | 0.31 | 0.46 | 2.4 % | n/a, 0, 0 | 0 | 38.3 | 26.5 |
| 32 | front_left, side_left, side_right, rear_left | 0.28 | 0.27 | 0.12 | 0.74 | 0.30 | 0.32 | 1.9 % | n/a, 0, 0 | 0 | 38.3 | 26.5 |
| 33 | front_right, side_left, side_right, rear_right | 0.27 | 0.24 | 0.13 | 0.59 | 0.44 | 0.26 | 1.4 % | n/a, 0, 0 | 0 | 38.3 | 26.5 |
| 34 | front_left, side_left, side_right, rear_right | 0.25 | 0.25 | 0.12 | 0.72 | 0.31 | 0.26 | 1.2 % | n/a, 0, 0 | 0 | 38.3 | 26.5 |
| 35 | front_left, front_right, side_left, side_right | 0.24 | 0.18 | 0.24 | 0.72 | 0.43 | 0.01 | 1.1 % | n/a, 0, 0 | 0 | 38.3 | 26.5 |

Five and seven cameras for comparison (best three five-camera subsets and the full ring), same scoring:

| Rank | Cameras | R scene | R scene2 | Front | Left | Right | Rear | Dup rate (mean) | scene2 first warn, hits, false | scene false warns | Orin NX 8 GB ms | Super mode ms |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 5-1 | front_center, front_left, front_right, rear_left, rear_right | 0.43 | 0.44 | 0.42 | 0.64 | 0.30 | 0.45 | 2.6 % | 79, 10, 2 | 0 | 47.4 | 32.7 |
| 5-2 | front_center, front_right, side_left, rear_left, rear_right | 0.42 | 0.41 | 0.37 | 0.60 | 0.30 | 0.45 | 2.7 % | 79, 10, 2 | 0 | 47.4 | 32.7 |
| 5-3 | front_center, front_left, side_right, rear_left, rear_right | 0.41 | 0.42 | 0.35 | 0.64 | 0.31 | 0.46 | 2.9 % | 79, 10, 2 | 0 | 47.4 | 32.7 |
| 7 | front_center, front_left, front_right, side_left, side_right, rear_left, rear_right | 0.48 | 0.45 | 0.42 | 0.74 | 0.44 | 0.46 | 3.2 % | 79, 10, 2 | 0 | 65.5 | 44.8 |

Best 4: front_center, front_left, rear_left, rear_right, with recall 0.36 on scene and 0.41 on scene2 against 0.48 and 0.45 for all 7 cameras and 0.43 and 0.44 for the best 5 (all but the two side cameras). It keeps the scene2 warning (frame 79, 10 of 12 frames, the same 2 trailing frames) and runs in about 38 ms per frame on the Orin NX 8 GB (27 ms in Super mode) against 47 ms for 5 and 66 ms for 7. Its weakness is plain in the sector columns: right-sector recall is 0.10, because nothing looks right between front_center and rear_right. It ranks first partly because the left side of scene2 is a row of near parked cars that are easy to detect (0.93 left recall with this layout), so covering the left pays more on these logs than covering the right (the right sector has more GT on scene: 773 against 601 object-frames); the ranking itself is fitted to these two logs. The runner-up swaps front_left for front_right (0.38 and 0.37, left 0.23, right 0.30), and ranked by the mean of the four sector recalls instead, front_center, front_left, side_right, rear_left is best (0.40 mean sector recall, no sector below 0.30). For a product the symmetric question matters more than this ranking: with 62 degree lenses, any 4 cameras leave about 110 degrees of the circle uncovered. Every subset without front_center (15 of 35) loses the scene2 warning, since the lead car is only in front_center's view; front_center is in every useful layout. Duplicate rates are lower with fewer cameras (2 to 3 %) simply because there are fewer camera overlaps to reconcile.

AV2's ring cameras are about 62 degrees wide (front_center 47 degrees, portrait), stored here at 640 px (focal length about 527 px). A real 4-camera retrofit kit would use wide lenses, 120 degree rectilinear or 180 to 190 degree fisheye, to close those gaps. That trade is estimated below from geometry, not simulated: AV2 has no wide-lens imagery. A car is taken as reliably detectable when its 1.8 m width spans at least 20 px; for a rectilinear lens the image scale off axis grows as 1/cos^2 of the angle, for an equidistant fisheye it is uniform.

| Lens (4 cameras, 1920 px wide sensor) | Focal length (px) | Pixels per degree, average | Pixels per degree, centre | Car range at 20 px, full 1920 px (m) | Car range at 20 px, downscaled to 640 px (m) | Azimuth covered by 4 | Overlap per seam (deg) |
|---|---|---|---|---|---|---|---|
| 62 deg rectilinear | 1598 | 31.0 | 27.9 | 144 | 48 | 248 deg | 0 |
| 120 deg rectilinear | 554 | 16.0 | 9.7 | 50 | 17 | 360 deg | 30 |
| 190 deg equidistant fisheye | 579 | 10.1 | 10.1 | 52 | 17 | 360 deg | 100 |

Ceiling on vehicle recall from coverage and resolution alone: share of the 5917 counted GT vehicle-frames in both logs that fall inside some camera's field of view and within that camera's 20 px car range at their bearing.

| Layout | Vehicles coverable |
|---|---|
| AV2 ring, 7 cameras (62 deg, 640 px) | 99 % |
| AV2 best 4 (62 deg, 640 px) | 84 % |
| 4 x 120 deg rectilinear, 1920 px downscaled to 640 for the detector | 35 % |
| 4 x 120 deg rectilinear, full 1920 px (3 detector tiles per camera) | 100 % |
| 4 x 190 deg fisheye, 1920 px downscaled to 640 for the detector | 30 % |
| 4 x 190 deg fisheye, full 1920 px (3 detector tiles per camera) | 100 % |

What this says about a real wide 4-camera kit:

- Coverage: 4 x 120 degrees covers the full circle with 30 degrees of overlap at each seam, and 4 x 190 degrees with 100 degrees, so the corner and side blind spots of the 62 degree layouts disappear. The best 62 degree 4-camera AV2 layout can cover at most 84 % of the counted GT vehicle-frames even with a perfect detector (99 % for all 7); its measured recall of 0.36 to 0.41 is well below that because of detector misses, occlusion and placement error.
- Resolution: at the same 1920 px sensor width, a 120 degree rectilinear lens has 9.7 px per degree on axis against 27.9 for 62 degrees, so the 20 px car range on axis falls from about 144 m to about 50 m. A 190 degree fisheye is about the same (10.1 px per degree, about 52 m, uniform across the image). Off axis, the rectilinear 120 degree lens gains resolution (up to about 150 m near its edge) but its image is stretched and the detector sees distorted cars.
- The detector input decides it. This pipeline runs D-FINE-S at 640 x 640. Downscaling a 1920 px wide-lens frame to 640 px leaves a car detectable only to about 17 m on axis, so the wide 4-camera kit could cover just 30 to 35 % of the GT vehicles here, far below the narrow AV2 layouts at their native 640 px. Keeping the full 1920 px means about 3 detector tiles per camera: 12 detector passes, roughly 100 ms on the Orin NX 8 GB (66 ms in Super mode), which does not fit a 10 Hz budget on the 8 GB module outside Super mode. A middle option is about 1280 px (2 tiles per camera, 8 passes, about 67 ms or 44 ms in Super mode) with a car range near 33 m on axis.
- So four wide cameras buy full coverage near the car (blind spots, cross traffic, parking, the 0 to 20 m zone where most of the threats in these logs are) and lose most of the 30 to 50 m range that the 62 degree cameras give in their own directions. For the forward-collision warning the v1 design keeps a narrow forward camera, and that is what the scene2 warning depends on here; a wide 4-camera ring would complement it rather than replace it. Fisheye images would also need a detector trained or fine-tuned on fisheye data, or undistortion into virtual pinhole views, neither of which this simulation tests.

## Timing per 7-camera frame (ms)

| Stage | M4 measured, scene (MPS FP32) | M4 measured, scene2 | Orin NX 8 GB estimate (TensorRT INT8/FP16) | Orin NX 8 GB Super mode estimate |
|---|---|---|---|---|
| decode resize | 65.5 | 25.6 | 4.0 | 4.0 |
| det forward | 626.4 | 571.9 | 58.8 | 38.3 |
| det postprocess | 29.9 | 15.9 | 0.6 | 0.4 |
| lift | 3.0 | 2.0 | 0.5 | 0.5 |
| merge track | 45.1 | 19.8 | 1.5 | 1.5 |
| threat | 0.1 | 0.1 | 0.1 | 0.1 |
| total | 770.0 | 635.3 | 65.5 | 44.8 |

The M4 numbers are medians over 150 frames, PyTorch on MPS in FP32, on a machine shared with other work (plus or minus 20 %, and decode/resize on scene was slowed by other load). They show the pipeline runs at about 0.6 to 0.75 s per frame in the sim; they say nothing about real time.

The Orin NX column is an estimate for the product module, the Jetson Orin NX 8 GB (70 TOPS sparse INT8, GPU 765 MHz), with TensorRT and a mixed INT8/FP16 detector. research.md derived its numbers for the 16 GB module (918 MHz); here the GPU stages are scaled by 918/765 = 1.2, which assumes they are clock-bound (memory bandwidth is the same 102.4 GB/s on both, so this leans pessimistic). The Super mode column is the same module on JetPack 6.2 with the GPU at 1173 MHz. CPU stages (lift, merge, tracking, threat) are assumptions, not measurements, and the 8 GB module has 6 CPU cores instead of 8. With 7 cameras at 10 Hz the detector alone is about 59 ms of the 100 ms budget (38 ms in Super mode); there is room for the tracker and the rest of the product, but not for dense depth on all cameras. research.md itself still quotes the 16 GB figures.

## What is weak

- Recall is low overall (45 to 48 % strict, 56 to 59 % at 10 % of range) and drops fast with range: 71 to 91 % inside 10 m, 60 to 65 % at 10 to 20 m, 26 to 51 % at 20 to 30 m, about 29 to 32 % at 30 to 50 m. Part of the far misses is the 2 m threshold against 1.6 to 2.3 m median range error; part is small and occluded objects in long rows of parked cars, which the GT counts as visible because visibility here is not occlusion-aware.
- Pedestrians: 14 to 22 % recall strict, 31 to 34 % at 10 % of range. Most missed pedestrians are either undetected (behind parked cars, in groups) or placed more than 1 m off. The ground cue for people on a kerb or a raised plaza reads long; a fixed 0.12 m kerb lift and a weaker weight help on scene but scene2 still has +1 to +3 m errors at 10 to 30 m.
- Cyclists are nearly never right (3 % recall on scene): the bicycle plus rider merge works in 2D, but few rider boxes survive (the rider and bike are often detected with low scores or not together), and those that do are often more than 1 m off. This was not investigated further.
- Trucks: precision 25 to 28 %. D-FINE labels some vans and SUVs as truck, which AV2 probably labels as cars, so they miss in the per-class match (class-agnostic matching does not have this problem). Box vans get a 3 m height prior that is wrong for them. The one bus on scene is never matched as a bus; it was not looked at in detail.
- Range at 20 to 50 m: the ground cue assumes a flat road at the ego car's plane. Pittsburgh streets change grade, which shows as -0.6 to -0.7 m bias on scene at 20 to 50 m and as scatter on scene2. Nothing estimates road grade or vehicle pitch. The same range error makes two cars in a queue or a parked row at 25 to 45 m land close together, which is most of what the duplicate metric still counts.
- Remaining duplicates: a truck longer than its 7.5 m prior seen by two cameras shows as two boxes end to end, and a near car occasionally gets two boxes from one camera (whole body plus its rear half). Truncated cars beside the ego car are placed with the 4.4 m car length, which costs about 7 cm of near-range error on scene2 for longer cars.
- The ego frame's origin is at rear-axle height, not on the road. The road plane is taken as z = -0.33 m (a fixed vehicle constant, read off the GT box bottoms, which sit at -0.30 to -0.35 m at every range in both logs). Using z = 0 made every ground range about 20 % short. On a real install this would be measured once per car.
- Velocity error is about 0.6 to 1.0 m/s median for both moving and parked objects. Parked cars can still get a velocity heading and show rotated boxes for a few frames.
- ID switches: 102 on scene and 39 on scene2 over 150 frames (149 and 45 before the duplicate fixes), mostly far objects and pedestrians in groups.
- Precision counts every unlabelled real object off the drivable area as don't-care, but unlabelled cars on the map (driveways at the kerb) still count as FP, so precision is a lower bound.
- The box-scale TTC parameters (0.4 s window, 0.8 m setback, 35 m limit), the detector threshold (0.55, swept from 0.35) and the duplicate-fix noise model (7 % range bias in the merge gate, 0.9 m truncation residual) were tuned or calibrated on these two logs, and the warning result rests on one braking event. It needs more events before it means much.
- Threat hysteresis costs one frame on every new warning and holds warnings one frame after they should end (frames 89 to 90 on scene2).

## Method

Detection: D-FINE-S (Objects365 then COCO, Apache-2.0) at 640x640 on all 7 cameras in one batch. COCO car, truck and bus keep their class, person becomes pedestrian, and a bicycle or motorcycle box with a person box over it becomes one cyclist or motorcycle box (the person is dropped; parked bikes are dropped). Boxes at or above 0.25 are kept; tracks start only from boxes at or above 0.55 and lower ones can only extend existing tracks (ByteTrack style). Boxes touching the bottom edge whose top is in the lowest quarter of the image are the ego car's own bonnet or rear quarter and are dropped. Same-camera boxes with IoU above 0.5 and the same class group are one object with two labels; only the higher score is kept.

Lifting: per box, the ray through the bottom-centre pixel. Cue 1 intersects it with the road plane z = -0.33 m (pedestrians: 0.12 m higher for the kerb). Cue 2 is the class height prior (car 1.55, truck 3.0, bus 3.2, pedestrian and rider 1.7 m) over the box pixel height times fy. Each cue becomes a distance to the object centre with its own offset (the ground cue sees the tyre contact line, about 0.9 m inside the bumper for a car; the height cue sees the near face), and they are combined by inverse variance. The ground cue's sigma grows with range squared (4 px of box-bottom error); the height cue's is 12 % of range. A cut-off bottom edge drops the ground cue and a cut-off top edge drops the height cue. Size comes from class priors, z is half the height above the road plane, and yaw comes from the track velocity once a vehicle moves faster than 2.5 m/s with a settled velocity; otherwise yaw follows the ego heading.

Truncation: a vehicle box cut by the left or right image edge shows only part of the body. When the camera sees the vehicle's side (the ray through the box's image-interior edge is more than 45 degrees from the lane), that edge is where the vehicle visibly ends: the ray meets the vehicle's near side line there and the centre is placed half a body length further toward the cut edge, with 0.9 m of extra variance along the lane (the measured residual). Seen end-on, the cut removes width instead, and only (w/2)^2/3 of lateral variance is added.

Merge: greedy clustering in the ego frame, vehicles as one group and people and riders as others. A detection joins a cluster when the Mahalanobis distance between them, using both covariances (range sigma along each ray, bearing sigma across it, the truncation term) plus a per-camera range bias of 7 % of range along each ray (measured: single-box range error is about 1.6 times the pixel-noise sigma inside 30 m, and that excess is a slowly varying bias, so it enters only this gate), is under the 99 % chi-square gate (9.21), and the centres are within max(body length, 12 % of range) (people: 1.5 m). Positions are fused with 1/sigma_r^2 weights. Two different boxes from the same camera never merge.

Tracking: constant-velocity Kalman filter per track in an odometry frame integrated from the frame's ego speed and yaw rate, so the state velocity is ground-relative like the GT. Association is Hungarian on Mahalanobis distance using each detection's covariance (large along the viewing ray, small across it, plus the truncation term). Tracks are confirmed after 2 hits, reported while missed for up to 2 frames, and deleted after 4 to 6 misses. A coasting track is not reported when its prior footprint overlaps (IoU above 0.1) a track updated this frame, and two confirmed tracks that overlap for 3 frames in a row are merged into the one with more hits, unless one camera measured both in separate boxes that frame.

Threat: the GT rule (x > 0, |y| < 1.5 m, TTC from closing speed, below 2.7 s warn, below 4 s caution), with box-scale closing speed for in-lane objects (see Threat above), plus a rule that a pedestrian or rider within 15 m whose lateral motion brings it into the lane within 2 s is at least caution, plus 2-frame hysteresis.

Scoring: Hungarian matching per frame in BEV; ID switches are counted when a GT object's matched track id changes between matched frames. Range error uses a looser match, max(3 m, 25 % of range). Duplicates: see the Duplicates section. Reproduce with `python run.py ../data/scene --cache DIR`, the same for scene2, then `python evaluate.py --four-cams --ablate --cache DIR`; the 4-camera files come from `run.py --cams <best 4> --out ../out/<scene>_4cam.json` and `evaluate.py --suffix _4cam`.
