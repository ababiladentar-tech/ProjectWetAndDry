# COUGHVID Subset Final untuk Project KA

Subset ini dibuat untuk project Kecerdasan Artifisial klasifikasi batuk kering dan batuk berdahak. Isinya hanya rekaman final yang dipakai, bukan seluruh COUGHVID.

## Isi

- `audio/` — 2.188 rekaman FLAC mono 16 kHz.
- `metadata_subset.csv` — metadata COUGHVID untuk 2.188 rekaman final, ditambah kolom `label`, `audio_path`, dan `source_format`.
- `manifest.csv` — daftar sederhana UUID, label, path audio, format sumber, codec, sample rate, kanal, durasi, dan ukuran file.
- `ringkasan.json` — ringkasan jumlah data dan aturan penyaringan.
- `checksums_sha256.txt` — checksum SHA-256 untuk memeriksa integritas file.

## Jumlah data

- Total: 2.188 rekaman
- Batuk kering (`dry`): 1.678 rekaman
- Batuk berdahak (`wet`): 510 rekaman
- Total durasi audio: 18320.9 detik

## Aturan subset

Dari 34.434 rekaman COUGHVID, diambil rekaman yang mempunyai label ahli kering/berdahak, label ahlinya tidak bertentangan, kualitasnya bukan `poor` atau `no_cough`, dan berkas audionya tersedia. Hasil akhirnya 2.188 rekaman.

Audio asli WebM/Ogg diubah menjadi FLAC mono 16 kHz agar dapat dibaca langsung oleh library Python seperti `soundfile` tanpa memerlukan ffmpeg di setiap laptop.

## Sumber

Dataset sumber adalah COUGHVID v3. Sitasi dataset: Orlandic, L., Teijeiro, T., & Atienza, D. (2021). The COUGHVID crowdsourcing dataset, a corpus for the study of large-scale cough analysis algorithms. *Scientific Data*, 8, 156. https://doi.org/10.1038/s41597-021-00937-4
