# Agent Skills

Kumpulan skill reusable untuk Codex dan agent yang kompatibel. Setiap skill berada di foldernya masing-masing dan memiliki file utama `SKILL.md`.

**English:** [README.md](README.md)

## Skill tersedia

| Skill | Fungsi |
| --- | --- |
| [`atomic-commits`](skills/atomic-commits/SKILL.md) | Membagi perubahan kode menjadi commit Git yang fokus, mudah ditinjau, ditelusuri, dan dibatalkan. |
| [`audit-to-subtasks`](skills/audit-to-subtasks/SKILL.md) | Mengubah temuan audit menjadi folder Markdown berisi indeks dan subtask siap dikerjakan agent, dengan dependensi dan verifikasi. |
| [`ai-search-audit`](skills/ai-search-audit/SKILL.md) | Mengaudit GEO, AEO, visibilitas pencarian AI, dan SEO teknis/on-page/off-page website berdasarkan bukti. |
| [`ai-search-implement`](skills/ai-search-implement/SKILL.md) | Menerapkan dan menguji perbaikan pencarian AI berdasarkan temuan audit pada codebase website. |

## Instalasi di Codex

Jalankan instruksi berikut melalui Codex:

```text
$skill-installer install https://github.com/yawpie/agent-skills/tree/main/skills/atomic-commits
$skill-installer install https://github.com/yawpie/agent-skills/tree/main/skills/audit-to-subtasks
$skill-installer install https://github.com/yawpie/agent-skills/tree/main/skills/ai-search-audit
$skill-installer install https://github.com/yawpie/agent-skills/tree/main/skills/ai-search-implement
```

Jika skill belum terbaca, restart Codex.

Alternatifnya, clone repository lalu salin folder skill yang diinginkan dari `skills/` ke `~/.codex/skills/` (Windows: `%USERPROFILE%\.codex\skills\`).

## Cara menggunakan

Panggil `$atomic-commits` secara eksplisit atau sampaikan permintaan terkait pembagian commit. Skill tidak akan membuat commit tanpa izin pengguna.

```text
$atomic-commits Pisahkan perubahan saya menjadi commit-commit logis, jalankan pemeriksaan, dan jangan sertakan perubahan di luar tugas ini.
```

Gunakan `$audit-to-subtasks` untuk menyusun rencana remediasi dari audit yang sudah ada (tanpa mengubah kode secara default):

```text
$audit-to-subtasks Ubah docs/audit.md menjadi folder audit-remediation/ berisi indeks dan satu file Markdown untuk setiap subtask. Sertakan ID temuan, dependensi, acceptance criteria, dan validasi.
```

Audit website, lalu terapkan temuan yang terverifikasi pada codebase:

```text
$ai-search-audit Audit https://example.com untuk GEO, AEO, dan pencarian AI. Buat ai-search-audit.md dengan bukti dan acceptance criteria.
$ai-search-implement Terapkan temuan terverifikasi dari ai-search-audit.md pada repository ini. Uji secara lokal tanpa deploy.
```

Pilih mode quick (default), full, atau pre-launch. Referensi dibaca sesuai kebutuhan; tindakan eksternal dan fakta bisnis yang belum terverifikasi tetap memerlukan keputusan pemilik.

Untuk backlog yang besar, gunakan `$audit-to-subtasks` sebagai tahap perencanaan di antara kedua skill.

## Kontribusi dan lisensi

Panduan kontribusi ada di [CONTRIBUTING.md](CONTRIBUTING.md). Kode dan dokumentasi disediakan dengan lisensi [MIT](LICENSE).
