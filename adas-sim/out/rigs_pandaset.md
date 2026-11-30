# Camera rigs on PandaSet

Scenes: p016, p050 (80 frames each, 10 Hz). Recall and precision are class-agnostic at the strict threshold (2 m vehicles, 1 m people). Sector recall is the mean over the scenes (front within 45 degrees of straight ahead, rear beyond 135). GT counts if visible in any of the 6 cameras.

| Rig | Recall | Precision | Front | Left | Right | Rear | Duplicates | Range err 10-20 m | Orin NX 8 GB ms | Super mode ms |
|---|---|---|---|---|---|---|---|---|---|---|
| all 6 (front 52 deg, five 92 deg) | 0.37 | 0.55 | 0.42 | 0.20 | 0.25 | 0.46 | 2.6 % | 0.85 m | 56.4 | 38.7 |
| cross 4: front, left, right, rear | 0.34 | 0.55 | 0.36 | 0.15 | 0.23 | 0.47 | 2.4 % | 0.92 m | 38.3 | 26.5 |
| front + front corners + rear | 0.34 | 0.57 | 0.42 | 0.14 | 0.18 | 0.44 | 2.2 % | 0.86 m | 38.3 | 26.5 |
| front only (v1 layout) | 0.12 | 0.60 | 0.35 | 0.00 | 0.00 | 0.00 | 1.0 % | 1.09 m | 11.2 | 8.3 |
