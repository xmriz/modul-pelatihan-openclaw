# Daftar aset visual dan screenshot

Dokumen dapat dikompilasi tanpa screenshot tambahan. Aset di bawah ini disarankan agar edisi final lebih kontekstual terhadap lingkungan pelatihan. Semua gambar harus disanitasi sebelum dimasukkan: tutup API key, token, QR, nomor telepon, alamat e-mail, user path, IP/hostname internal, chat pribadi, dan identitas peserta.

## Aset yang sudah digunakan

- `Alur Kerja ReAct.pdf`
- `Alur Kerja Plan-and-Execute.pdf`
- `Alur Kerja Reflexion.pdf`
- `Alur Kerja Multi-Agent.pdf`
- `Alur Injeksi Pengetahuan Berbasis RAG.pdf`
- `Lapisan Arsitektur Empat Tingkat pada OpenClaw.pdf`

## Screenshot yang disarankan

1. `04-openclaw-version.png` — output `openclaw --version`.
2. `04-gateway-status.png` — output status Gateway yang sehat.
3. `04-control-ui-smoke-test.png` — Control UI membalas `OPENCLAW-OK`.
4. `04-whatsapp-channel-ready.png` — output `openclaw channels status --probe` setelah channel terhubung; **jangan** menyimpan QR aktif, kode pairing, atau direktori autentikasi.
5. `05-skills-list.png` — `service-desk-triage` terlihat pada `openclaw skills list`.
6. `05-triage-agent-output.png` — satu output terstruktur dari test T01 atau T03 dengan data dummy; tampilkan seluruh field dan status review manusia.
7. `06-mcp-doctor-probe.png` — hasil `openclaw mcp doctor <name> --probe` dengan nama host sensitif ditutup.
8. `06-mcp-tool-access.png` — tampilan tool filter/deny pada Control UI.
9. `06-mcp-document-result.png` — hasil pencarian/pembacaan dokumen dummy yang menampilkan judul, versi, dan sumber.
10. `07-rag-retrieval-trace.png` — query, chunk ID, score, versi, dan source URI (dokumen uji).
11. `07-rag-answer-citations.png` — jawaban RAG dengan sitasi dan contoh abstain.
12. `08-automation-list.png` — job market update dan next run time.
13. `08-capstone-approval.png` — preview approval berisi content hash, target, channel, dan expiry.
14. `08-delivery-result.png` — pesan uji pada salah satu channel dengan recipient dummy.
15. `08-monitoring-dashboard.png` — freshness, run status, verifier, approval, dan delivery status.

## Format penyerahan

- PNG, lebar minimal 1600 piksel bila berupa screenshot.
- Gunakan zoom 100--125 persen dan tema yang konsisten.
- Crop ke area relevan, tetapi pertahankan judul panel agar konteks jelas.
- Tambahkan tanggal dan versi OpenClaw pada caption, bukan sebagai teks edit di gambar.
- Jangan memasukkan credential atau QR aktif, walaupun gambar hanya digunakan secara internal.
