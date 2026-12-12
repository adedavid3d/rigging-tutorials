# Cartoon Eye Rig in Blender — Squash & Stretch Without a Lattice

Project files for the cartoon eye rig video on [my YouTube channel](https://youtube.com/@adedavid3d).

A cartoon eye that squashes and stretches in any direction, while the eyeball
still looks around inside the squashed shape. It's all bones — no lattice, no
shape keys — so it exports as a normal skeleton (GLB / FBX) and runs in a game
engine.

## What the video covers

- **Deform bones and weights** — one bone each for the eyeball and the two lids.
- **The stretch** — a stretch bone with Stretch To, pulled by two handles.
- **The rocker** — one bone that picks the squash direction.
- **The un-rotate bone** — a duplicate of the rocker that turns everything back.
  Its rotation comes from the rocker through four drivers, with a minus on W.
- **What W means** in a quaternion, and why one minus sign turns it back.
- **The Damped Track trap** — Damped Track works on the finished bone, after the
  squash, so it turns the whole squeeze. Fix: aim a separate bone outside the
  squash and copy its rotation in Local space. Turn first, squash after.
- **Mirroring** — Symmetrize copies bones and constraints, but not drivers.
- **Export and shear** — why the stretch and un-rotate bones must stay deform
  bones even though nothing is weighted to them.

## Files

| File | What it is |
|---|---|
| `cartoon_eye_rig_START.blend` | The eye meshes, ready to follow along from the start. |
| `cartoon_eye_rig_FINISHED.blend` | The rig built in the video, ready to animate: model, rig with controls, and a small UI panel. |
| `cartoon_eye_rig.glb` | The finished rig exported (deform bones only) with the intro animation from the video. Drag it into Godot to see it play. |

## How the rig works

```
00-root
├─ 07-str-roc            rocker: picks the squash direction
│  ├─ 05-start_handle    top handle
│  └─ 06-end_handle      bottom handle
│     └─ 04-str          stretch bone (Stretch To → 05)
│        └─ 08-str-unroc un-rotate bone (drivers from 07, minus on W)
│           ├─ 01-eye        Copy Rotation from 12, Local
│           ├─ 02-eyelid     Copy Rotation from 13, Local
│           └─ 03-eyelid     Copy Rotation from 03-mch-eyelid, Local
├─ eye_look              moves both eye targets together
│  └─ 09-eye_aim         eye target
├─ 10 / 11               lid targets: top, bottom
└─ 12 / 13 / 03-mch      aim bones (Damped Track), outside the squash
```

All bones exist on both sides (`.l` / `.r`). In the finished file the bones
are split into three collections: **Controls** (shown), **Mechanism** and
**Deform** (hidden).

## Using the rig

Open the file, select the rig, go to Pose Mode and open the **Eye Rig** tab in
the sidebar (N). Blender blocks scripts in downloaded files by default — if the
tab is missing, click **Allow Execution** on the banner when the file opens.

- **Ring (rocker)** — rotate to choose the squash direction.
- **Bars above and below the eye** — move to squash or stretch.
- **Red circles** — where each eye looks. The red **box** around them moves both.
- **Red diamonds** — move to open or close the lids.
- **Floor ring (root)** — moves the whole rig.
- The panel shows or hides each bone group (Controls, Mechanism, Deform) and
  lists these controls.

## Exporting

- Turn on **Deformation Bones Only**. The root, stretch, un-rotate, eye and lid
  bones are deform bones; everything else is control only.
- Keep the stretch and un-rotate bones as deform bones. Stacked, they make a
  lean (shear) that a single bone can't store — without them the squash is lost
  in the engine.
- Tested in **Godot**. **Unreal is not supported**: Unreal can't build the lean
  from stacked bones, so the squash comes out wrong there.

## Blender version

Made in Blender 5.3.

## Credits

Rig and animation by Ade David ([@adedavid3d](https://youtube.com/@adedavid3d)).
