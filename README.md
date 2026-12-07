# Rumus → LaTeX

**Konverter ekspresi matematika ke LaTeX, sepenuhnya di browser.** Ketik rumus dalam teks biasa, langsung dapatkan kode LaTeX yang dirender, siap disalin atau diekspor.

> `x^2 + sqrt(2*pi)` → `x^{2} + \sqrt{2 \cdot \pi}` → *x² + √(2π)*

[![Demo](https://img.shields.io/badge/demo-GitHub%20Pages-1d4ed8?style=flat-square)](https://ikyletwar.github.io/rumus-latex/)
![No build](https://img.shields.io/badge/build-none-success?style=flat-square)
![Offline](https://img.shields.io/badge/offline-ready-success?style=flat-square)

---

## Fitur

- **Parser lokal** — ekspresi teks → LaTeX tanpa server, tanpa API key.
- **Render instan** — [KaTeX](https://katex.org/) dimuat lokal (offline, tanpa CDN).
- **Ekspor lengkap** — salin LaTeX, `$…$`, MathML, Markdown `$$…$$`, unduh PNG / SVG / `.tex`.
- **Tautan berbagi** — rumus disimpan di URL (`#f=…`).
- **Riwayat** — tersimpan di `localStorage`, klik untuk memuat ulang.
- **Toolbar simbol** — sisip pangkat, akar, integral, sigma, π, θ, ≤, →, ∞.
- **Pintasan keyboard** — `⌘/Ctrl+Enter` salin, `⌘/Ctrl+Shift+C` inline, `Esc` kosong, `?` bantuan.
- **UI editorial** — putih, minimalis, elegan, premium, responsif.

## Pola yang didukung

| Kategori | Contoh input | Hasil LaTeX |
|---|---|---|
| Pangkat / subskrip | `x^2`, `x_1`, `x^(n+1)` | `x^{2}`, `x_{1}`, `x^{n+1}` |
| Pecahan | `a/b`, `(a+b)/c` | `\frac{a}{b}`, `\frac{a+b}{c}` |
| Fungsi | `sqrt(x)`, `sin(x)`, `exp(-x^2/2)` | `\sqrt{x}`, `\sin(x)`, `\exp(...)` |
| Operator | `int_0^1 x dx`, `sum_(i=1)^n i`, `lim_(x->0) f(x)` | `\int_{0}^{1} x \,dx`, `\sum_{i=1}^{n} i`, `\lim_{x\to0} f(x)` |
| Simbol | `pi`, `theta`, `oo`, `<=`, `->`, `xx`, `pm` | `\pi`, `\theta`, `\infty`, `\le`, `\to`, `\times`, `\pm` |
| Lainnya | `2*x`, `deg`, `...` | `2 \cdot x`, `^\circ`, `\dots` |

## Menjalankan secara lokal

Tidak ada proses build. Cukup buka `index.html` di browser — semua aset sudah lokal.

```bash
# opsional, jalankan server statis
python3 -m http.server 8000
# lalu buka http://localhost:8000
```

## Struktur

```
.
├── index.html          # aplikasi (HTML + CSS + JS, satu file)
├── vendor/katex/       # KaTeX 0.19.1 + font (lokal, offline)
└── .github/workflows/  # deploy ke GitHub Pages
```

## Lisensi

MIT. KaTeX © Khan Academy, lisensi MIT.
