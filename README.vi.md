<div align="center">

<a href="README.md">English</a> · <b>Tiếng Việt</b> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.es.md">Español</a>

# 🏋️ Workout Free Videos

**143 video bài tập gym lặp liền miễn phí, kèm dữ liệu có cấu trúc, dùng ngay cho mọi app thể hình.**

[![License: CC0-1.0](https://img.shields.io/badge/license-CC0_1.0-blue.svg)](LICENSE)
[![Version](https://img.shields.io/github/v/tag/namnq/workout-free-videos?label=version)](https://github.com/namnq/workout-free-videos/tags)
[![Validate](https://github.com/namnq/workout-free-videos/actions/workflows/validate-library.yml/badge.svg)](https://github.com/namnq/workout-free-videos/actions/workflows/validate-library.yml)
![Exercises](https://img.shields.io/badge/exercises-143-orange.svg)
![Video](https://img.shields.io/badge/video-720p_MP4-red.svg)

[**Xem demo**](https://galaxy-fitness.com/) ·
[Bắt đầu nhanh](#-bắt-đầu-nhanh) ·
[Định dạng dữ liệu](#-định-dạng-dữ-liệu) ·
[Danh sách bài tập](#-danh-sách-bài-tập) ·
[Thêm video](#-sắp-có-thêm-video) ·
[Đóng góp](#-đóng-góp)

</div>

---

## ✨ Tính năng

- **143 bài tập**: sức mạnh, linh hoạt và phục hồi, bao phủ 28 nhóm cơ
- **Video tối ưu cho web**: MP4 H.264 1280×720, lặp liền 3–13 giây, không tiếng, `faststart` nên vừa tải vừa phát
- **Dữ liệu có cấu trúc**: JSON + CSV gồm nhóm cơ, dụng cụ, cấp độ, khớp cần lưu ý và 3 gợi ý kỹ thuật cho mỗi bài
- **8 ngôn ngữ**: tên bài và gợi ý kỹ thuật bằng tiếng Anh, Đức, Tây Ban Nha, Pháp, Ý, Nhật, Hàn, Trung (tên nhóm cơ và dụng cụ có thêm tiếng Việt)
- **Nhẹ**: tổng cộng ~59 MB, kèm checksum SHA-256
- **Public domain**: dùng ở bất cứ đâu, kể cả app thương mại, không cần ghi nguồn

Đây chính là các clip dùng trong app lên lịch tập GymPlan, được chia sẻ cho cộng đồng.

> [!NOTE]
> Từng động tác đều được rà soát và chỉnh sửa thủ công, từng bài một, để video và gợi ý kỹ thuật đúng kỹ thuật nhất có thể.

## 🚀 Bắt đầu nhanh

**Nhúng trực tiếp qua jsDelivr** (CDN miễn phí, không cần hosting). Hãy ghim theo tag phiên bản để file không bị đổi bất ngờ:

```
https://cdn.jsdelivr.net/gh/namnq/workout-free-videos@v2.2.0/data/exercises.json
https://cdn.jsdelivr.net/gh/namnq/workout-free-videos@v2.2.0/media/video/barbell-back-squat.mp4
```

**Hiển thị clip:**

```html
<video src="media/video/barbell-back-squat.mp4" autoplay muted loop playsinline></video>
```

> [!TIP]
> Cần `muted` + `playsinline` để video tự phát trên iOS và hầu hết trình duyệt.

**Truy vấn dữ liệu (JavaScript):**

```js
const base = 'https://cdn.jsdelivr.net/gh/namnq/workout-free-videos@v2.2.0/';
const exercises = await fetch(base + 'data/exercises.json').then((r) => r.json());

// Bài tập tại nhà cho người mới: tạ đơn, ghế hoặc không dụng cụ, không nặng cho đầu gối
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

**Tải toàn bộ về máy:**

```bash
git clone https://github.com/namnq/workout-free-videos.git
```

> [!NOTE]
> Nếu app có lượng truy cập thật, hãy chép file sang kho lưu trữ của bạn (S3, R2, server riêng) thay vì nhúng trực tiếp.

## 📁 Cấu trúc thư mục

```
data/
  exercises.json         bản ghi đầy đủ (mỗi bài tập một object)
  exercises.csv          bảng phẳng, chỉ tiếng Anh, danh sách nối bằng "|"
  muscles.json           mã nhóm cơ -> { region, label: { en, vi } }
  equipment.json         mã dụng cụ -> { label: { en, vi } }
media/
  video/<slug>.mp4
  SHA256SUMS             checksum của mọi file media
scripts/
  validate-library.mjs   kiểm tra dữ liệu, file và checksum
index.html               trang duyệt clip, mở trực tiếp trên máy
```

## 📋 Định dạng dữ liệu

```jsonc
{
  "id": "c01",                       // id cố định, không bao giờ dùng lại
  "slug": "dumbbell-bench-press",    // tên file video
  "name": "Dumbbell Bench Press",
  "primaryMuscle": "chest",          // mã trong muscles.json
  "secondaryMuscles": ["triceps", "shoulders"],
  "region": "upper",                 // upper | core | lower | mobility
  "equipment": ["dumbbell", "bench"],// mã trong equipment.json, cần đủ tất cả
  "level": "beginner",               // beginner | intermediate | advanced
  "type": "compound",                // compound | isolation | mobility | recovery
  "jointStress": ["shoulder"],       // knee | lowBack | shoulder | wrist: bỏ qua nếu khớp đó đang đau
  "gear": ["equipment.dumbbell", "accessory.gloves"], // sản phẩm hữu ích, "<nhóm>.<món>"
  "cues": ["Press from mid-chest ...", "...", "..."],
  "overview": "A close variation of the barbell bench press ...",
  "instructions": ["Lift the dumbbells from the floor ...", "..."],
  "tips": ["Stop just short of locking your elbows ...", "..."],
  "translations": { "de": { "name": "...", "cues": ["..."] }, "es": {}, "fr": {}, "it": {}, "ja": {}, "ko": {}, "zh": {} },
  "video":  { "path": "media/video/dumbbell-bench-press.mp4", "bytes": 512345, "sha256": "...", "width": 1280, "height": 720, "durationSec": 7.5 }
}
```

## 🗂 Danh sách bài tập

<details>
<summary><b>Xem đủ 143 bài tập</b></summary>

| Slug | Bài tập | Nhóm cơ | Dụng cụ | Cấp độ | Độ dài |
|---|---|---|---|---|---|
| [`dumbbell-bench-press`](media/video/dumbbell-bench-press.mp4) | Dumbbell Bench Press | Ngực | Tạ đơn, Ghế tập | Cơ bản | 7.5s |
| [`incline-bench-press`](media/video/incline-bench-press.mp4) | Incline Bench Press | Ngực | Tạ đòn & giá, Ghế tập | Trung bình | 8s |
| [`exercise-ball-dumbbell-bench-press`](media/video/exercise-ball-dumbbell-bench-press.mp4) | Stability Ball Dumbbell Press | Ngực | Tạ đơn, Bóng tập | Trung bình | 8s |
| [`chest-dip`](media/video/chest-dip.mp4) | Chest Dip | Ngực | Xà kép | Trung bình | 7.7s |
| [`barbell-bench-press`](media/video/barbell-bench-press.mp4) | Barbell Bench Press | Ngực | Tạ đòn & giá, Ghế tập | Trung bình | 5.7s |
| [`push-up`](media/video/push-up.mp4) | Push-Up | Ngực | Không dụng cụ | Cơ bản | 6.7s |
| [`pec-dec`](media/video/pec-dec.mp4) | Pec Deck Fly | Ngực | Máy tập | Cơ bản | 4.3s |
| [`dumbbell-flys`](media/video/dumbbell-flys.mp4) | Dumbbell Fly | Ngực | Tạ đơn, Ghế tập | Cơ bản | 5s |
| [`incline-dumbbell-bench-press`](media/video/incline-dumbbell-bench-press.mp4) | Incline Dumbbell Bench Press | Ngực | Tạ đơn, Ghế tập | Cơ bản | 5s |
| [`cable-crossovers-bent-over`](media/video/cable-crossovers-bent-over.mp4) | Cable Crossover | Ngực | Máy cáp | Cơ bản | 4.2s |
| [`military-press`](media/video/military-press.mp4) | Overhead Press | Vai | Tạ đòn & giá | Trung bình | 8s |
| [`dumbbell-lateral-raise`](media/video/dumbbell-lateral-raise.mp4) | Dumbbell Lateral Raise | Vai | Tạ đơn | Cơ bản | 6.8s |
| [`bent-over-low-pulley-rear-delt-fly`](media/video/bent-over-low-pulley-rear-delt-fly.mp4) | Cable Rear Delt Fly | Vai | Máy cáp | Trung bình | 8s |
| [`seated-arnold-press`](media/video/seated-arnold-press.mp4) | Seated Arnold Press | Vai | Tạ đơn, Ghế tập | Trung bình | 6.5s |
| [`cable-face-pull`](media/video/cable-face-pull.mp4) | Cable Face Pull | Vai | Máy cáp | Cơ bản | 6.5s |
| [`dumbbell-front-raise`](media/video/dumbbell-front-raise.mp4) | Dumbbell Front Raise | Vai | Tạ đơn | Cơ bản | 4.3s |
| [`two-arm-cable-lateral-raise`](media/video/two-arm-cable-lateral-raise.mp4) | Cable Lateral Raise | Vai | Máy cáp | Cơ bản | 4s |
| [`seated-dumbbell-press`](media/video/seated-dumbbell-press.mp4) | Seated Dumbbell Shoulder Press | Vai | Tạ đơn, Ghế tập | Cơ bản | 4.5s |
| [`machine-reverse-fly`](media/video/machine-reverse-fly.mp4) | Machine Reverse Fly | Vai sau | Máy tập | Cơ bản | 7.7s |
| [`bent-over-dumbbell-reverse-fly`](media/video/bent-over-dumbbell-reverse-fly.mp4) | Bent-Over Dumbbell Reverse Fly | Vai sau | Tạ đơn | Cơ bản | 4.5s |
| [`dumbbell-reverse-fly-on-incline-bench`](media/video/dumbbell-reverse-fly-on-incline-bench.mp4) | Incline Dumbbell Reverse Fly | Vai sau | Tạ đơn, Ghế tập | Cơ bản | 4.8s |
| [`cable-external-rotation`](media/video/cable-external-rotation.mp4) | Cable External Rotation | Chóp xoay vai | Máy cáp | Cơ bản | 8s |
| [`cable-internal-rotation`](media/video/cable-internal-rotation.mp4) | Cable Internal Rotation | Chóp xoay vai | Máy cáp | Cơ bản | 4.5s |
| [`bench-supported-dumbbell-external-rotation`](media/video/bench-supported-dumbbell-external-rotation.mp4) | Bench-Supported Dumbbell External Rotation | Chóp xoay vai | Tạ đơn, Ghế tập | Cơ bản | 6.8s |
| [`close-grip-bench-press`](media/video/close-grip-bench-press.mp4) | Close-Grip Bench Press | Tay sau | Tạ đòn & giá, Ghế tập | Trung bình | 8s |
| [`ez-bar-skullcrusher`](media/video/ez-bar-skullcrusher.mp4) | EZ Bar Skullcrusher | Tay sau | Đòn EZ, Ghế tập | Trung bình | 7s |
| [`weighted-tricep-dips`](media/video/weighted-tricep-dips.mp4) | Weighted Tricep Dip | Tay sau | Xà kép | Nâng cao | 4.7s |
| [`cable-tricep-extension-with-v-bar`](media/video/cable-tricep-extension-with-v-bar.mp4) | V-Bar Tricep Pushdown | Tay sau | Máy cáp | Cơ bản | 7.7s |
| [`two-arm-dumbbell-extension`](media/video/two-arm-dumbbell-extension.mp4) | Seated Overhead Dumbbell Extension | Tay sau | Tạ đơn, Ghế tập | Cơ bản | 4.3s |
| [`tricep-bench-dip`](media/video/tricep-bench-dip.mp4) | Bench Dip | Tay sau | Ghế tập | Cơ bản | 4.3s |
| [`one-arm-cable-extension`](media/video/one-arm-cable-extension.mp4) | Single-Arm Cable Tricep Extension | Tay sau | Máy cáp | Cơ bản | 4.8s |
| [`tricep-kickback`](media/video/tricep-kickback.mp4) | Dumbbell Tricep Kickback | Tay sau | Tạ đơn, Ghế tập | Cơ bản | 4.8s |
| [`standing-barbell-curl`](media/video/standing-barbell-curl.mp4) | Standing Barbell Curl | Tay trước | Tạ đòn & giá | Cơ bản | 8s |
| [`incline-dumbbell-curl`](media/video/incline-dumbbell-curl.mp4) | Incline Dumbbell Curl | Tay trước | Tạ đơn, Ghế tập | Trung bình | 8s |
| [`dumbbell-hammer-preacher-curl`](media/video/dumbbell-hammer-preacher-curl.mp4) | Hammer Preacher Curl | Tay trước | Tạ đơn, Ghế tập | Trung bình | 7.7s |
| [`standing-hammer-curl`](media/video/standing-hammer-curl.mp4) | Standing Hammer Curl | Tay trước | Tạ đơn | Cơ bản | 5s |
| [`ez-bar-preacher-curl`](media/video/ez-bar-preacher-curl.mp4) | EZ Bar Preacher Curl | Tay trước | Đòn EZ, Ghế tập | Cơ bản | 4.5s |
| [`cable-curl`](media/video/cable-curl.mp4) | Standing Cable Curl | Tay trước | Máy cáp | Cơ bản | 4.2s |
| [`alternating-standing-dumbbell-curl`](media/video/alternating-standing-dumbbell-curl.mp4) | Alternating Dumbbell Curl | Tay trước | Tạ đơn | Cơ bản | 4.8s |
| [`concentration-curl`](media/video/concentration-curl.mp4) | Concentration Curl | Tay trước | Tạ đơn, Ghế tập | Cơ bản | 4.5s |
| [`seated-barbell-wrist-curl`](media/video/seated-barbell-wrist-curl.mp4) | Seated Wrist Curl | Cẳng tay | Tạ đòn & giá, Ghế tập | Cơ bản | 8s |
| [`reverse-grip-barbell-curl`](media/video/reverse-grip-barbell-curl.mp4) | Reverse-Grip EZ Curl | Cẳng tay | Đòn EZ | Trung bình | 8s |
| [`plate-pinch-carry`](media/video/plate-pinch-carry.mp4) | Plate Pinch Carry | Cẳng tay | Bánh tạ | Cơ bản | 8s |
| [`farmers-walk`](media/video/farmers-walk.mp4) | Dumbbell Farmer's Carry | Cẳng tay | Tạ đơn | Cơ bản | 6.5s |
| [`reverse-barbell-wrist-curl`](media/video/reverse-barbell-wrist-curl.mp4) | Reverse Barbell Wrist Curl | Cẳng tay | Tạ đòn & giá, Ghế tập | Cơ bản | 4s |
| [`dumbbell-wrist-curl`](media/video/dumbbell-wrist-curl.mp4) | Seated Dumbbell Wrist Curl | Cẳng tay | Tạ đơn, Ghế tập | Cơ bản | 6.8s |
| [`barbell-shrug`](media/video/barbell-shrug.mp4) | Barbell Shrug | Cơ thang | Tạ đòn & giá | Cơ bản | 6.3s |
| [`dumbbell-shrug`](media/video/dumbbell-shrug.mp4) | Dumbbell Shrug | Cơ thang | Tạ đơn | Cơ bản | 8s |
| [`barbell-upright-row`](media/video/barbell-upright-row.mp4) | Barbell Upright Row | Cơ thang | Tạ đòn & giá | Trung bình | 4.3s |
| [`cable-shrug`](media/video/cable-shrug.mp4) | Cable Shrug | Cơ thang | Máy cáp | Cơ bản | 4.5s |
| [`machine-shrug`](media/video/machine-shrug.mp4) | Machine Shrug | Cơ thang | Máy tập | Cơ bản | 4.5s |
| [`behind-the-back-barbell-shrug`](media/video/behind-the-back-barbell-shrug.mp4) | Behind-the-Back Barbell Shrug | Cơ thang | Tạ đòn & giá | Cơ bản | 6.8s |
| [`seated-cable-row`](media/video/seated-cable-row.mp4) | Seated Cable Row | Lưng trên | Máy cáp | Cơ bản | 7.3s |
| [`machine-t-bar-row`](media/video/machine-t-bar-row.mp4) | Chest-Supported T-Bar Row | Lưng trên | Máy tập | Cơ bản | 7.2s |
| [`bent-over-row`](media/video/bent-over-row.mp4) | Barbell Bent-Over Row | Lưng trên | Tạ đòn & giá | Trung bình | 8s |
| [`chest-supported-dumbbell-row`](media/video/chest-supported-dumbbell-row.mp4) | Chest-Supported Dumbbell Row | Lưng trên | Tạ đơn, Ghế tập | Cơ bản | 5.7s |
| [`high-inverted-row`](media/video/high-inverted-row.mp4) | Inverted Row | Lưng trên | Tạ đòn & giá | Cơ bản | 4.8s |
| [`pendlay-row`](media/video/pendlay-row.mp4) | Pendlay Row | Lưng trên | Tạ đòn & giá | Trung bình | 4.5s |
| [`tripod-dumbbell-row`](media/video/tripod-dumbbell-row.mp4) | Single-Arm Dumbbell Row | Lưng trên | Tạ đơn, Ghế tập | Cơ bản | 6.5s |
| [`bent-over-dumbbell-row`](media/video/bent-over-dumbbell-row.mp4) | Bent-Over Dumbbell Row | Lưng giữa | Tạ đơn | Cơ bản | 6s |
| [`machine-row`](media/video/machine-row.mp4) | Seated Machine Row | Lưng giữa | Máy tập | Cơ bản | 9.3s |
| [`seated-high-cable-row`](media/video/seated-high-cable-row.mp4) | Seated High Cable Row | Lưng giữa | Máy cáp, Ghế tập | Cơ bản | 6.8s |
| [`lat-pull-down`](media/video/lat-pull-down.mp4) | Lat Pulldown | Xô | Máy cáp | Cơ bản | 8s |
| [`wide-grip-pull-up`](media/video/wide-grip-pull-up.mp4) | Wide-Grip Pull-Up | Xô | Xà đơn | Trung bình | 5.8s |
| [`straight-arm-lat-pull-down`](media/video/straight-arm-lat-pull-down.mp4) | Straight-Arm Pulldown | Xô | Máy cáp | Trung bình | 8s |
| [`chin-up`](media/video/chin-up.mp4) | Chin-Up | Xô | Xà đơn | Cơ bản | 4.7s |
| [`v-bar-pull-down`](media/video/v-bar-pull-down.mp4) | V-Bar Lat Pulldown | Xô | Máy cáp | Cơ bản | 6.5s |
| [`reverse-grip-lat-pull-down`](media/video/reverse-grip-lat-pull-down.mp4) | Underhand Lat Pulldown | Xô | Máy cáp | Cơ bản | 6.5s |
| [`lying-cable-pullover`](media/video/lying-cable-pullover.mp4) | Lying Cable Pullover | Xô | Máy cáp, Ghế tập | Trung bình | 8s |
| [`superman`](media/video/superman.mp4) | Superman | Lưng dưới | Không dụng cụ | Cơ bản | 8s |
| [`smith-machine-deadlift`](media/video/smith-machine-deadlift.mp4) | Smith Machine Deadlift | Lưng dưới | Máy tập | Trung bình | 7.7s |
| [`90-90-hip-crossover`](media/video/90-90-hip-crossover.mp4) | 90/90 Hip Crossover | Lưng dưới | Không dụng cụ | Cơ bản | 4.5s |
| [`rollover-into-v-sits`](media/video/rollover-into-v-sits.mp4) | Rollover Into V-Sit | Lưng dưới | Không dụng cụ | Cơ bản | 6.8s |
| [`sit-up`](media/video/sit-up.mp4) | Sit-Up | Bụng | Không dụng cụ | Cơ bản | 5s |
| [`lying-floor-leg-raise`](media/video/lying-floor-leg-raise.mp4) | Lying Leg Raise | Bụng | Không dụng cụ | Cơ bản | 8s |
| [`weighted-crunch`](media/video/weighted-crunch.mp4) | Weighted Plate Crunch | Bụng | Bánh tạ | Trung bình | 8s |
| [`cable-crunch`](media/video/cable-crunch.mp4) | Kneeling Cable Crunch | Bụng | Máy cáp | Cơ bản | 6.7s |
| [`abdominal-barbell-rollouts`](media/video/abdominal-barbell-rollouts.mp4) | Barbell Ab Rollout | Bụng | Tạ đòn & giá | Trung bình | 8s |
| [`dead-bug`](media/video/dead-bug.mp4) | Dead Bug | Bụng | Không dụng cụ | Trung bình | 4.7s |
| [`tall-kneeling-cable-lift`](media/video/tall-kneeling-cable-lift.mp4) | Kneeling Cable Lift | Liên sườn | Máy cáp | Cơ bản | 8s |
| [`tall-kneeling-cable-chop`](media/video/tall-kneeling-cable-chop.mp4) | Kneeling Cable Chop | Liên sườn | Máy cáp | Trung bình | 8s |
| [`split-stance-cable-lift`](media/video/split-stance-cable-lift.mp4) | Split-Stance Cable Lift | Liên sườn | Máy cáp | Trung bình | 8s |
| [`side-plank-with-hip-dip`](media/video/side-plank-with-hip-dip.mp4) | Side Plank with Hip Dip | Liên sườn | Không dụng cụ | Cơ bản | 4s |
| [`dumbbell-side-bends`](media/video/dumbbell-side-bends.mp4) | Dumbbell Side Bend | Liên sườn | Tạ đơn | Cơ bản | 4.5s |
| [`low-wood-chop`](media/video/low-wood-chop.mp4) | Low Cable Wood Chop | Liên sườn | Máy cáp | Cơ bản | 4.5s |
| [`barbell-hip-thrust`](media/video/barbell-hip-thrust.mp4) | Barbell Hip Thrust | Mông | Tạ đòn & giá, Ghế tập | Trung bình | 7s |
| [`hyperextension`](media/video/hyperextension.mp4) | Back Extension | Mông | Máy tập | Cơ bản | 8s |
| [`good-mornings`](media/video/good-mornings.mp4) | Good Morning | Mông | Tạ đòn & giá | Nâng cao | 8s |
| [`bodyweight-glute-bridge`](media/video/bodyweight-glute-bridge.mp4) | Glute Bridge | Mông | Không dụng cụ | Cơ bản | 6.5s |
| [`curtsy-lunge`](media/video/curtsy-lunge.mp4) | Curtsy Lunge | Mông | Không dụng cụ | Cơ bản | 5.7s |
| [`glute-kick-back`](media/video/glute-kick-back.mp4) | Quadruped Glute Kickback | Mông | Không dụng cụ | Cơ bản | 4.5s |
| [`cable-glute-kickback`](media/video/cable-glute-kickback.mp4) | Cable Glute Kickback | Mông | Máy cáp | Cơ bản | 6.8s |
| [`barbell-back-squat`](media/video/barbell-back-squat.mp4) | Barbell Back Squat | Đùi trước | Tạ đòn & giá | Trung bình | 8s |
| [`leg-press`](media/video/leg-press.mp4) | Leg Press | Đùi trước | Máy tập | Cơ bản | 8s |
| [`machine-hack-squat`](media/video/machine-hack-squat.mp4) | Hack Squat | Đùi trước | Máy tập | Trung bình | 8s |
| [`exercise-ball-wall-squat`](media/video/exercise-ball-wall-squat.mp4) | Stability Ball Wall Squat | Đùi trước | Bóng tập | Cơ bản | 8s |
| [`front-squat`](media/video/front-squat.mp4) | Barbell Front Squat | Đùi trước | Tạ đòn & giá | Trung bình | 6.8s |
| [`leg-extension`](media/video/leg-extension.mp4) | Leg Extension | Đùi trước | Máy tập | Cơ bản | 5s |
| [`dumbbell-goblet-squat`](media/video/dumbbell-goblet-squat.mp4) | Dumbbell Goblet Squat | Đùi trước | Tạ đơn | Cơ bản | 4.2s |
| [`bulgarian-split-squat`](media/video/bulgarian-split-squat.mp4) | Dumbbell Bulgarian Split Squat | Đùi trước | Tạ đơn, Ghế tập | Trung bình | 5.5s |
| [`dumbbell-walking-lunge`](media/video/dumbbell-walking-lunge.mp4) | Dumbbell Walking Lunge | Đùi trước | Tạ đơn | Nâng cao | 12.7s |
| [`stiff-leg-deadlift`](media/video/stiff-leg-deadlift.mp4) | Stiff-Leg Deadlift | Đùi sau | Tạ đòn & giá | Trung bình | 8s |
| [`seated-leg-curl`](media/video/seated-leg-curl.mp4) | Seated Leg Curl | Đùi sau | Máy tập | Cơ bản | 6.8s |
| [`exercise-ball-leg-curl`](media/video/exercise-ball-leg-curl.mp4) | Stability Ball Leg Curl | Đùi sau | Bóng tập | Cơ bản | 8s |
| [`nordic-hamstring-curl`](media/video/nordic-hamstring-curl.mp4) | Nordic Hamstring Curl | Đùi sau | Không dụng cụ | Nâng cao | 8s |
| [`deadlifts`](media/video/deadlifts.mp4) | Barbell Deadlift | Đùi sau | Tạ đòn & giá | Trung bình | 10.2s |
| [`leg-curl`](media/video/leg-curl.mp4) | Lying Leg Curl | Đùi sau | Máy tập | Cơ bản | 7.3s |
| [`glute-ham-raise`](media/video/glute-ham-raise.mp4) | Glute-Ham Raise | Đùi sau | Máy tập | Trung bình | 6.5s |
| [`dumbbell-stiff-leg-deadlift`](media/video/dumbbell-stiff-leg-deadlift.mp4) | Dumbbell Stiff-Leg Deadlift | Đùi sau | Tạ đơn | Cơ bản | 8.3s |
| [`dumbbell-romanian-deadlift`](media/video/dumbbell-romanian-deadlift.mp4) | Dumbbell Romanian Deadlift | Đùi sau | Tạ đơn | Cơ bản | 9.3s |
| [`hip-adduction-machine`](media/video/hip-adduction-machine.mp4) | Hip Adduction Machine | Đùi trong | Máy tập | Cơ bản | 8s |
| [`alternating-lateral-lunge-with-overhead-reach`](media/video/alternating-lateral-lunge-with-overhead-reach.mp4) | Lateral Lunge with Reach | Đùi trong | Không dụng cụ | Cơ bản | 8s |
| [`deep-squat-prying`](media/video/deep-squat-prying.mp4) | Deep Squat Pry | Đùi trong | Không dụng cụ | Cơ bản | 8s |
| [`cable-hip-adduction`](media/video/cable-hip-adduction.mp4) | Cable Hip Adduction | Đùi trong | Máy cáp | Cơ bản | 4.8s |
| [`rocking-frog-stretch`](media/video/rocking-frog-stretch.mp4) | Rocking Frog Stretch | Đùi trong | Không dụng cụ | Cơ bản | 6.5s |
| [`adductor-foam-rolling`](media/video/adductor-foam-rolling.mp4) | Adductor Foam Rolling | Đùi trong | Con lăn | Cơ bản | 5.7s |
| [`cable-hip-abduction`](media/video/cable-hip-abduction.mp4) | Cable Hip Abduction | Hông ngoài | Máy cáp | Cơ bản | 8s |
| [`hip-abduction-machine`](media/video/hip-abduction-machine.mp4) | Hip Abduction Machine | Hông ngoài | Máy tập | Cơ bản | 5.7s |
| [`standing-machine-calf-raise`](media/video/standing-machine-calf-raise.mp4) | Standing Calf Raise | Bắp chân | Máy tập | Cơ bản | 8s |
| [`seated-calf-raise`](media/video/seated-calf-raise.mp4) | Seated Calf Raise | Bắp chân | Máy tập | Cơ bản | 5.5s |
| [`45-degree-leg-press-calf-raise`](media/video/45-degree-leg-press-calf-raise.mp4) | Leg Press Calf Raise | Bắp chân | Máy tập | Cơ bản | 8s |
| [`bodyweight-standing-calf-raise`](media/video/bodyweight-standing-calf-raise.mp4) | Bodyweight Standing Calf Raise | Bắp chân | Không dụng cụ | Cơ bản | 3s |
| [`seated-dumbbell-calf-raise`](media/video/seated-dumbbell-calf-raise.mp4) | Seated Dumbbell Calf Raise | Bắp chân | Tạ đơn, Ghế tập | Cơ bản | 3.8s |
| [`donkey-calf-raise`](media/video/donkey-calf-raise.mp4) | Donkey Calf Raise | Bắp chân | Ghế tập | Cơ bản | 4.3s |
| [`45-degree-toe-raise`](media/video/45-degree-toe-raise.mp4) | 45-Degree Toe Raise | Cơ chày trước | Máy tập | Cơ bản | 3.8s |
| [`knee-break-ankle-mobilization`](media/video/knee-break-ankle-mobilization.mp4) | Knee-Break Ankle Mobilization | Cơ chày trước | Bánh tạ | Cơ bản | 5s |
| [`foam-rolling-anterior-calf`](media/video/foam-rolling-anterior-calf.mp4) | Anterior Calf Foam Rolling | Cơ chày trước | Con lăn | Cơ bản | 6s |
| [`cradle-walk`](media/video/cradle-walk.mp4) | Cradle Walk | Gập hông | Không dụng cụ | Cơ bản | 8s |
| [`fire-hydrant-circles`](media/video/fire-hydrant-circles.mp4) | Fire Hydrant Circles | Gập hông | Không dụng cụ | Cơ bản | 6.8s |
| [`kneeling-posterior-hip-capsule-mobilization`](media/video/kneeling-posterior-hip-capsule-mobilization.mp4) | Kneeling Hip Capsule Mobilization | Gập hông | Không dụng cụ | Cơ bản | 6.5s |
| [`cradle-walk-to-forward-lunge`](media/video/cradle-walk-to-forward-lunge.mp4) | Cradle Walk to Forward Lunge | Gập hông | Không dụng cụ | Cơ bản | 10.8s |
| [`foam-rolling-hip-flexor`](media/video/foam-rolling-hip-flexor.mp4) | Hip Flexor Foam Rolling | Gập hông | Con lăn | Cơ bản | 4.5s |
| [`hip-flexor-lacrosse-ball`](media/video/hip-flexor-lacrosse-ball.mp4) | Hip Flexor Lacrosse Ball Release | Gập hông | Bóng massage | Trung bình | 7.3s |
| [`it-band-foam-rolling`](media/video/it-band-foam-rolling.mp4) | IT Band Foam Rolling | Dải chậu chày | Con lăn | Cơ bản | 8s |
| [`neck-tiger-tail`](media/video/neck-tiger-tail.mp4) | Neck Release | Cổ | Con lăn | Cơ bản | 8s |
| [`palmar-fascia-lacrosse-ball`](media/video/palmar-fascia-lacrosse-ball.mp4) | Palm Release | Bàn tay | Bóng massage | Cơ bản | 8s |
| [`plantar-fascia-lacrosse-ball`](media/video/plantar-fascia-lacrosse-ball.mp4) | Plantar Fascia Release | Bàn chân | Bóng massage | Cơ bản | 8s |
| [`bench-t-spine-mobilization`](media/video/bench-t-spine-mobilization.mp4) | Bench T-Spine Mobilization | Cột sống ngực | Ghế tập | Cơ bản | 6.3s |
| [`quadruped-extension-rotation`](media/video/quadruped-extension-rotation.mp4) | Quadruped Thoracic Rotation | Cột sống ngực | Không dụng cụ | Cơ bản | 4.5s |
| [`foam-rolling-thoracic-spine`](media/video/foam-rolling-thoracic-spine.mp4) | Thoracic Spine Foam Rolling | Cột sống ngực | Con lăn | Cơ bản | 6.8s |
| [`concept-2-rowing-machine`](media/video/concept-2-rowing-machine.mp4) | Rowing Machine | Toàn thân & Cardio | Máy tập | Cơ bản | 5s |
| [`bodyweight-jump-squat`](media/video/bodyweight-jump-squat.mp4) | Bodyweight Squat Jump | Toàn thân & Cardio | Không dụng cụ | Cơ bản | 4.3s |
| [`barbell-thruster`](media/video/barbell-thruster.mp4) | Barbell Thruster | Toàn thân & Cardio | Tạ đòn & giá | Nâng cao | 4.3s |

</details>

## ✅ Kiểm tra bản tải về

```bash
node scripts/validate-library.mjs      # Node 18+, không cần cài gì
# hoặc chỉ kiểm tra checksum:
shasum -a 256 -c media/SHA256SUMS      # macOS
sha256sum -c media/SHA256SUMS          # Linux
```

## 🌱 Sắp có thêm video

Đây mới chỉ là khởi đầu. Nếu thư viện được cộng đồng đón nhận, chúng mình sẽ tiếp tục tạo và bổ sung thêm bài tập.

Muốn có thêm video? ⭐ Star repo và [mở issue](https://github.com/namnq/workout-free-videos/issues/new) ghi tên bài tập bạn muốn có. Bài nào được yêu cầu nhiều nhất sẽ được tạo trước.

## 🤝 Đóng góp

Rất hoan nghênh sửa gợi ý kỹ thuật và thêm bản dịch:

1. Sửa `data/exercises.json`
2. Chạy `node scripts/validate-library.mjs`
3. Mở pull request

Id và slug là cố định: đừng đổi tên, hãy thêm bản ghi mới. Video mới phải là sản phẩm của chính bạn (không vướng quyền bên thứ ba) và phát hành theo CC0 1.0.

## ⚠️ Lưu ý an toàn

Các gợi ý kỹ thuật chỉ là lời nhắc ngắn khi tập, không phải lời khuyên y tế. Người đang đau hoặc chấn thương nên hỏi ý kiến chuyên gia. `jointStress` là gợi ý để lọc bài, không phải chẩn đoán.

## 🔍 Nguồn gốc & Lưu ý bản quyền

- **Video tổng hợp (AI-generated)**: Toàn bộ clip trong repo được tạo tổng hợp bằng AI và kiểm duyệt thủ công từng bài để đảm bảo đúng kỹ thuật động tác. Không có người thật hay cá nhân nhận diện được xuất hiện trong video (không phát sinh quyền hình ảnh cá nhân / model release), và không chứa logo hay watermark của bên thứ ba.
- **Phạm vi CC0**: Theo [CC0 1.0 Universal](LICENSE), tác giả từ bỏ toàn bộ quyền mà mình nắm giữ đối với video, dữ liệu và code trong phạm vi tối đa pháp luật cho phép, cung cấp nguyên trạng và không bảo đảm đối với khiếu nại từ bên thứ ba. Đơn vị sử dụng thương mại nên tự đánh giá mức độ phù hợp theo pháp luật địa phương.
- **Yêu cầu gỡ bỏ (Takedown)**: Nếu bạn cho rằng bất kỳ video hoặc nội dung nào vô tình xâm phạm quyền của bên thứ ba, vui lòng [mở issue](https://github.com/namnq/workout-free-videos/issues/new) để chúng mình kiểm tra và gỡ bỏ kịp thời.

## 📄 Giấy phép

Toàn bộ repo (video, dữ liệu và code) được hiến tặng vào phạm vi công cộng (public domain) theo [CC0 1.0 Universal](LICENSE).
Dùng cho mọi mục đích, kể cả app thương mại. Được chỉnh sửa và phân phối lại. Không cần ghi nguồn, không cần xin phép.

<div align="center">
<sub>Nếu repo giúp bạn tiết kiệm thời gian, hãy tặng một ⭐ để người khác dễ tìm thấy.</sub>
</div>
