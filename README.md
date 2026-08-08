# Modul Pelatihan OpenClaw untuk Enterprise

Sumber LaTeX untuk dokumen pelatihan delapan modul, mulai dari fondasi Agentic AI hingga capstone Automated Market Update berbasis Agentic AI.

## Kompilasi

Jalankan dari direktori proyek:

```powershell
latexmk -pdf -interaction=nonstopmode -halt-on-error main.tex
```

Hasil utama: `main.pdf`.

Untuk membersihkan berkas bantu:

```powershell
latexmk -c main.tex
```

## Struktur

- `main.tex`: entry point dokumen.
- `config/preamble.tex`: gaya, paket, warna, header, dan komponen visual.
- `frontmatter/cover.tex`: cover.
- `frontmatter/timeline.tex`: struktur dan ringkasan delapan modul pelatihan.
- `modules/module01.tex` sampai `modules/module08.tex`: isi delapan modul.
- `references.bib`: basis data sitasi seluruh modul.
- `resources/`: logo dan diagram sumber.

Daftar aset visual tambahan yang disarankan tersedia pada `resources/README.md`. Modul tetap dapat dikompilasi tanpa aset tambahan tersebut.
