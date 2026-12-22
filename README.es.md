<div align="center">

<a href="README.md">English</a> · <a href="README.vi.md">Tiếng Việt</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.ja.md">日本語</a> · <b>Español</b>

# 🏋️ Workout Free Videos

**143 videos gratuitos de ejercicios de gimnasio en bucle, con datos estructurados: intégralos en cualquier app de fitness.**

[![License: CC0-1.0](https://img.shields.io/badge/license-CC0_1.0-blue.svg)](LICENSE)
[![Version](https://img.shields.io/github/v/tag/namnq/workout-free-videos?label=version)](https://github.com/namnq/workout-free-videos/tags)
[![Validate](https://github.com/namnq/workout-free-videos/actions/workflows/validate-library.yml/badge.svg)](https://github.com/namnq/workout-free-videos/actions/workflows/validate-library.yml)
![Exercises](https://img.shields.io/badge/exercises-143-orange.svg)
![Video](https://img.shields.io/badge/video-720p_MP4-red.svg)

[**Demo en vivo**](https://galaxy-fitness.com/) ·
[Inicio rápido](#-inicio-rápido) ·
[Formato de datos](#-formato-de-datos) ·
[Lista de ejercicios](#-lista-de-ejercicios) ·
[Más videos](#-próximamente-más-videos) ·
[Cómo contribuir](#-cómo-contribuir)

</div>

---

## ✨ Características

- **143 ejercicios**: fuerza, movilidad y recuperación para 28 grupos musculares
- **Video listo para la web**: MP4 H.264 a 1280×720, bucles continuos de 3–13 s, sin audio y con `faststart`, así que la reproducción empieza mientras se descarga
- **Datos estructurados**: JSON + CSV con músculos, equipamiento, nivel, articulaciones sensibles y 3 indicaciones técnicas por ejercicio
- **8 idiomas**: nombres e indicaciones en inglés, alemán, español, francés, italiano, japonés, coreano y chino (las etiquetas de músculos y equipamiento también en vietnamita)
- **Ligero**: unos 59 MB en total, con checksums SHA-256
- **Dominio público**: úsalo donde quieras, incluso en apps comerciales. No hace falta dar crédito

Son los mismos clips que usa el planificador de entrenamientos GymPlan, liberados para la comunidad.

> [!NOTE]
> Cada ejercicio se revisó y editó a mano, uno por uno, para que el video y las indicaciones muestren la técnica más correcta posible.

## 🚀 Inicio rápido

**Enlaza directamente desde jsDelivr** (CDN gratuita, sin necesidad de hosting). Fija una etiqueta de versión para que los archivos nunca cambien sin que lo sepas:

```
https://cdn.jsdelivr.net/gh/namnq/workout-free-videos@v2.2.0/data/exercises.json
https://cdn.jsdelivr.net/gh/namnq/workout-free-videos@v2.2.0/media/video/barbell-back-squat.mp4
```

**Muestra un clip:**

```html
<video src="media/video/barbell-back-squat.mp4" autoplay muted loop playsinline></video>
```

> [!TIP]
> `muted` + `playsinline` son obligatorios para la reproducción automática en iOS y en la mayoría de los navegadores.

**Consulta los datos (JavaScript):**

```js
const base = 'https://cdn.jsdelivr.net/gh/namnq/workout-free-videos@v2.2.0/';
const exercises = await fetch(base + 'data/exercises.json').then((r) => r.json());

// Rutina en casa para principiantes: mancuernas, banco o sin equipamiento, nada exigente para las rodillas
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

**Descárgalo todo:**

```bash
git clone https://github.com/namnq/workout-free-videos.git
```

> [!NOTE]
> Si tu app tiene tráfico real, copia los archivos a tu propio almacenamiento (S3, R2, tu servidor) en lugar de enlazarlos directamente.

## 📁 Estructura del proyecto

```
data/
  exercises.json         registros completos (un objeto por ejercicio)
  exercises.csv          tabla plana, solo en inglés, listas unidas con "|"
  muscles.json           clave de músculo -> { region, label: { en, vi } }
  equipment.json         clave de equipamiento -> { label: { en, vi } }
media/
  video/<slug>.mp4
  SHA256SUMS             checksums de cada archivo multimedia
scripts/
  validate-library.mjs   comprueba datos, archivos y checksums
index.html               galería navegable, ábrela en local
```

## 📋 Formato de datos

```jsonc
{
  "id": "c01",                       // id estable, nunca se reutiliza
  "slug": "dumbbell-bench-press",    // nombre del archivo de video
  "name": "Dumbbell Bench Press",
  "primaryMuscle": "chest",          // clave en muscles.json
  "secondaryMuscles": ["triceps", "shoulders"],
  "region": "upper",                 // upper | core | lower | mobility
  "equipment": ["dumbbell", "bench"],// claves en equipment.json, todas necesarias
  "level": "beginner",               // beginner | intermediate | advanced
  "type": "compound",                // compound | isolation | mobility | recovery
  "jointStress": ["shoulder"],       // knee | lowBack | shoulder | wrist: evítalo si esa articulación duele
  "gear": ["equipment.dumbbell", "accessory.gloves"], // productos útiles, "<grupo>.<artículo>"
  "cues": ["Press from mid-chest ...", "...", "..."],
  "overview": "A close variation of the barbell bench press ...",
  "instructions": ["Lift the dumbbells from the floor ...", "..."],
  "tips": ["Stop just short of locking your elbows ...", "..."],
  "translations": { "de": { "name": "...", "cues": ["..."] }, "es": {}, "fr": {}, "it": {}, "ja": {}, "ko": {}, "zh": {} },
  "video":  { "path": "media/video/dumbbell-bench-press.mp4", "bytes": 512345, "sha256": "...", "width": 1280, "height": 720, "durationSec": 7.5 }
}
```

## 🗂 Lista de ejercicios

<details>
<summary><b>Ver los 143 ejercicios</b></summary>

| Slug | Ejercicio | Músculo | Equipamiento | Nivel | Duración |
|---|---|---|---|---|---|
| [`dumbbell-bench-press`](media/video/dumbbell-bench-press.mp4) | Press de banca con mancuernas | Pecho | Mancuernas, Banco | Principiante | 7.5s |
| [`incline-bench-press`](media/video/incline-bench-press.mp4) | Press de banca inclinado | Pecho | Barra y rack, Banco | Intermedio | 8s |
| [`exercise-ball-dumbbell-bench-press`](media/video/exercise-ball-dumbbell-bench-press.mp4) | Press con mancuernas sobre fitball | Pecho | Mancuernas, Fitball | Intermedio | 8s |
| [`chest-dip`](media/video/chest-dip.mp4) | Fondos para pecho | Pecho | Paralelas | Intermedio | 7.7s |
| [`barbell-bench-press`](media/video/barbell-bench-press.mp4) | Press de banca con barra | Pecho | Barra y rack, Banco | Intermedio | 5.7s |
| [`push-up`](media/video/push-up.mp4) | Flexiones | Pecho | Peso corporal | Principiante | 6.7s |
| [`pec-dec`](media/video/pec-dec.mp4) | Aperturas en máquina Pec Deck | Pecho | Máquina | Principiante | 4.3s |
| [`dumbbell-flys`](media/video/dumbbell-flys.mp4) | Aperturas con mancuernas | Pecho | Mancuernas, Banco | Principiante | 5s |
| [`incline-dumbbell-bench-press`](media/video/incline-dumbbell-bench-press.mp4) | Press inclinado con mancuernas | Pecho | Mancuernas, Banco | Principiante | 5s |
| [`cable-crossovers-bent-over`](media/video/cable-crossovers-bent-over.mp4) | Cruce de poleas | Pecho | Polea | Principiante | 4.2s |
| [`military-press`](media/video/military-press.mp4) | Press militar | Hombros | Barra y rack | Intermedio | 8s |
| [`dumbbell-lateral-raise`](media/video/dumbbell-lateral-raise.mp4) | Elevaciones laterales con mancuernas | Hombros | Mancuernas | Principiante | 6.8s |
| [`bent-over-low-pulley-rear-delt-fly`](media/video/bent-over-low-pulley-rear-delt-fly.mp4) | Pájaros en polea | Hombros | Polea | Intermedio | 8s |
| [`seated-arnold-press`](media/video/seated-arnold-press.mp4) | Press Arnold sentado | Hombros | Mancuernas, Banco | Intermedio | 6.5s |
| [`cable-face-pull`](media/video/cable-face-pull.mp4) | Face Pull en polea | Hombros | Polea | Principiante | 6.5s |
| [`dumbbell-front-raise`](media/video/dumbbell-front-raise.mp4) | Elevación frontal con mancuernas | Hombros | Mancuernas | Principiante | 4.3s |
| [`two-arm-cable-lateral-raise`](media/video/two-arm-cable-lateral-raise.mp4) | Elevación lateral en polea | Hombros | Polea | Principiante | 4s |
| [`seated-dumbbell-press`](media/video/seated-dumbbell-press.mp4) | Press militar sentado con mancuernas | Hombros | Mancuernas, Banco | Principiante | 4.5s |
| [`machine-reverse-fly`](media/video/machine-reverse-fly.mp4) | Pájaros en máquina | Deltoides posterior | Máquina | Principiante | 7.7s |
| [`bent-over-dumbbell-reverse-fly`](media/video/bent-over-dumbbell-reverse-fly.mp4) | Pájaros inclinados con mancuernas | Deltoides posterior | Mancuernas | Principiante | 4.5s |
| [`dumbbell-reverse-fly-on-incline-bench`](media/video/dumbbell-reverse-fly-on-incline-bench.mp4) | Pájaros en banco inclinado con mancuernas | Deltoides posterior | Mancuernas, Banco | Principiante | 4.8s |
| [`cable-external-rotation`](media/video/cable-external-rotation.mp4) | Rotación externa en polea | Manguito rotador | Polea | Principiante | 8s |
| [`cable-internal-rotation`](media/video/cable-internal-rotation.mp4) | Rotación interna en polea | Manguito rotador | Polea | Principiante | 4.5s |
| [`bench-supported-dumbbell-external-rotation`](media/video/bench-supported-dumbbell-external-rotation.mp4) | Rotación externa con mancuerna apoyado en banco | Manguito rotador | Mancuernas, Banco | Principiante | 6.8s |
| [`close-grip-bench-press`](media/video/close-grip-bench-press.mp4) | Press de banca con agarre cerrado | Tríceps | Barra y rack, Banco | Intermedio | 8s |
| [`ez-bar-skullcrusher`](media/video/ez-bar-skullcrusher.mp4) | Rompecráneos con barra Z | Tríceps | Barra Z, Banco | Intermedio | 7s |
| [`weighted-tricep-dips`](media/video/weighted-tricep-dips.mp4) | Fondos de tríceps con lastre | Tríceps | Paralelas | Avanzado | 4.7s |
| [`cable-tricep-extension-with-v-bar`](media/video/cable-tricep-extension-with-v-bar.mp4) | Extensión de tríceps en polea con barra en V | Tríceps | Polea | Principiante | 7.7s |
| [`two-arm-dumbbell-extension`](media/video/two-arm-dumbbell-extension.mp4) | Extensión de tríceps sobre la cabeza con mancuerna | Tríceps | Mancuernas, Banco | Principiante | 4.3s |
| [`tricep-bench-dip`](media/video/tricep-bench-dip.mp4) | Fondos en banco | Tríceps | Banco | Principiante | 4.3s |
| [`one-arm-cable-extension`](media/video/one-arm-cable-extension.mp4) | Extensión de tríceps en polea a un brazo | Tríceps | Polea | Principiante | 4.8s |
| [`tricep-kickback`](media/video/tricep-kickback.mp4) | Patada de tríceps con mancuerna | Tríceps | Mancuernas, Banco | Principiante | 4.8s |
| [`standing-barbell-curl`](media/video/standing-barbell-curl.mp4) | Curl de bíceps con barra de pie | Bíceps | Barra y rack | Principiante | 8s |
| [`incline-dumbbell-curl`](media/video/incline-dumbbell-curl.mp4) | Curl con mancuernas en banco inclinado | Bíceps | Mancuernas, Banco | Intermedio | 8s |
| [`dumbbell-hammer-preacher-curl`](media/video/dumbbell-hammer-preacher-curl.mp4) | Curl martillo en banco predicador | Bíceps | Mancuernas, Banco | Intermedio | 7.7s |
| [`standing-hammer-curl`](media/video/standing-hammer-curl.mp4) | Curl martillo de pie | Bíceps | Mancuernas | Principiante | 5s |
| [`ez-bar-preacher-curl`](media/video/ez-bar-preacher-curl.mp4) | Curl predicador con barra Z | Bíceps | Barra Z, Banco | Principiante | 4.5s |
| [`cable-curl`](media/video/cable-curl.mp4) | Curl de bíceps en polea baja | Bíceps | Polea | Principiante | 4.2s |
| [`alternating-standing-dumbbell-curl`](media/video/alternating-standing-dumbbell-curl.mp4) | Curl alterno con mancuernas de pie | Bíceps | Mancuernas | Principiante | 4.8s |
| [`concentration-curl`](media/video/concentration-curl.mp4) | Curl concentrado | Bíceps | Mancuernas, Banco | Principiante | 4.5s |
| [`seated-barbell-wrist-curl`](media/video/seated-barbell-wrist-curl.mp4) | Curl de muñeca sentado | Antebrazos | Barra y rack, Banco | Principiante | 8s |
| [`reverse-grip-barbell-curl`](media/video/reverse-grip-barbell-curl.mp4) | Curl inverso con barra Z | Antebrazos | Barra Z | Intermedio | 8s |
| [`plate-pinch-carry`](media/video/plate-pinch-carry.mp4) | Paseo del granjero con discos | Antebrazos | Disco | Principiante | 8s |
| [`farmers-walk`](media/video/farmers-walk.mp4) | Paseo del granjero con mancuernas | Antebrazos | Mancuernas | Principiante | 6.5s |
| [`reverse-barbell-wrist-curl`](media/video/reverse-barbell-wrist-curl.mp4) | Curl de muñeca inverso con barra | Antebrazos | Barra y rack, Banco | Principiante | 4s |
| [`dumbbell-wrist-curl`](media/video/dumbbell-wrist-curl.mp4) | Curl de muñeca sentado con mancuernas | Antebrazos | Mancuernas, Banco | Principiante | 6.8s |
| [`barbell-shrug`](media/video/barbell-shrug.mp4) | Encogimientos con barra | Trapecios | Barra y rack | Principiante | 6.3s |
| [`dumbbell-shrug`](media/video/dumbbell-shrug.mp4) | Encogimientos con mancuernas | Trapecios | Mancuernas | Principiante | 8s |
| [`barbell-upright-row`](media/video/barbell-upright-row.mp4) | Remo al mentón con barra | Trapecios | Barra y rack | Intermedio | 4.3s |
| [`cable-shrug`](media/video/cable-shrug.mp4) | Encogimientos en polea | Trapecios | Polea | Principiante | 4.5s |
| [`machine-shrug`](media/video/machine-shrug.mp4) | Encogimientos en máquina | Trapecios | Máquina | Principiante | 4.5s |
| [`behind-the-back-barbell-shrug`](media/video/behind-the-back-barbell-shrug.mp4) | Encogimientos con barra tras la espalda | Trapecios | Barra y rack | Principiante | 6.8s |
| [`seated-cable-row`](media/video/seated-cable-row.mp4) | Remo sentado en polea | Espalda alta | Polea | Principiante | 7.3s |
| [`machine-t-bar-row`](media/video/machine-t-bar-row.mp4) | Remo en T con apoyo de pecho | Espalda alta | Máquina | Principiante | 7.2s |
| [`bent-over-row`](media/video/bent-over-row.mp4) | Remo con barra inclinado | Espalda alta | Barra y rack | Intermedio | 8s |
| [`chest-supported-dumbbell-row`](media/video/chest-supported-dumbbell-row.mp4) | Remo con mancuernas con apoyo en pecho | Espalda alta | Mancuernas, Banco | Principiante | 5.7s |
| [`high-inverted-row`](media/video/high-inverted-row.mp4) | Remo invertido | Espalda alta | Barra y rack | Principiante | 4.8s |
| [`pendlay-row`](media/video/pendlay-row.mp4) | Remo Pendlay | Espalda alta | Barra y rack | Intermedio | 4.5s |
| [`tripod-dumbbell-row`](media/video/tripod-dumbbell-row.mp4) | Remo con mancuerna a un brazo | Espalda alta | Mancuernas, Banco | Principiante | 6.5s |
| [`bent-over-dumbbell-row`](media/video/bent-over-dumbbell-row.mp4) | Remo inclinado con mancuernas | Espalda media | Mancuernas | Principiante | 6s |
| [`machine-row`](media/video/machine-row.mp4) | Remo sentado en máquina | Espalda media | Máquina | Principiante | 9.3s |
| [`seated-high-cable-row`](media/video/seated-high-cable-row.mp4) | Remo alto sentado en polea | Espalda media | Polea, Banco | Principiante | 6.8s |
| [`lat-pull-down`](media/video/lat-pull-down.mp4) | Jalón al pecho | Dorsales | Polea | Principiante | 8s |
| [`wide-grip-pull-up`](media/video/wide-grip-pull-up.mp4) | Dominadas con agarre ancho | Dorsales | Barra de dominadas | Intermedio | 5.8s |
| [`straight-arm-lat-pull-down`](media/video/straight-arm-lat-pull-down.mp4) | Jalón con brazos rectos | Dorsales | Polea | Intermedio | 8s |
| [`chin-up`](media/video/chin-up.mp4) | Dominadas supinas | Dorsales | Barra de dominadas | Principiante | 4.7s |
| [`v-bar-pull-down`](media/video/v-bar-pull-down.mp4) | Jalón al pecho con agarre en V | Dorsales | Polea | Principiante | 6.5s |
| [`reverse-grip-lat-pull-down`](media/video/reverse-grip-lat-pull-down.mp4) | Jalón al pecho con agarre supino | Dorsales | Polea | Principiante | 6.5s |
| [`lying-cable-pullover`](media/video/lying-cable-pullover.mp4) | Pullover tumbado en polea | Dorsales | Polea, Banco | Intermedio | 8s |
| [`superman`](media/video/superman.mp4) | Superman | Zona lumbar | Peso corporal | Principiante | 8s |
| [`smith-machine-deadlift`](media/video/smith-machine-deadlift.mp4) | Peso muerto en máquina Smith | Zona lumbar | Máquina | Intermedio | 7.7s |
| [`90-90-hip-crossover`](media/video/90-90-hip-crossover.mp4) | Rotación de cadera 90/90 en el suelo | Zona lumbar | Peso corporal | Principiante | 4.5s |
| [`rollover-into-v-sits`](media/video/rollover-into-v-sits.mp4) | Rodada hacia sentado en V | Zona lumbar | Peso corporal | Principiante | 6.8s |
| [`sit-up`](media/video/sit-up.mp4) | Abdominales | Abdominales | Peso corporal | Principiante | 5s |
| [`lying-floor-leg-raise`](media/video/lying-floor-leg-raise.mp4) | Elevación de piernas tumbado | Abdominales | Peso corporal | Principiante | 8s |
| [`weighted-crunch`](media/video/weighted-crunch.mp4) | Crunch con disco | Abdominales | Disco | Intermedio | 8s |
| [`cable-crunch`](media/video/cable-crunch.mp4) | Crunch de rodillas en polea | Abdominales | Polea | Principiante | 6.7s |
| [`abdominal-barbell-rollouts`](media/video/abdominal-barbell-rollouts.mp4) | Rueda abdominal con barra | Abdominales | Barra y rack | Intermedio | 8s |
| [`dead-bug`](media/video/dead-bug.mp4) | Bicho muerto (Dead Bug) | Abdominales | Peso corporal | Intermedio | 4.7s |
| [`tall-kneeling-cable-lift`](media/video/tall-kneeling-cable-lift.mp4) | Elevación en polea de rodillas | Oblicuos | Polea | Principiante | 8s |
| [`tall-kneeling-cable-chop`](media/video/tall-kneeling-cable-chop.mp4) | Leñador en polea de rodillas | Oblicuos | Polea | Intermedio | 8s |
| [`split-stance-cable-lift`](media/video/split-stance-cable-lift.mp4) | Elevación en polea en posición dividida | Oblicuos | Polea | Intermedio | 8s |
| [`side-plank-with-hip-dip`](media/video/side-plank-with-hip-dip.mp4) | Plancha lateral con descenso de cadera | Oblicuos | Peso corporal | Principiante | 4s |
| [`dumbbell-side-bends`](media/video/dumbbell-side-bends.mp4) | Flexión lateral con mancuerna | Oblicuos | Mancuernas | Principiante | 4.5s |
| [`low-wood-chop`](media/video/low-wood-chop.mp4) | Leñador en polea baja | Oblicuos | Polea | Principiante | 4.5s |
| [`barbell-hip-thrust`](media/video/barbell-hip-thrust.mp4) | Hip thrust con barra | Glúteos | Barra y rack, Banco | Intermedio | 7s |
| [`hyperextension`](media/video/hyperextension.mp4) | Extensión de espalda | Glúteos | Máquina | Principiante | 8s |
| [`good-mornings`](media/video/good-mornings.mp4) | Buenos días con barra | Glúteos | Barra y rack | Avanzado | 8s |
| [`bodyweight-glute-bridge`](media/video/bodyweight-glute-bridge.mp4) | Puente de glúteos | Glúteos | Peso corporal | Principiante | 6.5s |
| [`curtsy-lunge`](media/video/curtsy-lunge.mp4) | Zancada cruzada | Glúteos | Peso corporal | Principiante | 5.7s |
| [`glute-kick-back`](media/video/glute-kick-back.mp4) | Patada de glúteo en cuadrupedia | Glúteos | Peso corporal | Principiante | 4.5s |
| [`cable-glute-kickback`](media/video/cable-glute-kickback.mp4) | Patada de glúteo en polea | Glúteos | Polea | Principiante | 6.8s |
| [`barbell-back-squat`](media/video/barbell-back-squat.mp4) | Sentadilla trasera con barra | Cuádriceps | Barra y rack | Intermedio | 8s |
| [`leg-press`](media/video/leg-press.mp4) | Prensa de piernas | Cuádriceps | Máquina | Principiante | 8s |
| [`machine-hack-squat`](media/video/machine-hack-squat.mp4) | Sentadilla hack | Cuádriceps | Máquina | Intermedio | 8s |
| [`exercise-ball-wall-squat`](media/video/exercise-ball-wall-squat.mp4) | Sentadilla en pared con fitball | Cuádriceps | Fitball | Principiante | 8s |
| [`front-squat`](media/video/front-squat.mp4) | Sentadilla frontal con barra | Cuádriceps | Barra y rack | Intermedio | 6.8s |
| [`leg-extension`](media/video/leg-extension.mp4) | Extensión de cuádriceps | Cuádriceps | Máquina | Principiante | 5s |
| [`dumbbell-goblet-squat`](media/video/dumbbell-goblet-squat.mp4) | Sentadilla goblet con mancuerna | Cuádriceps | Mancuernas | Principiante | 4.2s |
| [`bulgarian-split-squat`](media/video/bulgarian-split-squat.mp4) | Sentadilla búlgara con mancuernas | Cuádriceps | Mancuernas, Banco | Intermedio | 5.5s |
| [`dumbbell-walking-lunge`](media/video/dumbbell-walking-lunge.mp4) | Zancadas caminando con mancuernas | Cuádriceps | Mancuernas | Avanzado | 12.7s |
| [`stiff-leg-deadlift`](media/video/stiff-leg-deadlift.mp4) | Peso muerto con piernas rígidas | Isquiotibiales | Barra y rack | Intermedio | 8s |
| [`seated-leg-curl`](media/video/seated-leg-curl.mp4) | Curl femoral sentado | Isquiotibiales | Máquina | Principiante | 6.8s |
| [`exercise-ball-leg-curl`](media/video/exercise-ball-leg-curl.mp4) | Curl femoral con fitball | Isquiotibiales | Fitball | Principiante | 8s |
| [`nordic-hamstring-curl`](media/video/nordic-hamstring-curl.mp4) | Curl nórdico de isquios | Isquiotibiales | Peso corporal | Avanzado | 8s |
| [`deadlifts`](media/video/deadlifts.mp4) | Peso muerto con barra | Isquiotibiales | Barra y rack | Intermedio | 10.2s |
| [`leg-curl`](media/video/leg-curl.mp4) | Curl femoral tumbado | Isquiotibiales | Máquina | Principiante | 7.3s |
| [`glute-ham-raise`](media/video/glute-ham-raise.mp4) | Elevación glúteo-femoral (GHR) | Isquiotibiales | Máquina | Intermedio | 6.5s |
| [`dumbbell-stiff-leg-deadlift`](media/video/dumbbell-stiff-leg-deadlift.mp4) | Peso muerto piernas rígidas con mancuernas | Isquiotibiales | Mancuernas | Principiante | 8.3s |
| [`dumbbell-romanian-deadlift`](media/video/dumbbell-romanian-deadlift.mp4) | Peso muerto rumano con mancuernas | Isquiotibiales | Mancuernas | Principiante | 9.3s |
| [`hip-adduction-machine`](media/video/hip-adduction-machine.mp4) | Máquina de aductores | Aductores | Máquina | Principiante | 8s |
| [`alternating-lateral-lunge-with-overhead-reach`](media/video/alternating-lateral-lunge-with-overhead-reach.mp4) | Zancada lateral con alcance sobre la cabeza | Aductores | Peso corporal | Principiante | 8s |
| [`deep-squat-prying`](media/video/deep-squat-prying.mp4) | Sentadilla profunda con apertura de rodillas | Aductores | Peso corporal | Principiante | 8s |
| [`cable-hip-adduction`](media/video/cable-hip-adduction.mp4) | Aducción de cadera en polea | Aductores | Polea | Principiante | 4.8s |
| [`rocking-frog-stretch`](media/video/rocking-frog-stretch.mp4) | Estiramiento de rana con balanceo | Aductores | Peso corporal | Principiante | 6.5s |
| [`adductor-foam-rolling`](media/video/adductor-foam-rolling.mp4) | Rodillo de espuma para aductores | Aductores | Rodillo de espuma | Principiante | 5.7s |
| [`cable-hip-abduction`](media/video/cable-hip-abduction.mp4) | Abducción de cadera en polea | Abductores | Polea | Principiante | 8s |
| [`hip-abduction-machine`](media/video/hip-abduction-machine.mp4) | Máquina de abducción de cadera | Abductores | Máquina | Principiante | 5.7s |
| [`standing-machine-calf-raise`](media/video/standing-machine-calf-raise.mp4) | Elevación de talones de pie | Gemelos | Máquina | Principiante | 8s |
| [`seated-calf-raise`](media/video/seated-calf-raise.mp4) | Elevación de talones sentado | Gemelos | Máquina | Principiante | 5.5s |
| [`45-degree-leg-press-calf-raise`](media/video/45-degree-leg-press-calf-raise.mp4) | Elevación de talones en prensa | Gemelos | Máquina | Principiante | 8s |
| [`bodyweight-standing-calf-raise`](media/video/bodyweight-standing-calf-raise.mp4) | Elevación de talones de pie sin peso | Gemelos | Peso corporal | Principiante | 3s |
| [`seated-dumbbell-calf-raise`](media/video/seated-dumbbell-calf-raise.mp4) | Elevación de talones sentado con mancuernas | Gemelos | Mancuernas, Banco | Principiante | 3.8s |
| [`donkey-calf-raise`](media/video/donkey-calf-raise.mp4) | Elevación de talones tipo burro | Gemelos | Banco | Principiante | 4.3s |
| [`45-degree-toe-raise`](media/video/45-degree-toe-raise.mp4) | Elevación de puntas a 45 grados | Tibial anterior | Máquina | Principiante | 3.8s |
| [`knee-break-ankle-mobilization`](media/video/knee-break-ankle-mobilization.mp4) | Movilización de tobillo en media rodilla | Tibial anterior | Disco | Principiante | 5s |
| [`foam-rolling-anterior-calf`](media/video/foam-rolling-anterior-calf.mp4) | Rodillo de espuma para tibial anterior | Tibial anterior | Rodillo de espuma | Principiante | 6s |
| [`cradle-walk`](media/video/cradle-walk.mp4) | Cradle walk | Flexores de cadera | Peso corporal | Principiante | 8s |
| [`fire-hydrant-circles`](media/video/fire-hydrant-circles.mp4) | Círculos de cadera en cuadrupedia | Flexores de cadera | Peso corporal | Principiante | 6.8s |
| [`kneeling-posterior-hip-capsule-mobilization`](media/video/kneeling-posterior-hip-capsule-mobilization.mp4) | Movilización de la cápsula de cadera de rodillas | Flexores de cadera | Peso corporal | Principiante | 6.5s |
| [`cradle-walk-to-forward-lunge`](media/video/cradle-walk-to-forward-lunge.mp4) | Caminata cuna con zancada frontal | Flexores de cadera | Peso corporal | Principiante | 10.8s |
| [`foam-rolling-hip-flexor`](media/video/foam-rolling-hip-flexor.mp4) | Rodillo de espuma para flexores de cadera | Flexores de cadera | Rodillo de espuma | Principiante | 4.5s |
| [`hip-flexor-lacrosse-ball`](media/video/hip-flexor-lacrosse-ball.mp4) | Liberación de flexor de cadera con pelota | Flexores de cadera | Pelota de masaje | Intermedio | 7.3s |
| [`it-band-foam-rolling`](media/video/it-band-foam-rolling.mp4) | Rodillo de espuma para la banda iliotibial | Banda iliotibial | Rodillo de espuma | Principiante | 8s |
| [`neck-tiger-tail`](media/video/neck-tiger-tail.mp4) | Liberación del cuello | Cuello | Rodillo de espuma | Principiante | 8s |
| [`palmar-fascia-lacrosse-ball`](media/video/palmar-fascia-lacrosse-ball.mp4) | Liberación de la palma de la mano | Manos | Pelota de masaje | Principiante | 8s |
| [`plantar-fascia-lacrosse-ball`](media/video/plantar-fascia-lacrosse-ball.mp4) | Liberación de la fascia plantar | Pies | Pelota de masaje | Principiante | 8s |
| [`bench-t-spine-mobilization`](media/video/bench-t-spine-mobilization.mp4) | Movilización torácica en banco | Columna torácica | Banco | Principiante | 6.3s |
| [`quadruped-extension-rotation`](media/video/quadruped-extension-rotation.mp4) | Rotación torácica en cuadrupedia | Columna torácica | Peso corporal | Principiante | 4.5s |
| [`foam-rolling-thoracic-spine`](media/video/foam-rolling-thoracic-spine.mp4) | Rodillo de espuma para columna torácica | Columna torácica | Rodillo de espuma | Principiante | 6.8s |
| [`concept-2-rowing-machine`](media/video/concept-2-rowing-machine.mp4) | Máquina de remo | Cuerpo completo y cardio | Máquina | Principiante | 5s |
| [`bodyweight-jump-squat`](media/video/bodyweight-jump-squat.mp4) | Sentadilla con salto | Cuerpo completo y cardio | Peso corporal | Principiante | 4.3s |
| [`barbell-thruster`](media/video/barbell-thruster.mp4) | Thruster con barra | Cuerpo completo y cardio | Barra y rack | Avanzado | 4.3s |

</details>

## ✅ Verifica tu descarga

```bash
node scripts/validate-library.mjs      # Node 18+, sin instalar nada
# o solo los checksums:
shasum -a 256 -c media/SHA256SUMS      # macOS
sha256sum -c media/SHA256SUMS          # Linux
```

## 🌱 Próximamente más videos

Esto es solo el comienzo. Si la biblioteca le resulta útil a la comunidad, seguiremos produciendo y añadiendo más ejercicios.

¿Quieres que eso pase? ⭐ Dale una estrella al repo y [abre un issue](https://github.com/namnq/workout-free-videos/issues/new) con los ejercicios que te gustaría ver. Los más pedidos se crean primero.

## 🤝 Cómo contribuir

Las correcciones de indicaciones y las nuevas traducciones son bienvenidas:

1. Edita `data/exercises.json`
2. Ejecuta `node scripts/validate-library.mjs`
3. Abre un pull request

Los ids y slugs son estables: no los renombres, añade entradas nuevas en su lugar. El material nuevo debe ser obra original tuya (libre de derechos de terceros) y publicarse bajo CC0 1.0.

## ⚠️ Aviso

Las indicaciones son recordatorios breves de entrenamiento, no consejo médico. Si tienes dolor o una lesión, consulta con un profesional cualificado. `jointStress` es una pista para filtrar, no un diagnóstico.

## 🔍 Procedencia y aviso de derechos

- **Videos sintéticos (generados con IA)**: Todos los clips de este repositorio se generan de forma sintética y se revisan manualmente para verificar la técnica. No aparecen personas reales ni identificables (no hay derechos de imagen ni cesiones de modelo) y no contienen logotipos ni marcas de agua de terceros.
- **Alcance de CC0**: Bajo [CC0 1.0 Universal](LICENSE), el autor renuncia a todos los derechos que posee sobre los videos, datos y código en la máxima medida permitida por la ley, tal cual y sin garantías respecto a reclamaciones de terceros. Los usuarios comerciales deben evaluar la idoneidad según su jurisdicción.
- **Solicitudes de retirada**: Si crees que algún clip o texto infringe involuntariamente derechos de terceros, [abre un issue](https://github.com/namnq/workout-free-videos/issues/new) y se revisará y retirará de inmediato.

## 📄 Licencia

Todo el contenido de este repo (videos, datos y código) queda dedicado al dominio público bajo [CC0 1.0 Universal](LICENSE).
Úsalo para lo que quieras, incluidas apps comerciales. Edítalo y redistribúyelo. No necesitas dar crédito ni pedir permiso.

<div align="center">
<sub>Si esto te ahorró tiempo, una ⭐ ayuda a que otros lo encuentren.</sub>
</div>
