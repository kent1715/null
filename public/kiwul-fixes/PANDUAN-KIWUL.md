# 📖 Panduan Lengkap Kiwul Storyboard Studio

> Dokumentasi penggunaan Kiwul Storyboard Studio — dari pengenalan menu, workflow, sampai template JSON.
> Versi: 1.0 | Update: 25 Juni 2026

---

## 📋 DAFTAR ISI

1. [Pengenalan Aplikasi](#1-pengenalan-aplikasi)
2. [Menu & UI](#2-menu--ui)
3. [Workflow Penggunaan](#3-workflow-penggunaan)
4. [Template JSON](#4-template-json)
5. [Tips & Best Practices](#5-tips--best-practices)
6. [Troubleshooting](#6-troubleshooting)

---

## 1. PENGENALAN APLIKASI

### Apa itu Kiwul Storyboard Studio?

Kiwul Storyboard Studio adalah aplikasi web untuk membuat storyboard konten video secara otomatis. Aplikasi ini meng-generate:

- **Background Image** — lokasi/scene kosong
- **Action Image** — karakter dalam scene (1-2 karakter)
- **Video** — animasi 5 detik per scene

### Tech Stack

| Komponen | Teknologi |
|----------|-----------|
| Frontend | Next.js 16 + TypeScript + Tailwind CSS 4 + shadcn/ui |
| Backend | Next.js API Routes + Prisma ORM (SQLite) |
| Image Engine | Qwen-Image-Edit-2509 (FP8) via ComfyUI |
| Video Engine | WAN 2.2 i2v via ComfyUI |
| State | Zustand |

### Arsitektur Sistem

```
Browser (UI) ←→ Next.js (port 3000)
                    ↓
              Prisma + SQLite DB
                    ↓
    ┌───────────────┼───────────────┐
    ↓               ↓               ↓
ComfyUI        Proxy 9500      Proxy 9200
(port 8188)    (Qwen Edit)     (WAN Video)
```

---

## 2. MENU & UI

### 2.1 Halaman Utama (Empty State)

Saat pertama kali buka aplikasi:

```
┌─────────────────────────────────────────────┐
│                                              │
│        [Clapperboard Icon]                   │
│                                              │
│     Kiwul Storyboard Studio                  │
│     Sistem storyboard otomatis               │
│                                              │
│   ┌──────────────┐  ┌──────────────┐       │
│   │ Load JSON    │  │ Buka Project │       │
│   └──────────────┘  └──────────────┘       │
│                                              │
└─────────────────────────────────────────────┘
```

| Tombol | Fungsi |
|--------|--------|
| **Load JSON** | Buka dialog untuk paste/upload JSON storyboard |
| **Buka Project** | Buka dialog daftar project yang sudah ada |

### 2.2 Header (Project Loaded)

Saat project sudah dibuka:

```
┌──────────────────────────────────────────────────────────┐
│ [🎬] Kiwul Studio │ Project Title │ [Generate All] [Save] │
├──────────────────────────────────────────────────────────┤
│ ● Storyline  ● Background  ● Action Image  ● Video      │
├──────────────────────────────────────────────────────────┤
│ [Toolbar: aspect ratio, validate, export, dll]           │
├──────────────────────────────────────────────────────────┤
│ [Reference Panel: upload character/style/location ref]   │
└──────────────────────────────────────────────────────────┘
```

| Tombol | Fungsi |
|--------|--------|
| **Project Title** | Klik untuk edit nama project |
| **Generate All** | Generate background + image + video untuk semua scene |
| **Simpan** | Save semua perubahan scene ke database |
| **Preview** | Lihat preview storyboard |
| **More (⋯)** | Menu tambahan (export, import, dll) |

### 2.3 Toolbar (TopToolbar)

```
[16:9 ▼] | [Validate] [Export] | [Job: 0/60] | [Settings] [Theme]
```

| Tombol | Fungsi |
|--------|--------|
| **Aspect Ratio** | Ubah rasio (16:9 landscape atau 9:16 portrait) |
| **Validate** | Validasi data scene (cek prompt kosong, dll) |
| **Export** | Download storyboard sebagai JSON |
| **Job Progress** | Status generate (kalau ada job running) |
| **Settings** | Buka provider settings |
| **Theme** | Toggle light/dark mode |

### 2.4 Reference Panel

Panel collapsible di bawah toolbar untuk upload reference:

| Tipe Reference | Fungsi |
|---------------|--------|
| **Character** | Foto karakter untuk identity (Arman, Pak Karto, dll) |
| **Style** | Image style reference (opsional) |
| **Location** | Background location reference (opsional) |

**Cara upload:**
1. Klik area slot reference
2. Pilih file image dari komputer
3. Beri nama (mis. "arman", "pak karto")
4. Auto-save

### 2.5 Empat Kolom Utama

```
┌────────────┬────────────┬────────────┬────────────┐
│  Storyline │ Background │   Image    │   Video    │
│  (violet)  │ (emerald)  │  (amber)   │   (blue)   │
├────────────┼────────────┼────────────┼────────────┤
│ Scene 001  │ Scene 001  │ Scene 001  │ Scene 001  │
│ VO text... │ [BG image] │ [Image]    │ [Video]    │
│ Duration:5 │ [Generate] │ [Generate] │ [Generate] │
│            │ [Prompt]   │ [Prompt]   │ [Prompt]   │
├────────────┼────────────┼────────────┼────────────┤
│ Scene 002  │ Scene 002  │ Scene 002  │ Scene 002  │
│ ...        │ ...        │ ...        │ ...        │
└────────────┴────────────┴────────────┴────────────┘
```

#### Kolom 1: Storyline (violet)

| Element | Fungsi |
|---------|--------|
| Scene number | Nomor scene |
| VO Textarea | Text voice over (editable, auto-save) |
| Duration | Durasi video scene (default 5 detik) |
| Status badge | Status generate (pending/running/completed/failed) |

#### Kolom 2: Background (emerald)

| Element | Fungsi |
|---------|--------|
| Background preview | Image hasil generate |
| Generate All Backgrounds | Generate semua background sekaligus |
| Regenerate | Generate ulang 1 background |
| Background Prompt | Textarea untuk prompt background |
| Background Negative Prompt | Textarea untuk negative prompt |
| Show/Hide Prompts | Toggle tampil/sembunyi prompt |

#### Kolom 3: Action Image (amber)

| Element | Fungsi |
|---------|--------|
| Image preview | Image hasil generate (klik untuk zoom) |
| Generate All Images | Generate semua image sekaligus |
| Regenerate | Generate ulang 1 image |
| Download | Download image PNG |
| Image Prompt | Textarea untuk prompt image |
| Character Reference | Selector 2 slot karakter |
| Show/Hide Character Refs | Toggle tampil/sembunyi selector |

#### Kolom 4: Video (blue)

| Element | Fungsi |
|---------|--------|
| Video player | HTML5 video player |
| Generate All Videos | Generate semua video sekaligus |
| Regenerate | Generate ulang 1 video |
| Download | Download video MP4 |
| Video Prompt | Textarea untuk prompt video |
| Show/Hide Prompts | Toggle tampil/sembunyi prompt |

### 2.6 Footer

```
Project: Pocong Salah Alamat COD · 60 scenes · 16:9 · 1920x1080        [🌙]
```

| Info | Fungsi |
|------|--------|
| Project title | Nama project |
| Scene count | Jumlah scene |
| Aspect ratio | Rasio (16:9 atau 9:16) |
| Resolution | Resolusi video |
| Theme toggle | Light/dark mode |

### 2.7 Dialogs

#### Load JSON Dialog

```
┌─────────────────────────────────────┐
│  Load Storyboard JSON               │
├─────────────────────────────────────┤
│  [Upload File] atau [Paste JSON]    │
│                                     │
│  ┌─────────────────────────────────┐│
│  │ {                               ││
│  │   "project": { ... },           ││
│  │   "scenes": [ ... ]             ││
│  │ }                               ││
│  └─────────────────────────────────┘│
│                                     │
│  [Validate]  [Load Project]  [Cancel]│
└─────────────────────────────────────┘
```

#### Project List Dialog

```
┌─────────────────────────────────────┐
│  Projects                    [×]    │
├─────────────────────────────────────┤
│  [🔍 Search...]                     │
├─────────────────────────────────────┤
│  ┌─────────────────────────────────┐│
│  │ Pocong Salah Alamat COD         ││
│  │ 60 scenes · 16:9 · 1920x1080    ││
│  │ Updated: 2026-06-25             ││
│  │ [Open]          [Delete]        ││
│  └─────────────────────────────────┘│
│  ┌─────────────────────────────────┐│
│  │ Project Lain...                 ││
│  └─────────────────────────────────┘│
└─────────────────────────────────────┘
```

#### Provider Settings Dialog

```
┌─────────────────────────────────────────────┐
│  Provider Settings                          │
├─────────────────────────────────────────────┤
│  [Image Providers] [Video Providers]        │
├─────────────────────────────────────────────┤
│  ┌─────────────────────────────────────────┐│
│  │ Z-Image Local (port 9100)      [Edit]   ││
│  │ Default · Active                        ││
│  │ [Test Connection]                       ││
│  └─────────────────────────────────────────┘│
│  ┌─────────────────────────────────────────┐│
│  │ Qwen Edit 2509 (port 9500)     [Edit]   ││
│  │ Active                                  ││
│  └─────────────────────────────────────────┘│
│  [+ Add Provider]                          │
└─────────────────────────────────────────────┘
```

### 2.8 Image Zoom Lightbox

Klik image hasil generate → lightbox fullscreen:

```
┌─────────────────────────────────────────────┐
│ [100%]              [-] [⊕] [+] [⬇] [×]    │
├─────────────────────────────────────────────┤
│                                              │
│                                              │
│              [IMAGE ZOOMED]                  │
│                                              │
│                                              │
├─────────────────────────────────────────────┤
│ Scroll untuk zoom · Drag untuk geser · Esc  │
└─────────────────────────────────────────────┘
```

| Control | Cara |
|---------|------|
| Zoom in | Tombol `+` atau scroll mouse up |
| Zoom out | Tombol `-` atau scroll mouse down |
| Reset zoom | Tombol `⊕` |
| Pan (geser) | Drag mouse (saat zoomed) |
| Close | Tombol `×`, klik backdrop, atau Esc |
| Download | Tombol `⬇` |

---

## 3. WORKFLOW PENGGUNAAN

### 3.1 Workflow Lengkap (End-to-End)

```
[1. Start Services]
    ↓
[2. Upload Character References]
    ↓
[3. Load JSON Storyboard]
    ↓
[4. Assign Character References ke Scene]
    ↓
[5. Generate All Backgrounds]
    ↓
[6. Review & Fix Background]
    ↓
[7. Generate All Images]
    ↓
[8. Review & Fix Images (klik zoom)]
    ↓
[9. Generate All Videos]
    ↓
[10. Review Videos]
    ↓
[11. Export Final JSON]
    ↓
[12. Download All Assets]
```

### 3.2 Step-by-Step Detail

#### Step 1: Start Services

Jalankan 4 service (4 terminal window):

```powershell
# Terminal 1: ComfyUI
D:\storyboard-kiwul\scripts-start\run-comfyui.cmd

# Terminal 2: Proxy Qwen Edit (port 9500)
cd D:\storyboard-kiwul\proxy\qwen2509-editplus-proxy
.\.venv\Scripts\activate
python -m uvicorn server:app --host 0.0.0.0 --port 9500

# Terminal 3: Proxy Video WAN (port 9200)
cd D:\local-video-proxy
uvicorn server:app --host 0.0.0.0 --port 9200

# Terminal 4: Next.js
cd D:\storyboard-kiwul
bun run dev
```

Cek semua service jalan:
```powershell
netstat -ano | findstr "8188 9500 9200 3000"
```

#### Step 2: Upload Character References

1. Buka browser → `http://localhost:3000`
2. Load project (atau buat baru)
3. Klik **Reference Panel** (di bawah toolbar)
4. Upload character reference:
   - Klik slot **Character**
   - Pilih file image (close-up wajah, background polos)
   - Beri nama (mis. "arman", "pak karto", "bowo", "maya")
   - Ulangi untuk semua karakter

#### Step 3: Load JSON Storyboard

1. Klik **Load JSON** di empty state
2. Pilih metode:
   - **Paste JSON** — copy-paste JSON ke textarea
   - **Upload File** — drag-drop file .json
3. Klik **Validate** — cek format JSON
4. Klik **Load Project** — simpan ke database

#### Step 4: Assign Character References ke Scene

**Opsi A — Manual per scene:**
1. Buka scene di kolom Image
2. Klik **Character Reference** selector
3. Pilih karakter untuk slot 1 (Figure 2)
4. Pilih karakter untuk slot 2 (Figure 3)
5. Auto-save

**Opsi B — Bulk assign (script):**
```powershell
cd D:\storyboard-kiwul
node smart-assign-apply.cjs
```

#### Step 5: Generate All Backgrounds

1. Klik **Generate All Backgrounds** di header kolom Background
2. Tunggu sampai semua completed (~2-3 menit per scene)
3. Cek log ComfyUI untuk progress

#### Step 6: Review & Fix Background

1. Klik background image → zoom lightbox
2. Cek:
   - Background kosong (no people, no silhouettes)
   - Lighting sesuai (daytime/nighttime)
   - Lokasi sesuai prompt
3. Kalau jelek → edit prompt → **Regenerate**

#### Step 7: Generate All Images

1. Pastikan semua background completed
2. Pastikan semua scene sudah di-assign character reference
3. Klik **Generate All Images** di header kolom Image
4. Tunggu (~3-5 menit per scene)

**⚠️ Penting:** Jangan generate all sebelum assign character reference! Akan massal fail.

#### Step 8: Review & Fix Images

1. Klik image → zoom lightbox
2. Cek:
   - Karakter tidak stacking/merge
   - Identity konsisten (wajah mirip reference)
   - Pose sesuai (walau Qwen cenderung frontal)
   - Komposisi OK (asymmetric, tidak photo op)
3. Kalau jelek → edit prompt → **Regenerate**

#### Step 9: Generate All Videos

1. Pastikan semua images completed
2. Klik **Generate All Videos** di header kolom Video
3. Tunggu (~5-8 menit per scene)

#### Step 10: Review Videos

1. Klik video → play
2. Cek:
   - Motion natural (tidak robot)
   - Tidak ada artifact (morphing, extra people)
   - Sesuai prompt
3. Kalau jelek → edit prompt → **Regenerate**

#### Step 11: Export Final JSON

1. Klik **Export** di toolbar
2. Download JSON final (berisi semua prompt + paths)

#### Step 12: Download All Assets

1. Klik **Download** per scene (image + video)
2. Atau pakai menu **More → Download All** (ZIP)

---

## 4. TEMPLATE JSON

### 4.1 Struktur JSON

```json
{
  "project": {
    "title": "Judul Cerita",
    "language": "id",
    "aspect_ratio": "16:9",
    "resolution": "1920x1080",
    "duration_seconds": 180,
    "style": "cinematic semi-realistic 2D illustration",
    "target_platform": "youtube"
  },
  "characters": [
    {
      "character_id": "char_001",
      "name": "Arman",
      "role": "Kurir COD",
      "age": "27",
      "personality": "Baik hati, mudah panik",
      "visual_style": "cinematic semi-realistic 2D illustration",
      "face_description": "Indonesian young adult male face, warm medium-brown skin, oval face, expressive tired eyes",
      "hair_description": "Short black hair, slightly messy under a dark delivery cap",
      "outfit_description": "Delivery courier jacket with reflective stripes, cargo pants, sneakers",
      "outfit_color": "dark green courier jacket, orange reflective accents, black pants",
      "body_proportion": "average height, slim build",
      "silhouette": "slim courier silhouette with cap and sling bag",
      "expression_signature": "wide anxious eyes, awkward half-smile"
    }
  ],
  "scenes": [
    {
      "scene_id": "scene_001",
      "scene_number": 1,
      "duration": 5,
      "vo": "Teks voice over untuk scene ini.",
      "background_prompt": "Prompt untuk generate background (lokasi kosong)",
      "background_negative_prompt": "people, characters, silhouettes",
      "image_prompt": "Prompt untuk generate image (karakter dalam scene)",
      "video_prompt": "Prompt untuk generate video (animasi)",
      "negative_prompt": ""
    }
  ]
}
```

### 4.2 Template Per Scene Type

#### Template Background Prompt (Empty Environment)

```
[LOKASI], 2D animated background, clean cartoon illustration,
environment only, empty [room/street/area], no people, no children,
no silhouettes, no background character, cinematic lighting,
[WAKTU: daytime/nighttime/golden hour], [CUACA: clear/rainy/foggy],
muted warm tones, high detail, professional composition
```

**Contoh:**
```
Indonesian residential alley at night, 2D animated background,
clean cartoon illustration, environment only, empty narrow street,
no people, no children, no silhouettes, cinematic lighting,
nighttime, wet road reflecting streetlights, muted warm tones,
high detail, professional composition
```

#### Template Image Prompt — 2 Karakter

```
Create a natural final scene using Figure 1 as the background.
Use Figures 2 and 3 only for character identity, face, hair, clothing,
clothing color, body proportions, silhouette, age, and visual style.
Keep the exact visual style as: cinematic semi-realistic 2D illustration.
Do not copy the original poses, original hand positions, original props,
original weapons, original objects, original pets, or original compositions
of Figures 2 or 3.

Change the pose of the character in Figure 2 to a new acting pose: [AKSI KARAKTER 1].
Change the pose of the character in Figure 3 to a new acting pose: [AKSI KARAKTER 2].

Place both characters naturally in the scene with clear left/right or
foreground/background positioning. Blend both characters naturally into
the lighting and perspective of Figure 1.

The final result should be a single scene, not a reference sheet,
not a character arrangement, not a poster.
```

**Contoh:**
```
Create a natural final scene using Figure 1 as the background.
Use Figures 2 and 3 only for character identity, face, hair, clothing,
clothing color, body proportions, silhouette, age, and visual style.
Keep the exact visual style as: cinematic semi-realistic 2D illustration.

Change the pose of the character in Figure 2 to a new acting pose:
Arman on the left frozen in fear while holding a delivery package and phone.
Change the pose of the character in Figure 3 to a new acting pose:
Pak Karto on the right leaning forward from the gate with a grumpy face.

Place both characters naturally in the scene with clear left/right positioning.
```

#### Template Image Prompt — 1 Karakter

```
Create a natural final scene using Figure 1 as the background.
Use Figure 2 only for character identity, face, hair, clothing,
clothing color, body proportions, silhouette, age, and visual style.
Keep the exact visual style as: cinematic semi-realistic 2D illustration.
Do not copy the original pose, original hand positions, original props,
or original composition of Figure 2.

Change the character pose to a new acting pose: [AKSI KARAKTER].

Place the character naturally in the scene. Blend the character naturally
into the lighting and perspective of Figure 1.

The final result should be a single scene, not a reference sheet.
```

#### Template Image Prompt — No Characters

```
Create a natural final cinematic environment scene using Figure 1 as the background.
Keep the exact visual style as: cinematic semi-realistic 2D illustration.
No characters, no people, no silhouettes.
Emphasize the scene action through objects and atmosphere: [DETAIL OBJEK].
muted warm tones, high detail, professional composition.
```

#### Template Video Prompt

```
Keep the camera completely static (no zoom, no pan, no tilt).
Maintain the exact composition from the input image.
Duration: 5 seconds.

[KARAKTER 1]: [gerakan subtle, 1-2 aksi maksimal].
[KARAKTER 2]: [gerakan subtle, 1-2 aksi maksimal].

Atmosphere: [environment motion: wind, dust, light flicker, rain].

Natural physics, no impossible movements, no character merging,
no extra people appearing, no morphing.
```

**Contoh:**
```
Keep the camera completely static (no zoom, no pan, no tilt).
Maintain the exact composition from the input image.
Duration: 5 seconds.

Arman: chest rises with shallow frightened breathing, head turns 10 degrees
toward the gate, eyes widen slightly, grip on package tightens.

Pak Karto: cloth shroud flutters gently, head tilts 5 degrees forward,
upper body sways slightly.

Atmosphere: streetlamp flickers briefly, mist drifts slowly across the ground.

Natural physics, no impossible movements, no character merging,
no extra people appearing, no morphing.
```

### 4.3 Contoh JSON Lengkap (3 Scene)

```json
{
  "project": {
    "title": "Pocong Salah Alamat COD",
    "language": "id",
    "aspect_ratio": "16:9",
    "resolution": "1920x1080",
    "duration_seconds": 180,
    "style": "cinematic semi-realistic 2D illustration",
    "target_platform": "youtube"
  },
  "characters": [
    {
      "character_id": "char_001",
      "name": "Arman",
      "role": "Kurir COD yang penakut tapi bertanggung jawab",
      "age": "27",
      "personality": "Baik hati, mudah panik, tetap bertanggung jawab",
      "visual_style": "cinematic semi-realistic 2D illustration",
      "face_description": "Indonesian young adult male face, warm medium-brown skin, oval face, expressive tired eyes",
      "hair_description": "Short black hair, slightly messy under a dark delivery cap",
      "outfit_description": "Delivery courier jacket with reflective stripes, cargo pants, sneakers",
      "outfit_color": "dark green courier jacket, orange reflective accents, black pants",
      "body_proportion": "average height, slim build",
      "silhouette": "slim courier silhouette with cap and sling bag",
      "expression_signature": "wide anxious eyes, awkward half-smile"
    },
    {
      "character_id": "char_002",
      "name": "Pak Karto",
      "role": "Pocong tua yang salah menerima paket COD",
      "age": "70",
      "personality": "Grumpy, cerewet, tapi sebenarnya kesepian",
      "visual_style": "cinematic semi-realistic 2D illustration",
      "face_description": "Elderly Indonesian male face, wrinkled, grumpy expression",
      "hair_description": "Hidden under shroud",
      "outfit_description": "Traditional white pocong burial shroud",
      "outfit_color": "white shroud",
      "body_proportion": "slim frail elderly",
      "silhouette": "pocong silhouette with pointed head",
      "expression_signature": "furrowed eyebrows, squinting eyes, frown"
    }
  ],
  "scenes": [
    {
      "scene_id": "scene_001",
      "scene_number": 1,
      "duration": 5,
      "vo": "Malam itu, Arman sadar paketnya bukan dikirim ke manusia.",
      "background_prompt": "A quiet Indonesian village road at midnight with a small empty house gate, wet asphalt, 2D animated background, clean cartoon illustration, environment only, empty area, no people, no children, no silhouettes, no background character, cinematic lighting, nighttime, wet, rainy, muted warm tones, high detail, professional composition",
      "background_negative_prompt": "people, characters, silhouettes, children",
      "image_prompt": "Create a natural final scene using Figure 1 as the background. Use Figures 2 and 3 only for character identity, face, hair, clothing, clothing color, body proportions, silhouette, age, and visual style. Keep the exact visual style as: cinematic semi-realistic 2D illustration. Do not copy the original poses from the reference figures. Change the pose of the character in Figure 2 to a new acting pose: Arman on the left frozen in fear while holding a delivery package and phone. Change the pose of the character in Figure 3 to a new acting pose: Pak Karto on the right leaning forward from the gate with a grumpy complaining face. Place both characters naturally in the scene with clear left/right positioning. The final result should be a single cinematic scene.",
      "video_prompt": "Keep the camera completely static (no zoom, no pan, no tilt). Maintain the exact composition from the input image. Duration: 5 seconds. Arman: chest rises with shallow frightened breathing, head turns 10 degrees toward the gate, eyes widen slightly, grip on package tightens. Pak Karto: cloth shroud flutters gently, head tilts 5 degrees forward, upper body sways slightly. Atmosphere: streetlamp flickers briefly, mist drifts slowly across the ground. Natural physics, no impossible movements, no character merging, no extra people appearing, no morphing.",
      "negative_prompt": ""
    },
    {
      "scene_id": "scene_002",
      "scene_number": 2,
      "duration": 5,
      "vo": "Di aplikasi tertulis, alamatnya cuma gang buntu dekat makam.",
      "background_prompt": "A courier smartphone screen glow on a scooter handlebar, dark village alley entrance, 2D animated background, clean cartoon illustration, environment only, empty area, no people, no children, no silhouettes, cinematic lighting, nighttime, clear, muted warm tones, high detail, professional composition",
      "background_negative_prompt": "people, characters, silhouettes",
      "image_prompt": "Create a natural final scene using Figure 1 as the background. Use Figure 2 only for character identity, face, hair, clothing, clothing color, body proportions, silhouette, age, and visual style. Keep the exact visual style as: cinematic semi-realistic 2D illustration. Do not copy the original pose from Figure 2. Change the character pose to a new acting pose: Arman sits on his parked scooter staring at his phone with anxious wide eyes, one hand gripping the delivery box. Place the character naturally in the scene. The final result should be a single cinematic scene.",
      "video_prompt": "Keep the camera static. Maintain exact composition. Duration: 5 seconds. Arman: chest rises with heavy breathing, shoulders hunch tighter, head tilts down toward phone. Atmosphere: phone screen glow flickers slightly. Natural physics, no impossible movements.",
      "negative_prompt": ""
    },
    {
      "scene_id": "scene_003",
      "scene_number": 3,
      "duration": 5,
      "vo": "Tapi makin masuk gang, sinyal HP-nya hilang total.",
      "background_prompt": "A dead-end village alley with old walls, weak streetlamp, 2D animated background, clean cartoon illustration, environment only, empty area, no people, no children, no silhouettes, cinematic lighting, nighttime, foggy, misty, muted warm tones, high detail, professional composition",
      "background_negative_prompt": "people, characters, silhouettes",
      "image_prompt": "Create a natural final cinematic environment scene using Figure 1 as the background. Keep the exact visual style as: cinematic semi-realistic 2D illustration. No characters, no people, no silhouettes. Emphasize the scene action through objects and atmosphere: the phone screen on the scooter shows no signal while the package label glows faintly under the streetlamp, fog creeping across the ground. muted warm tones, high detail, professional composition.",
      "video_prompt": "Animate the environment naturally with subtle atmospheric motion. fog slides across the ground, light buzzes softly, phone screen flickers with no signal. Keep the camera static. Maintain the exact composition from the input image. Duration: 5 seconds. Natural physics.",
      "negative_prompt": ""
    }
  ]
}
```

### 4.4 Template JSON Kosong (Copy & Isi)

```json
{
  "project": {
    "title": "JUDUL_CERITA",
    "language": "id",
    "aspect_ratio": "16:9",
    "resolution": "1920x1080",
    "duration_seconds": 180,
    "style": "cinematic semi-realistic 2D illustration",
    "target_platform": "youtube"
  },
  "characters": [
    {
      "character_id": "char_001",
      "name": "NAMA_KARAKTER_1",
      "role": "ROLE_KARAKTER_1",
      "age": "UMUR",
      "personality": "SIFAT_KARAKTER",
      "visual_style": "cinematic semi-realistic 2D illustration",
      "face_description": "DESKRIPSI_WAJAH",
      "hair_description": "DESKRIPSI_RAMBUT",
      "outfit_description": "DESKRIPSI_PAKAIAN",
      "outfit_color": "WARNA_PAKAIAN",
      "body_proportion": "PROPORSI_TUBUH",
      "silhouette": "SILHOUETTE",
      "expression_signature": "EKSPRESI_KHAS"
    }
  ],
  "scenes": [
    {
      "scene_id": "scene_001",
      "scene_number": 1,
      "duration": 5,
      "vo": "TEKS_VOICE_OVER",
      "background_prompt": "LOKASI, 2D animated background, clean cartoon illustration, environment only, empty area, no people, no children, no silhouettes, cinematic lighting, WAKTU, CUACA, muted warm tones, high detail, professional composition",
      "background_negative_prompt": "people, characters, silhouettes, children",
      "image_prompt": "Create a natural final scene using Figure 1 as the background. Use Figure 2 only for character identity. Keep the exact visual style as: cinematic semi-realistic 2D illustration. Change the character pose to a new acting pose: AKSI_KARAKTER. Place the character naturally in the scene. The final result should be a single cinematic scene.",
      "video_prompt": "Keep the camera static. Maintain exact composition. Duration: 5 seconds. KARAKTER: GERAKAN_SUBTLE. Atmosphere: ENVIRONMENT_MOTION. Natural physics, no impossible movements.",
      "negative_prompt": ""
    }
  ]
}
```

---

## 5. TIPS & BEST PRACTICES

### 5.1 Tips Character Reference

| Tips | Detail |
|------|--------|
| Framing | Close-up wajah + upper body (head to chest) |
| Background | Polos (putih/abu-abu) |
| Pose | Netral frontal (menghadap kamera) |
| Lighting | Merata, no harsh shadow |
| Expression | Netral (tidak emo berlebih) |
| Resolution | Minimum 768×768, ideal 1024×1024 |
| Format | PNG |

### 5.2 Tips Background Prompt

| Do | Don't |
|----|-------|
| Sebut "no people, no silhouettes" | Jangan sebut "people", "crowd" |
| Sebut waktu (daytime/nighttime) | Jangan campur style |
| Sebut cuaca (clear/rainy/foggy) | Jangan terlalu detail |
| Tambah dekorasi kalau dinding kosong | Jangan sebut "children storybook" |

### 5.3 Tips Image Prompt

| Do | Don't |
|----|-------|
| Sebut "Figure 1 as background" | Jangan lupa reference figure |
| Sebut posisi (left/right) | Jangan "center" (stiff) |
| Deskripsi aksi spesifik | Jangan generic ("standing") |
| Sebut "not a reference sheet" | Jangan lupa anti-poster |
| Accept Qwen limitation (frontal) | Jangan paksa back view |

### 5.4 Tips Video Prompt

| Do | Don't |
|----|-------|
| "Keep camera static" | Jangan minta zoom/pan |
| Maksimal 2 gerakan per karakter | Jangan minta complex action |
| Subtle motion (breathing, head turn) | Jangan minta running/jumping |
| Sebut "no morphing" | Jangan lupa anti-artifact |
| Atmosphere motion (wind, mist, flicker) | Jangan lupa environment |

### 5.5 Tips Generate

| Tips | Detail |
|------|--------|
| Batch kecil | Generate 10 scene sekaligus, bukan 60 |
| Cek VRAM | `nvidia-smi` — pastikan free VRAM > 4GB |
| Tutup app lain | Browser tab, game, dll |
| Monitor log | ComfyUI + proxy + Next.js |
| Reset kalau stuck | `node reset-stuck-scenes.cjs` |

---

## 6. TROUBLESHOOTING

### 6.1 Generate Gagal

| Error | Penyebab | Solusi |
|-------|---------|--------|
| `fetch failed` | Service tidak jalan | Start ComfyUI + proxy |
| `404 Not Found` | File tidak ada | Reset scene status |
| `500 Internal Error` | Error server | Cek log Next.js |
| `timeout` | Generate terlalu lama | Naikkan timeout provider |
| `model not found` | Model belum didownload | Download model ComfyUI |

### 6.2 Image Stuck "Running"

```powershell
cd D:\storyboard-kiwul
node reset-stuck-scenes.cjs
```

### 6.3 Image Tidak Berubah Setelah Regenerate

- **Background:** Sudah di-fix (pakai URL `?v=timestamp`, bukan data URL)
- **Image:** Sudah pakai URL `?v=timestamp`
- Kalau masih tidak berubah: hard refresh browser (Ctrl+Shift+R)

### 6.4 Karakter Stacking/Merge

- Negative prompt anti-stacking sudah otomatis aktif
- Kalau masih stacking: klik **Regenerate** (random seed berubah)
- Edit prompt: tambah "clear left/right positioning, NOT overlapping"

### 6.5 Scene Status Massal Fail

**Penyebab umum:** Generate All Images sebelum assign character reference.

**Solusi:**
```powershell
# 1. Assign character reference dulu
node smart-assign-apply.cjs
node assign-remaining-scenes.cjs

# 2. Reset scene failed
node reset-stuck-scenes.cjs

# 3. Generate ulang (batch 10 scene)
```

### 6.6 Port Conflict

```powershell
# Cek port yang dipakai
netstat -ano | findstr "8188 9500 9200 3000"

# Kill process di port tertentu
$pid = (netstat -ano | findstr :3000).Split(' ')[-1]
taskkill /PID $pid /F
```

### 6.7 Database Corrupt

```powershell
# Backup database
copy D:\storyboard-kiwul\prisma\db\custom.db custom.db.bak

# Reset database (HATI-HATI: semua data hilang)
cd D:\storyboard-kiwul
bun run db:reset

# Re-seed providers
bun run db:seed
```

### 6.8 ComfyUI Error

| Error | Solusi |
|-------|--------|
| `CUDA out of memory` | Tutup app lain, turunkan resolution |
| `model not found` | Download model yang kurang |
| `node not found` | Install custom node via ComfyUI Manager |
| `prompt_outputs_failed_validation` | Cek workflow JSON, pastikan node valid |

---

## 📞 BANTUAN

Kalau ada masalah:

1. **Cek log:**
   - Next.js: terminal `bun run dev`
   - ComfyUI: terminal `run-comfyui.cmd`
   - Proxy: terminal uvicorn

2. **Kirim ke saya:**
   - Screenshot error
   - Log output (copy-paste sebagai text)
   - Scene ID yang bermasalah
   - Status service (`netstat -ano | findstr "8188 9500 9200 3000"`)

3. **Script utility tersimpan di `D:\storyboard-kiwul\`:**
   - `check-status.cjs` — cek status scene
   - `reset-stuck-scenes.cjs` — reset scene stuck
   - `check-data-urls.cjs` — cek data URL
   - `vacuum-db.cjs` — kompres database
   - `generate-prompts-v2.cjs` — generate prompt untuk 60 scene

---

**Selamat menggunakan Kiwul Storyboard Studio!** 🎬✨
