# Pugh Chart
## Design Objective Weighting Matrix

| Design Objectives | Weights | Design 1 | Design 2 | Design 3 | Design 4 |
|-------------------|--------|----------|----------|----------|----------|
| Safety | 9 | datum | (+) | (--) | (++) |
| Ease of use | 7 | datum | (+) | (--) | (++) |
| Portability | 5 | datum | (-) | (++) | (+) |
| Use of standard parts | 6 | datum | 0 | (+) | (++) |
| Cost | 6 | datum | (-) | (++) | (+) |
| **Score (+)** |  | 0 | 16 | 28 | 55 |
| **Score (-)** |  | 0 | 11 | 32 | 0 |
| **Total** |  | **0** | **5** | **-4** | **55** |

## Justification for the score given

| Design No. | Objective | Score Allocated | Justification for the Score |
|-------------|-----------|----------------|-----------------------------|
| **1** | Safety | Datum | Baseline reference; exposed belts and pulleys present minor pinch risks. |
|  | Ease of Use | Datum | Baseline; manual interaction with mechanical linkages. |
|  | Portability | Datum | Open-frame design; requires careful handling during transport. |
|  | Use of Standard Parts | Datum | Uses common hobbyist pulleys, belts, and wood/plastic stock. |
|  | Cost | Datum | Most basic material list; benchmark for affordability. |
| **2** | Safety | (+) | Gears offer more predictable movement than belts, reducing slippage risk. |
|  | Ease of Use | (+) | Integrated linkage (Lirage) provides smoother mechanical response. |
|  | Portability | (-) | Precision gear alignment is sensitive to bumps; slightly bulkier chassis. |
|  | Use of Standard Parts | 0 | Swaps belts for gears; overall component count remains similar. |
|  | Cost | (-) | Manufactured gears are slightly more expensive than basic pulley kits. |
| **3** | Safety | (--) | Exposed cam/follower and dual wiring increase mechanical/electrical risks. |
|  | Ease of Use | (--) | Complex cam setup is difficult for a student to calibrate and maintain. |
|  | Portability | (++) | Compact "all-in-one" internal layout makes it significantly easier to carry. |
|  | Use of Standard Parts | (+) | Heavily utilizes standard ESP32 modules and 3D-printable cam profiles. |
|  | Cost | (++) | High cost efficiency by using electronics to reduce mechanical parts. |
| **4** | Safety | (++) | Fully enclosed chassis hides all pinch points and sensitive internal wiring. |
|  | Ease of Use | (++) | Remote-controlled with digital display; easiest for an audience to interact with. |
|  | Portability | (+) | Robust, solid-base construction is the most "travel-ready" for school. |
|  | Use of Standard Parts | (++) | Uses standard ESP32, infrared remote kits, and a retail Kalimba instrument. |
|  | Cost | (+) | Excellent value; provides a professional finish for a moderate school budget. |

