# G1 micro: reprint set 5 (upper arms only)

## Why
The two servo lids in the upper arm (between the shoulder and the forearm) were tangled together, so the upper arm can't be assembled.
- **The elbow lid opened upwards**, straight into the shoulder yaw servo. It was a big piece that wrapped up round the yaw lid to the top of the arm. With the yaw servo in place, neither the elbow lid nor the elbow servo can go in or come out.
- **The shoulder yaw lid hung down beside the elbow servo**, so it caught on the elbow servo when you slid it off.
- The elbow lid's screw holes ran up through the arm towards the shoulder.

## Fix
- **The elbow lid is now the bottom half of the elbow bulge.** It comes off downwards, away from the yaw servo, and its 2 × M2 screws go in from underneath.
- **The shoulder yaw lid stops 0.6 mm above the elbow servo's housing.** It still reaches below the yaw servo's floor, so the yaw servo slides straight in and out.
- The two servo pockets are unchanged: same size, same play (0.25 to 0.5 mm), same cable slots. The outside of the upper arm is the same G1 shape; only the split lines and screw holes moved.

## Reprint (3 files per arm)
`*_shoulder_yaw_link_body`, `*_lid1`, `*_lid2`. Reprint all three: the cuts between the pieces have moved, so old pieces won't mix with these.

Nothing else changes. The forearms, shoulder blocks and roll links are kept.

## Assembly order (each arm)
1. **Shoulder yaw servo** into the body from the inner side, then **lid1** (inner side, upper), 2 × M2.
2. **Elbow servo** into the body from below, then **lid2** (bottom), 2 × M2 from underneath.
3. Horns and the forearm as before.

## Checks
- Each lid slides straight off with nothing in the way, and each servo slides straight out once its lid is off.
- Every lid screw goes through its own lid into the body.
- Your current forearm still clears the new upper arm by the same amount as before (−50 … 120°), and the upper arm still clears the shoulder roll link (yaw −120 … 120°).
- All pieces are watertight single shells.

---

# G1 micro: reprint set 3 (servo pockets sized to the real servos)

## Why
- **Pockets too shallow.** They were cut for a generic 31 mm servo. The TowerPro datasheets give 35.0 mm from the bottom to the spline top for the MG92B and 32.5 mm for the MG90S. Every pocket was 1 to 3.4 mm too shallow.
- **Cable slots at the wrong end.** They were at the far end of the case. These servos' leads come out at the **spline end**, just above the bottom cover.

Every part that holds a servo is reprinted. The parts the servos drive are kept.

## Print first: the fit tests
`STL/print/fit_test/servo_pocket_MG92B_body` + `_lid`, and `servo_pocket_MG90S_body` + `_lid`.

These are cut exactly like the robot's pockets. Check three things:
- the servo drops in;
- the lid closes with its 2 × M2 screws;
- the lead lies in the slot.

If all three are true, every pocket of that type fits. If not, tell me what is tight and by how much.

## Reprint: every servo holder (32 files)
| Part | Files (left and right) | What changed |
|---|---|---|
| Pelvis | pelvis_body, pelvis_lid1, lid2, lid3 | 3 MG92B pockets. The two hip pitch servos sit back to back across the middle, and at full length they need the pelvis 4 mm wider each side (9 mm over the G1, was 5). The waist servo sits a quarter turn round in its pocket. Its lead runs up beside the case to the top of the pelvis, next to the torso's cable holes. |
| Hip pitch links | *_hip_pitch_link_body, *_lid1 | Hip roll pocket |
| Thighs | *_hip_yaw_link_body, *_lid1, *_lid2 | Hip yaw and knee pockets |
| Calves | *_knee_link_body, *_lid1, *_lid2 | Both ankle crank pockets. The cranks, rods (86 / 41 mm) and heel studs are unchanged. |
| Shoulder blocks | *_shoulder_pitch_link_body, *_lid1, *_lid2 | Pitch (MG92B) and roll (MG90S) pockets. The block is 3.5 mm longer outwards (30.5 mm over the G1), so the two longer cases still have a wall between them. |
| Upper arms | *_shoulder_yaw_link_body, *_lid1, *_lid2 | Yaw and elbow (MG90S) pockets. The arm is 2 mm longer (15 mm over the G1). |

## Keep
Each of these was checked against the new parts. The check used real-size servos and moved every joint next to the part through its range.
- **Torso back and front cover** (either cover), **head and brows**.
- **Hip roll links, feet, ankle crosses.**
- **Shoulder roll links:**
  - from the second set (the 27 mm shoulder stretch): keep;
  - from the first print only: reprint `*_shoulder_roll_link_body`, because the new roll servo touches them by up to 1.3 mm.
- **Forearms:** keep the first-print ones, but stop the elbow at −45°. New forearms go to −50°.

## Assembly notes
- **Seating the servo:** the spline end goes towards the cable slot, and the lead lies in the slot before the lid goes on. The servo rests on the pocket floor, so the spline comes out on the joint axis.
- **Hip pitch and waist horns:** these two servos sit turned in their new pockets, but the sockets in the hip pitch links and the torso are where they were. Centre the servo, then push the horn on at the spline tooth that lines the cross up with its socket. Trim the last few degrees in software.
- **Elbow range** is now −50 … 120°. Folded further than −50°, the forearm pinches the shoulder yaw servo's lead.

## Checks on the full robot
- **Fit:** every pocket against the datasheet servo (case, gear tower, spline, ears and the first 4 mm of lead). Nothing touches the plastic; there is 0.2–0.5 mm of play all round.
- **Cable slots:** every slot reaches open air, 2–15 mm from the case end.
- **Clearance:** no servo overlaps another. No servo touches a moving neighbour part anywhere in the joint ranges (closest 0.6 mm).
- **Poses:** all 10 working poses are clear, plus arms straight down.
- **Pieces:** all 45 are watertight single shells. The electronics bay still fits everything.
