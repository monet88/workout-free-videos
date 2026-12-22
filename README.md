<div align="center">

<b>English</b> · <a href="README.vi.md">Tiếng Việt</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.es.md">Español</a>

# 🏋️ Workout Free Videos

**143 free, looping gym exercise videos with structured data — drop them into any fitness app.**

[![License: CC0-1.0](https://img.shields.io/badge/license-CC0_1.0-blue.svg)](LICENSE)
[![Version](https://img.shields.io/github/v/tag/namnq/workout-free-videos?label=version)](https://github.com/namnq/workout-free-videos/tags)
[![Validate](https://github.com/namnq/workout-free-videos/actions/workflows/validate-library.yml/badge.svg)](https://github.com/namnq/workout-free-videos/actions/workflows/validate-library.yml)
![Exercises](https://img.shields.io/badge/exercises-143-orange.svg)
![Video](https://img.shields.io/badge/video-720p_MP4-red.svg)

[**Live demo**](https://galaxy-fitness.com/) ·
[Quick start](#-quick-start) ·
[Data format](#-data-format) ·
[Exercise list](#-exercise-list) ·
[More videos](#-more-videos-coming) ·
[Contributing](#-contributing)

</div>

---

## ✨ Features

- **143 exercises**: strength, mobility and recovery across 28 muscle groups
- **Web-ready video**: 1280×720 H.264 MP4, 3–13 s seamless loops, no audio, `faststart` so playback starts while downloading
- **Structured data**: JSON + CSV with muscles, equipment, level, joint stress and 3 form cues per exercise
- **8 languages**: names and cues in English, German, Spanish, French, Italian, Japanese, Korean and Chinese (muscle and equipment labels also in Vietnamese)
- **Lightweight**: ~59 MB for everything, with SHA-256 checksums
- **Public domain**: use it anywhere, including commercial apps. No credit required

These are the same clips used in the GymPlan workout planner, released for the community.

> [!NOTE]
> Every exercise was reviewed and edited by hand, one by one, so the video and form cues show the most correct technique possible.

## 🚀 Quick start

**Hot-link from jsDelivr** (free CDN, no hosting needed). Pin a version tag so files never change under you:

```
https://cdn.jsdelivr.net/gh/namnq/workout-free-videos@v2.2.0/data/exercises.json
https://cdn.jsdelivr.net/gh/namnq/workout-free-videos@v2.2.0/media/video/barbell-back-squat.mp4
```

**Show a clip:**

```html
<video src="media/video/barbell-back-squat.mp4" autoplay muted loop playsinline></video>
```

> [!TIP]
> `muted` + `playsinline` are required for autoplay on iOS and most browsers.

**Query the data (JavaScript):**

```js
const base = 'https://cdn.jsdelivr.net/gh/namnq/workout-free-videos@v2.2.0/';
const exercises = await fetch(base + 'data/exercises.json').then((r) => r.json());

// Beginner home workout: dumbbells, bench or no equipment, nothing hard on the knees
const home = new Set(['dumbbell', 'bench', 'bodyweight']);
const picks = exercises.filter((e) =>
  e.level === 'beginner' && e.equipment.every((q) => home.has(q)) && !e.jointStress.includes('knee'));

picks.forEach((e) => console.log(e.translations.de?.name ?? e.name, base + e.video.path));
```

**Python:**

```python
import json
exercises = json.load(open("data/exercises.json", encoding="utf-8"))
legs = [e["slug"] for e in exercises if e["region"] == "lower"]
```

**Download everything:**

```bash
git clone https://github.com/namnq/workout-free-videos.git
```

> [!NOTE]
> For an app with real traffic, copy the files to your own storage (S3, R2, your server) instead of hot-linking.

## 📁 Project structure

```
data/
  exercises.json         full records (one object per exercise)
  exercises.csv          flat table, English only, lists joined with "|"
  muscles.json           muscle key -> { region, label: { en, vi } }
  equipment.json         equipment key -> { label: { en, vi } }
media/
  video/<slug>.mp4
  SHA256SUMS             checksums for every media file
scripts/
  validate-library.mjs   checks data, files and checksums
index.html               browsable gallery, open locally
```

## 📋 Data format

```jsonc
{
  "id": "c01",                       // stable id, never reused
  "slug": "dumbbell-bench-press",    // file name of the video
  "name": "Dumbbell Bench Press",
  "primaryMuscle": "chest",          // key in muscles.json
  "secondaryMuscles": ["triceps", "shoulders"],
  "region": "upper",                 // upper | core | lower | mobility
  "equipment": ["dumbbell", "bench"],// keys in equipment.json, all required
  "level": "beginner",               // beginner | intermediate | advanced
  "type": "compound",                // compound | isolation | mobility | recovery
  "jointStress": ["shoulder"],       // knee | lowBack | shoulder | wrist: skip if that joint hurts
  "gear": ["equipment.dumbbell", "accessory.gloves"], // helpful products, "<group>.<item>"
  "cues": ["Press from mid-chest ...", "...", "..."],
  "overview": "A close variation of the barbell bench press ...",
  "instructions": ["Lift the dumbbells from the floor ...", "..."],
  "tips": ["Stop just short of locking your elbows ...", "..."],
  "translations": { "de": { "name": "...", "cues": ["..."] }, "es": {}, "fr": {}, "it": {}, "ja": {}, "ko": {}, "zh": {} },
  "video":  { "path": "media/video/dumbbell-bench-press.mp4", "bytes": 512345, "sha256": "...", "width": 1280, "height": 720, "durationSec": 7.5 }
}
```

## 🗂 Exercise list

<details>
<summary><b>Show all 143 exercises</b></summary>

| Slug | Exercise | Muscle | Equipment | Level | Length |
|---|---|---|---|---|---|
| [`dumbbell-bench-press`](media/video/dumbbell-bench-press.mp4) | Dumbbell Bench Press | Chest | dumbbell, bench | beginner | 7.5s |
| [`incline-bench-press`](media/video/incline-bench-press.mp4) | Incline Bench Press | Chest | barbell, bench | intermediate | 8s |
| [`exercise-ball-dumbbell-bench-press`](media/video/exercise-ball-dumbbell-bench-press.mp4) | Stability Ball Dumbbell Press | Chest | dumbbell, ball | intermediate | 8s |
| [`chest-dip`](media/video/chest-dip.mp4) | Chest Dip | Chest | dipBars | intermediate | 7.7s |
| [`barbell-bench-press`](media/video/barbell-bench-press.mp4) | Barbell Bench Press | Chest | barbell, bench | intermediate | 5.7s |
| [`push-up`](media/video/push-up.mp4) | Push-Up | Chest | bodyweight | beginner | 6.7s |
| [`pec-dec`](media/video/pec-dec.mp4) | Pec Deck Fly | Chest | machine | beginner | 4.3s |
| [`dumbbell-flys`](media/video/dumbbell-flys.mp4) | Dumbbell Fly | Chest | dumbbell, bench | beginner | 5s |
| [`incline-dumbbell-bench-press`](media/video/incline-dumbbell-bench-press.mp4) | Incline Dumbbell Bench Press | Chest | dumbbell, bench | beginner | 5s |
| [`cable-crossovers-bent-over`](media/video/cable-crossovers-bent-over.mp4) | Cable Crossover | Chest | cable | beginner | 4.2s |
| [`military-press`](media/video/military-press.mp4) | Overhead Press | Shoulders | barbell | intermediate | 8s |
| [`dumbbell-lateral-raise`](media/video/dumbbell-lateral-raise.mp4) | Dumbbell Lateral Raise | Shoulders | dumbbell | beginner | 6.8s |
| [`bent-over-low-pulley-rear-delt-fly`](media/video/bent-over-low-pulley-rear-delt-fly.mp4) | Cable Rear Delt Fly | Shoulders | cable | intermediate | 8s |
| [`seated-arnold-press`](media/video/seated-arnold-press.mp4) | Seated Arnold Press | Shoulders | dumbbell, bench | intermediate | 6.5s |
| [`cable-face-pull`](media/video/cable-face-pull.mp4) | Cable Face Pull | Shoulders | cable | beginner | 6.5s |
| [`dumbbell-front-raise`](media/video/dumbbell-front-raise.mp4) | Dumbbell Front Raise | Shoulders | dumbbell | beginner | 4.3s |
| [`two-arm-cable-lateral-raise`](media/video/two-arm-cable-lateral-raise.mp4) | Cable Lateral Raise | Shoulders | cable | beginner | 4s |
| [`seated-dumbbell-press`](media/video/seated-dumbbell-press.mp4) | Seated Dumbbell Shoulder Press | Shoulders | dumbbell, bench | beginner | 4.5s |
| [`machine-reverse-fly`](media/video/machine-reverse-fly.mp4) | Machine Reverse Fly | Rear delts | machine | beginner | 7.7s |
| [`bent-over-dumbbell-reverse-fly`](media/video/bent-over-dumbbell-reverse-fly.mp4) | Bent-Over Dumbbell Reverse Fly | Rear delts | dumbbell | beginner | 4.5s |
| [`dumbbell-reverse-fly-on-incline-bench`](media/video/dumbbell-reverse-fly-on-incline-bench.mp4) | Incline Dumbbell Reverse Fly | Rear delts | dumbbell, bench | beginner | 4.8s |
| [`cable-external-rotation`](media/video/cable-external-rotation.mp4) | Cable External Rotation | Rotator cuff | cable | beginner | 8s |
| [`cable-internal-rotation`](media/video/cable-internal-rotation.mp4) | Cable Internal Rotation | Rotator cuff | cable | beginner | 4.5s |
| [`bench-supported-dumbbell-external-rotation`](media/video/bench-supported-dumbbell-external-rotation.mp4) | Bench-Supported Dumbbell External Rotation | Rotator cuff | dumbbell, bench | beginner | 6.8s |
| [`close-grip-bench-press`](media/video/close-grip-bench-press.mp4) | Close-Grip Bench Press | Triceps | barbell, bench | intermediate | 8s |
| [`ez-bar-skullcrusher`](media/video/ez-bar-skullcrusher.mp4) | EZ Bar Skullcrusher | Triceps | ezBar, bench | intermediate | 7s |
| [`weighted-tricep-dips`](media/video/weighted-tricep-dips.mp4) | Weighted Tricep Dip | Triceps | dipBars | advanced | 4.7s |
| [`cable-tricep-extension-with-v-bar`](media/video/cable-tricep-extension-with-v-bar.mp4) | V-Bar Tricep Pushdown | Triceps | cable | beginner | 7.7s |
| [`two-arm-dumbbell-extension`](media/video/two-arm-dumbbell-extension.mp4) | Seated Overhead Dumbbell Extension | Triceps | dumbbell, bench | beginner | 4.3s |
| [`tricep-bench-dip`](media/video/tricep-bench-dip.mp4) | Bench Dip | Triceps | bench | beginner | 4.3s |
| [`one-arm-cable-extension`](media/video/one-arm-cable-extension.mp4) | Single-Arm Cable Tricep Extension | Triceps | cable | beginner | 4.8s |
| [`tricep-kickback`](media/video/tricep-kickback.mp4) | Dumbbell Tricep Kickback | Triceps | dumbbell, bench | beginner | 4.8s |
| [`standing-barbell-curl`](media/video/standing-barbell-curl.mp4) | Standing Barbell Curl | Biceps | barbell | beginner | 8s |
| [`incline-dumbbell-curl`](media/video/incline-dumbbell-curl.mp4) | Incline Dumbbell Curl | Biceps | dumbbell, bench | intermediate | 8s |
| [`dumbbell-hammer-preacher-curl`](media/video/dumbbell-hammer-preacher-curl.mp4) | Hammer Preacher Curl | Biceps | dumbbell, bench | intermediate | 7.7s |
| [`standing-hammer-curl`](media/video/standing-hammer-curl.mp4) | Standing Hammer Curl | Biceps | dumbbell | beginner | 5s |
| [`ez-bar-preacher-curl`](media/video/ez-bar-preacher-curl.mp4) | EZ Bar Preacher Curl | Biceps | ezBar, bench | beginner | 4.5s |
| [`cable-curl`](media/video/cable-curl.mp4) | Standing Cable Curl | Biceps | cable | beginner | 4.2s |
| [`alternating-standing-dumbbell-curl`](media/video/alternating-standing-dumbbell-curl.mp4) | Alternating Dumbbell Curl | Biceps | dumbbell | beginner | 4.8s |
| [`concentration-curl`](media/video/concentration-curl.mp4) | Concentration Curl | Biceps | dumbbell, bench | beginner | 4.5s |
| [`seated-barbell-wrist-curl`](media/video/seated-barbell-wrist-curl.mp4) | Seated Wrist Curl | Forearms | barbell, bench | beginner | 8s |
| [`reverse-grip-barbell-curl`](media/video/reverse-grip-barbell-curl.mp4) | Reverse-Grip EZ Curl | Forearms | ezBar | intermediate | 8s |
| [`plate-pinch-carry`](media/video/plate-pinch-carry.mp4) | Plate Pinch Carry | Forearms | plate | beginner | 8s |
| [`farmers-walk`](media/video/farmers-walk.mp4) | Dumbbell Farmer's Carry | Forearms | dumbbell | beginner | 6.5s |
| [`reverse-barbell-wrist-curl`](media/video/reverse-barbell-wrist-curl.mp4) | Reverse Barbell Wrist Curl | Forearms | barbell, bench | beginner | 4s |
| [`dumbbell-wrist-curl`](media/video/dumbbell-wrist-curl.mp4) | Seated Dumbbell Wrist Curl | Forearms | dumbbell, bench | beginner | 6.8s |
| [`barbell-shrug`](media/video/barbell-shrug.mp4) | Barbell Shrug | Traps | barbell | beginner | 6.3s |
| [`dumbbell-shrug`](media/video/dumbbell-shrug.mp4) | Dumbbell Shrug | Traps | dumbbell | beginner | 8s |
| [`barbell-upright-row`](media/video/barbell-upright-row.mp4) | Barbell Upright Row | Traps | barbell | intermediate | 4.3s |
| [`cable-shrug`](media/video/cable-shrug.mp4) | Cable Shrug | Traps | cable | beginner | 4.5s |
| [`machine-shrug`](media/video/machine-shrug.mp4) | Machine Shrug | Traps | machine | beginner | 4.5s |
| [`behind-the-back-barbell-shrug`](media/video/behind-the-back-barbell-shrug.mp4) | Behind-the-Back Barbell Shrug | Traps | barbell | beginner | 6.8s |
| [`seated-cable-row`](media/video/seated-cable-row.mp4) | Seated Cable Row | Upper back | cable | beginner | 7.3s |
| [`machine-t-bar-row`](media/video/machine-t-bar-row.mp4) | Chest-Supported T-Bar Row | Upper back | machine | beginner | 7.2s |
| [`bent-over-row`](media/video/bent-over-row.mp4) | Barbell Bent-Over Row | Upper back | barbell | intermediate | 8s |
| [`chest-supported-dumbbell-row`](media/video/chest-supported-dumbbell-row.mp4) | Chest-Supported Dumbbell Row | Upper back | dumbbell, bench | beginner | 5.7s |
| [`high-inverted-row`](media/video/high-inverted-row.mp4) | Inverted Row | Upper back | barbell | beginner | 4.8s |
| [`pendlay-row`](media/video/pendlay-row.mp4) | Pendlay Row | Upper back | barbell | intermediate | 4.5s |
| [`tripod-dumbbell-row`](media/video/tripod-dumbbell-row.mp4) | Single-Arm Dumbbell Row | Upper back | dumbbell, bench | beginner | 6.5s |
| [`bent-over-dumbbell-row`](media/video/bent-over-dumbbell-row.mp4) | Bent-Over Dumbbell Row | Middle back | dumbbell | beginner | 6s |
| [`machine-row`](media/video/machine-row.mp4) | Seated Machine Row | Middle back | machine | beginner | 9.3s |
| [`seated-high-cable-row`](media/video/seated-high-cable-row.mp4) | Seated High Cable Row | Middle back | cable, bench | beginner | 6.8s |
| [`lat-pull-down`](media/video/lat-pull-down.mp4) | Lat Pulldown | Lats | cable | beginner | 8s |
| [`wide-grip-pull-up`](media/video/wide-grip-pull-up.mp4) | Wide-Grip Pull-Up | Lats | pullupBar | intermediate | 5.8s |
| [`straight-arm-lat-pull-down`](media/video/straight-arm-lat-pull-down.mp4) | Straight-Arm Pulldown | Lats | cable | intermediate | 8s |
| [`chin-up`](media/video/chin-up.mp4) | Chin-Up | Lats | pullupBar | beginner | 4.7s |
| [`v-bar-pull-down`](media/video/v-bar-pull-down.mp4) | V-Bar Lat Pulldown | Lats | cable | beginner | 6.5s |
| [`reverse-grip-lat-pull-down`](media/video/reverse-grip-lat-pull-down.mp4) | Underhand Lat Pulldown | Lats | cable | beginner | 6.5s |
| [`lying-cable-pullover`](media/video/lying-cable-pullover.mp4) | Lying Cable Pullover | Lats | cable, bench | intermediate | 8s |
| [`superman`](media/video/superman.mp4) | Superman | Lower back | bodyweight | beginner | 8s |
| [`smith-machine-deadlift`](media/video/smith-machine-deadlift.mp4) | Smith Machine Deadlift | Lower back | machine | intermediate | 7.7s |
| [`90-90-hip-crossover`](media/video/90-90-hip-crossover.mp4) | 90/90 Hip Crossover | Lower back | bodyweight | beginner | 4.5s |
| [`rollover-into-v-sits`](media/video/rollover-into-v-sits.mp4) | Rollover Into V-Sit | Lower back | bodyweight | beginner | 6.8s |
| [`sit-up`](media/video/sit-up.mp4) | Sit-Up | Abs | bodyweight | beginner | 5s |
| [`lying-floor-leg-raise`](media/video/lying-floor-leg-raise.mp4) | Lying Leg Raise | Abs | bodyweight | beginner | 8s |
| [`weighted-crunch`](media/video/weighted-crunch.mp4) | Weighted Plate Crunch | Abs | plate | intermediate | 8s |
| [`cable-crunch`](media/video/cable-crunch.mp4) | Kneeling Cable Crunch | Abs | cable | beginner | 6.7s |
| [`abdominal-barbell-rollouts`](media/video/abdominal-barbell-rollouts.mp4) | Barbell Ab Rollout | Abs | barbell | intermediate | 8s |
| [`dead-bug`](media/video/dead-bug.mp4) | Dead Bug | Abs | bodyweight | intermediate | 4.7s |
| [`tall-kneeling-cable-lift`](media/video/tall-kneeling-cable-lift.mp4) | Kneeling Cable Lift | Obliques | cable | beginner | 8s |
| [`tall-kneeling-cable-chop`](media/video/tall-kneeling-cable-chop.mp4) | Kneeling Cable Chop | Obliques | cable | intermediate | 8s |
| [`split-stance-cable-lift`](media/video/split-stance-cable-lift.mp4) | Split-Stance Cable Lift | Obliques | cable | intermediate | 8s |
| [`side-plank-with-hip-dip`](media/video/side-plank-with-hip-dip.mp4) | Side Plank with Hip Dip | Obliques | bodyweight | beginner | 4s |
| [`dumbbell-side-bends`](media/video/dumbbell-side-bends.mp4) | Dumbbell Side Bend | Obliques | dumbbell | beginner | 4.5s |
| [`low-wood-chop`](media/video/low-wood-chop.mp4) | Low Cable Wood Chop | Obliques | cable | beginner | 4.5s |
| [`barbell-hip-thrust`](media/video/barbell-hip-thrust.mp4) | Barbell Hip Thrust | Glutes | barbell, bench | intermediate | 7s |
| [`hyperextension`](media/video/hyperextension.mp4) | Back Extension | Glutes | machine | beginner | 8s |
| [`good-mornings`](media/video/good-mornings.mp4) | Good Morning | Glutes | barbell | advanced | 8s |
| [`bodyweight-glute-bridge`](media/video/bodyweight-glute-bridge.mp4) | Glute Bridge | Glutes | bodyweight | beginner | 6.5s |
| [`curtsy-lunge`](media/video/curtsy-lunge.mp4) | Curtsy Lunge | Glutes | bodyweight | beginner | 5.7s |
| [`glute-kick-back`](media/video/glute-kick-back.mp4) | Quadruped Glute Kickback | Glutes | bodyweight | beginner | 4.5s |
| [`cable-glute-kickback`](media/video/cable-glute-kickback.mp4) | Cable Glute Kickback | Glutes | cable | beginner | 6.8s |
| [`barbell-back-squat`](media/video/barbell-back-squat.mp4) | Barbell Back Squat | Quads | barbell | intermediate | 8s |
| [`leg-press`](media/video/leg-press.mp4) | Leg Press | Quads | machine | beginner | 8s |
| [`machine-hack-squat`](media/video/machine-hack-squat.mp4) | Hack Squat | Quads | machine | intermediate | 8s |
| [`exercise-ball-wall-squat`](media/video/exercise-ball-wall-squat.mp4) | Stability Ball Wall Squat | Quads | ball | beginner | 8s |
| [`front-squat`](media/video/front-squat.mp4) | Barbell Front Squat | Quads | barbell | intermediate | 6.8s |
| [`leg-extension`](media/video/leg-extension.mp4) | Leg Extension | Quads | machine | beginner | 5s |
| [`dumbbell-goblet-squat`](media/video/dumbbell-goblet-squat.mp4) | Dumbbell Goblet Squat | Quads | dumbbell | beginner | 4.2s |
| [`bulgarian-split-squat`](media/video/bulgarian-split-squat.mp4) | Dumbbell Bulgarian Split Squat | Quads | dumbbell, bench | intermediate | 5.5s |
| [`dumbbell-walking-lunge`](media/video/dumbbell-walking-lunge.mp4) | Dumbbell Walking Lunge | Quads | dumbbell | advanced | 12.7s |
| [`stiff-leg-deadlift`](media/video/stiff-leg-deadlift.mp4) | Stiff-Leg Deadlift | Hamstrings | barbell | intermediate | 8s |
| [`seated-leg-curl`](media/video/seated-leg-curl.mp4) | Seated Leg Curl | Hamstrings | machine | beginner | 6.8s |
| [`exercise-ball-leg-curl`](media/video/exercise-ball-leg-curl.mp4) | Stability Ball Leg Curl | Hamstrings | ball | beginner | 8s |
| [`nordic-hamstring-curl`](media/video/nordic-hamstring-curl.mp4) | Nordic Hamstring Curl | Hamstrings | bodyweight | advanced | 8s |
| [`deadlifts`](media/video/deadlifts.mp4) | Barbell Deadlift | Hamstrings | barbell | intermediate | 10.2s |
| [`leg-curl`](media/video/leg-curl.mp4) | Lying Leg Curl | Hamstrings | machine | beginner | 7.3s |
| [`glute-ham-raise`](media/video/glute-ham-raise.mp4) | Glute-Ham Raise | Hamstrings | machine | intermediate | 6.5s |
| [`dumbbell-stiff-leg-deadlift`](media/video/dumbbell-stiff-leg-deadlift.mp4) | Dumbbell Stiff-Leg Deadlift | Hamstrings | dumbbell | beginner | 8.3s |
| [`dumbbell-romanian-deadlift`](media/video/dumbbell-romanian-deadlift.mp4) | Dumbbell Romanian Deadlift | Hamstrings | dumbbell | beginner | 9.3s |
| [`hip-adduction-machine`](media/video/hip-adduction-machine.mp4) | Hip Adduction Machine | Adductors | machine | beginner | 8s |
| [`alternating-lateral-lunge-with-overhead-reach`](media/video/alternating-lateral-lunge-with-overhead-reach.mp4) | Lateral Lunge with Reach | Adductors | bodyweight | beginner | 8s |
| [`deep-squat-prying`](media/video/deep-squat-prying.mp4) | Deep Squat Pry | Adductors | bodyweight | beginner | 8s |
| [`cable-hip-adduction`](media/video/cable-hip-adduction.mp4) | Cable Hip Adduction | Adductors | cable | beginner | 4.8s |
| [`rocking-frog-stretch`](media/video/rocking-frog-stretch.mp4) | Rocking Frog Stretch | Adductors | bodyweight | beginner | 6.5s |
| [`adductor-foam-rolling`](media/video/adductor-foam-rolling.mp4) | Adductor Foam Rolling | Adductors | roller | beginner | 5.7s |
| [`cable-hip-abduction`](media/video/cable-hip-abduction.mp4) | Cable Hip Abduction | Abductors | cable | beginner | 8s |
| [`hip-abduction-machine`](media/video/hip-abduction-machine.mp4) | Hip Abduction Machine | Abductors | machine | beginner | 5.7s |
| [`standing-machine-calf-raise`](media/video/standing-machine-calf-raise.mp4) | Standing Calf Raise | Calves | machine | beginner | 8s |
| [`seated-calf-raise`](media/video/seated-calf-raise.mp4) | Seated Calf Raise | Calves | machine | beginner | 5.5s |
| [`45-degree-leg-press-calf-raise`](media/video/45-degree-leg-press-calf-raise.mp4) | Leg Press Calf Raise | Calves | machine | beginner | 8s |
| [`bodyweight-standing-calf-raise`](media/video/bodyweight-standing-calf-raise.mp4) | Bodyweight Standing Calf Raise | Calves | bodyweight | beginner | 3s |
| [`seated-dumbbell-calf-raise`](media/video/seated-dumbbell-calf-raise.mp4) | Seated Dumbbell Calf Raise | Calves | dumbbell, bench | beginner | 3.8s |
| [`donkey-calf-raise`](media/video/donkey-calf-raise.mp4) | Donkey Calf Raise | Calves | bench | beginner | 4.3s |
| [`45-degree-toe-raise`](media/video/45-degree-toe-raise.mp4) | 45-Degree Toe Raise | Tibialis | machine | beginner | 3.8s |
| [`knee-break-ankle-mobilization`](media/video/knee-break-ankle-mobilization.mp4) | Knee-Break Ankle Mobilization | Tibialis | plate | beginner | 5s |
| [`foam-rolling-anterior-calf`](media/video/foam-rolling-anterior-calf.mp4) | Anterior Calf Foam Rolling | Tibialis | roller | beginner | 6s |
| [`cradle-walk`](media/video/cradle-walk.mp4) | Cradle Walk | Hip flexors | bodyweight | beginner | 8s |
| [`fire-hydrant-circles`](media/video/fire-hydrant-circles.mp4) | Fire Hydrant Circles | Hip flexors | bodyweight | beginner | 6.8s |
| [`kneeling-posterior-hip-capsule-mobilization`](media/video/kneeling-posterior-hip-capsule-mobilization.mp4) | Kneeling Hip Capsule Mobilization | Hip flexors | bodyweight | beginner | 6.5s |
| [`cradle-walk-to-forward-lunge`](media/video/cradle-walk-to-forward-lunge.mp4) | Cradle Walk to Forward Lunge | Hip flexors | bodyweight | beginner | 10.8s |
| [`foam-rolling-hip-flexor`](media/video/foam-rolling-hip-flexor.mp4) | Hip Flexor Foam Rolling | Hip flexors | roller | beginner | 4.5s |
| [`hip-flexor-lacrosse-ball`](media/video/hip-flexor-lacrosse-ball.mp4) | Hip Flexor Lacrosse Ball Release | Hip flexors | lacrosse | intermediate | 7.3s |
| [`it-band-foam-rolling`](media/video/it-band-foam-rolling.mp4) | IT Band Foam Rolling | IT band | roller | beginner | 8s |
| [`neck-tiger-tail`](media/video/neck-tiger-tail.mp4) | Neck Release | Neck | roller | beginner | 8s |
| [`palmar-fascia-lacrosse-ball`](media/video/palmar-fascia-lacrosse-ball.mp4) | Palm Release | Hands | lacrosse | beginner | 8s |
| [`plantar-fascia-lacrosse-ball`](media/video/plantar-fascia-lacrosse-ball.mp4) | Plantar Fascia Release | Feet | lacrosse | beginner | 8s |
| [`bench-t-spine-mobilization`](media/video/bench-t-spine-mobilization.mp4) | Bench T-Spine Mobilization | Thoracic spine | bench | beginner | 6.3s |
| [`quadruped-extension-rotation`](media/video/quadruped-extension-rotation.mp4) | Quadruped Thoracic Rotation | Thoracic spine | bodyweight | beginner | 4.5s |
| [`foam-rolling-thoracic-spine`](media/video/foam-rolling-thoracic-spine.mp4) | Thoracic Spine Foam Rolling | Thoracic spine | roller | beginner | 6.8s |
| [`concept-2-rowing-machine`](media/video/concept-2-rowing-machine.mp4) | Rowing Machine | Full body & cardio | machine | beginner | 5s |
| [`bodyweight-jump-squat`](media/video/bodyweight-jump-squat.mp4) | Bodyweight Squat Jump | Full body & cardio | bodyweight | beginner | 4.3s |
| [`barbell-thruster`](media/video/barbell-thruster.mp4) | Barbell Thruster | Full body & cardio | barbell | advanced | 4.3s |

</details>

## ✅ Verify your download

```bash
node scripts/validate-library.mjs      # Node 18+, no install
# or only the checksums:
shasum -a 256 -c media/SHA256SUMS      # macOS
sha256sum -c media/SHA256SUMS          # Linux
```

## 🌱 More videos coming

This is just the start. If the library proves useful to the community, we'll keep producing and adding more exercises.

Want that to happen? ⭐ Star the repo and [open an issue](https://github.com/namnq/workout-free-videos/issues/new) naming the exercises you'd like next. The most requested ones get created first.

## 🤝 Contributing

Fixes to cues and new translations are welcome:

1. Edit `data/exercises.json`
2. Run `node scripts/validate-library.mjs`
3. Open a pull request

Ids and slugs are stable: don't rename them, add new entries instead. New media must be your own original work (free of third-party rights) and released under CC0 1.0.

## ⚠️ Disclaimer

Cues are short coaching reminders, not medical advice. Anyone with pain or an injury should check with a qualified professional. `jointStress` is a hint for filtering, not a diagnosis.

## 🔍 Provenance & Rights Notice

- **Synthetic (AI-generated) media**: All exercise clips in this repository are synthetically generated and manually reviewed for movement accuracy. No real or identifiable people appear in the videos (no model releases or personal likeness rights involved), and clips contain no third-party logos or watermarks.
- **CC0 scope**: Under [CC0 1.0 Universal](LICENSE), the author waives all rights they hold in the videos, structured data, and code to the fullest extent permitted by law, provided as-is without warranties regarding third-party rights. Commercial users should evaluate compliance under their own jurisdiction.
- **Takedown requests**: If you believe any clip or text unintentionally infringes third-party rights, please [open an issue](https://github.com/namnq/workout-free-videos/issues/new) and it will be reviewed and removed promptly.

## 📄 License

Everything in this repo (videos, data and code) is dedicated to the public domain under [CC0 1.0 Universal](LICENSE).
Use it for anything, including commercial apps. Edit it, redistribute it. No credit or permission needed.

<div align="center">
<sub>If this saved you time, a ⭐ helps others find it.</sub>
</div>
