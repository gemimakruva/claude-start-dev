---
name: start-dev
description: >-
  Bootstrap a new application project with a language-agnostic folder structure
  and a built-in project-monitoring dashboard (kanban, tech debt, changelog).
  When invoked, asks context questions, then scaffolds the structure, fills the
  files from the answers, and generates an HTML dashboard. Invoke via /start-dev,
  or suggest it proactively when the user wants to start/bootstrap a new project.
---

Skill ini di-invoke **manual** via `/start-dev`, atau **sarankan proaktif** saat user ingin memulai/bootstrap project baru. Skill membuat skeleton folder language-agnostic + dashboard monitoring (kanban, tech debt, changelog) dan mengisi kontennya dari jawaban user.

## Alur (jangan scaffold sebelum semua jawaban terkumpul)

### Langkah 1 — pertanyaan konteks (free-text, tanya dalam prosa)

Tanyakan ke user dalam satu pesan, tunggu jawaban:
1. **Nama project** (`{{PROJECT_NAME}}`)
2. **Deskripsi satu kalimat** (`{{PROJECT_DESCRIPTION}}`)
3. **Bahasa / stack utama** (`{{STACK}}` — mis. "TypeScript + Next.js", "Python + FastAPI", "Go")
4. **Direktori target** (default: current working directory; boleh subfolder baru bernama project)

### Langkah 2 — pilihan kategorikal (AskUserQuestion)

> ⚠️ **Batas harness: `AskUserQuestion` maksimal 4 opsi per pertanyaan.** Jangan lampaui. (Pelajaran dari skill `eksekusi`.)

**Pertanyaan A — Tipe project** (single-select, 4 opsi):
- **Web / Frontend** · **Backend / API / Service** · **CLI / Library** · **Data / ML / Other**

**Pertanyaan B — Lisensi** (single-select, 4 opsi):
- **MIT** · **Apache-2.0** · **None / Proprietary** · **Other**

**Pertanyaan C — Opsi tambahan** (`multiSelect: true`, ≤4 opsi):
- **Generate HTML dashboard** (rekomendasi: on)
- **git init** (inisialisasi repo)
- **Sertakan folder `data/`** (untuk project yang punya fixtures/migrations/seed)

Jika user menutup dialog tanpa memilih: tunggu instruksi, jangan asumsikan.

### Langkah 3 — scaffold

Skeleton template ada di plugin ini: relatif terhadap SKILL.md → `../../assets/skeleton/`. Resolusikan ke path absolut dulu (`SKILL_DIR/../../assets/skeleton`).

Jalankan (sesuaikan variabel dari jawaban):

```bash
SKEL="<absolute-path-to>/assets/skeleton"   # ../../assets/skeleton dari SKILL.md
DEST="<target-dir>"                          # dari Langkah 1
mkdir -p "$DEST"
cp -r "$SKEL/." "$DEST/"
mv "$DEST/gitignore.tpl" "$DEST/.gitignore"
# Jika user TIDAK memilih folder data/: rm -rf "$DEST/data"
```

### Langkah 4 — isi placeholder

Ganti token di SEMUA file `$DEST` (gunakan find+sed, atau Edit per file). Token:

| Token | Isi |
|-------|-----|
| `{{PROJECT_NAME}}` | nama project |
| `{{PROJECT_DESCRIPTION}}` | deskripsi |
| `{{STACK}}` | bahasa/stack |
| `{{PROJECT_TYPE}}` | tipe project (dari Pertanyaan A) |
| `{{LICENSE}}` | lisensi (dari Pertanyaan B) |
| `{{AUTHOR}}` | `git config user.name` (atau tanya) |
| `{{DATE}}` | tanggal hari ini (YYYY-MM-DD) |
| `{{YEAR}}` | tahun ini |

Gunakan `find -exec sed` (satu invocation, robust — JANGAN pakai pola `grep | while read | sed`, substitusi bisa gagal di subshell). Delimiter `|` aman untuk nilai yang mengandung `/` (mis. "Backend / API / Service"); kalau nilai mengandung `|` atau `&`, escape dulu.

```bash
cd "$DEST"
find . -type f -not -path './.git/*' -exec sed -i \
  -e "s|{{PROJECT_NAME}}|$NAME|g" \
  -e "s|{{PROJECT_DESCRIPTION}}|$DESC|g" \
  -e "s|{{STACK}}|$STACK|g" \
  -e "s|{{PROJECT_TYPE}}|$TYPE|g" \
  -e "s|{{LICENSE}}|$LICENSE|g" \
  -e "s|{{AUTHOR}}|$AUTHOR|g" \
  -e "s|{{DATE}}|$DATE|g" \
  -e "s|{{YEAR}}|$YEAR|g" {} +
# Verifikasi: tidak ada placeholder tersisa
grep -rn '{{' . && echo "WARNING: placeholder belum terganti" || echo "OK: semua placeholder terganti"
```

### Langkah 5 — LICENSE & dashboard & git

- **LICENSE:** tulis `$DEST/LICENSE` sesuai pilihan (MIT/Apache-2.0 teks penuh). Jika "None/Proprietary", buat LICENSE singkat "All rights reserved" atau hapus referensi.
- **Dashboard:** sudah ikut tersalin di `$DEST/dashboard/dashboard.html`. Jika user tidak memilih dashboard, hapus `$DEST/dashboard`.
- **git:** jika dipilih, `cd "$DEST" && git init -b main && git add -A && git commit -m "chore: initial project scaffold"`.

### Langkah 6 — tutup

Beri ringkasan:
- Struktur yang dibuat (tree singkat).
- Cara lihat dashboard: `python3 -m http.server 8000` lalu buka `http://localhost:8000/dashboard/dashboard.html` (browser memblok `fetch()` via `file://`).
- Langkah berikut: isi `plan/PRD.md`, tambah task pertama di `docs/tasks/TODO.md`.

## Prinsip

- **Language-agnostic:** jangan menambahkan file toolchain spesifik (package.json, go.mod, dll) kecuali user minta — skeleton ini netral bahasa.
- **Markdown = source of truth:** dashboard membaca markdown saat runtime; tidak perlu build step.
- **Jangan timpa** file yang sudah ada di target tanpa konfirmasi (kalau DEST tidak kosong, tanya dulu).
