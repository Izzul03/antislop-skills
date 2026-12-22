# antislop-skills

Koleksi 15 skill AI agent untuk mengurangkan gaya penulisan dan kod yang berbunyi "AI slop". Semua skill asal dikekalkan dalam folder masing-masing di bawah `skills/`.

## Kandungan

### Daripada `miqdadbadjuber/anti-slop` (7 skill)

| Skill | Fungsi |
|---|---|
| `antislop` | Peraturan teras untuk UI, laman web, teks dan komen kod |
| `antislop-code` | Kebersihan komen kod tanpa mengubah kod |
| `antislop-copywriting` | Penulisan headline, nada, CTA dan corak anti-AI |
| `antislop-human` | Kontras, papan kekunci, fokus dan kebolehcapaian |
| `antislop-layoutmobile` | Susun atur responsif dari telefon ke desktop |
| `antislop-pixel` | Hasilkan semula UI 1:1 atau spesifikasi design system daripada tangkapan skrin |
| `antislop-ui` | Warna, susun atur, komponen, gerakan dan prestasi halaman |

### Daripada sumber `npx skills add` (8 skill)

| Skill | Sumber | Fungsi |
|---|---|---|
| `anti-ai-slop-writing` | `jalaalrd/anti-ai-slop-writing` | Penulisan manusiawi, senarai perkataan terlarang dan disiplin struktur |
| `humanize` | `aashaexo/soundshuman` | Kesan 41 corak AI dalam prosa dan dokumentasi repo |
| `humanizer` | `aboudjem/humanizer-skill` | Kesan 55 corak AI dan tulis semula dalam lima profil suara |
| `humanizer-blader` | `blader/humanizer` | Tulis semula teks AI mengikut suara penulis asal |
| `no-ai-slop` | `petergyang/no-ai-slop` | Edit draf supaya lebih tajam dan manusiawi |
| `slopbeth` | `ehmo/slopkit` | Penulisan padat tanpa corak mesin, dengan penanda aras |
| `stop-slop` | `hardikpandya/stop-slop` | Buang corak penulisan AI yang mudah diramal |
| `unslop` | `cursor/plugins` | Buang tanda AI daripada sebarang teks |

Nota: `blader/humanizer` pada asalnya berdaftar sebagai `humanizer`, tetapi dinamakan `humanizer-blader` kerana bertembung nama dengan skill daripada `aboudjem/humanizer-skill`.

## Pasang

```bash
npx skills add Izzul03/antislop-skills
```

Untuk memasang satu skill sahaja:

```bash
npx skills add Izzul03/antislop-skills --skill stop-slop
```

Setiap skill juga boleh disalin terus ke folder skill agent anda, contohnya `.agents/skills/<nama-skill>/`.

## Sumber yang gagal dimuat turun

Dua sumber berikut tidak dapat dimasukkan kerana isu di pihak repositori asal:

- `stephenturner/skills --skill deslop`: repositori tidak ditemui (HTTP 404).
- `elithrar/dotfiles --skill anti-slop`: repositori wujud, tetapi tiada skill bernama `anti-slop`.

## Lesen dan atribusi

Setiap skill adalah hak cipta penulis asalnya. Fail `LICENSE` yang disertakan oleh sumber asal dikekalkan di dalam folder skill berkenaan. Lihat [ATTRIBUTION.md](ATTRIBUTION.md) untuk senarai penuh sumber dan status lesen.
