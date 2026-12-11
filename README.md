# UAS-Keamanan-Integritas-Data-Kelompok-10
Tugas UAS Mata Kuliah Keamanan dan Integritas Data   Kelompok 10.

# UAS Keamanan dan Integritas Data – Kelompok 10

## IDENTITAS KELOMPOK

**Kelompok 10**

| No. | Nama Anggota | NIM |
|---|---|---|
| 1. | Farid Agung Junaedi | 25031554105 |
| 2. |  Alfatkhul Khakim  | 25031554103 |
| 3. | M. 'Afif Al Fayyadh | 25031554127 |
| 4. |  Danies Julio Martin | 25031554195 |

**Repository GitHub:**  
https://github.com/faridajnn/UAS-Keamanan-Integritas-Data-Kelompok-10

---

Repository ini berisi dokumentasi dan hasil implementasi UAS Mata Kuliah Keamanan dan Integritas Data Kelompok 10.

## 1. Teknologi dan Algoritma

- Python dan Google Colab
- SHA-256
- AES-256-GCM
- Ed25519
- OpenPGP / Kleopatra
- ML-DSA-65

## 2. Hasil Pengujian Lima Skenario Serangan

| No. | Skenario Pengujian | Hasil |
|---|---|---|
| 1 | Membaca file terenkripsi tanpa kunci | Isi file tidak dapat dibaca |
| 2 | Mengubah satu byte file terenkripsi | Manipulasi terdeteksi, dekripsi gagal |
| 3 | Mengubah dokumen bertanda tangan digital | Verifikasi tanda tangan `False` |
| 4 | Pemalsuan identitas pengirim | Kunci Kelompok 10 ditolak, kunci penyerang terverifikasi |
| 5 | Mengubah dokumen dan menghitung ulang hash | Hash `True`, tanda tangan `False` |

## 3. Hasil Challenge Tambahan

### Challenge 1 – Blockchain Versi Dokumen

**Pemeriksaan rantai asli:** `True`

| Versi | Hash Dokumen | Hash Sebelumnya | Hash Blok |
|---|---|---|---|
| 1 | `ecb6e28307a98165...` | `0000000000000000...` | `4e7a3b75c14c73fb...` |
| 2 | `f836de0e896d1cfb...` | `4e7a3b75c14c73fb...` | `71ad4924b6e26b50...` |
| 3 | `92b5aaeeff7d9c01...` | `71ad4924b6e26b50...` | `2092f7e4d4f8bea5...` |

**Hasil pengujian manipulasi:**

| Versi | Hash Dokumen Cocok | Hash Sebelumnya Cocok | Hash Blok Cocok | Status |
|---|---|---|---|---|
| 1 | False | True | True | False |
| 2 | True | True | True | True |
| 3 | True | True | True | True |

**Validitas rantai setelah manipulasi:** `False`

### Challenge 2 – Tukar Pesan Rahasia

| Proses | Hasil |
|---|---|
| Kelompok 10 mengirim pesan ke Kelompok 1 | Berhasil ditandatangani dan dienkripsi |
| Kelompok 1 membalas Kelompok 10 | Berhasil didekripsi dan diverifikasi |
| Validitas tanda tangan | Valid |
| Status sertifikat | Fully trusted |

### Challenge 3 – Quantum-Ready

| Parameter | Ed25519 | ML-DSA-65 |
|---|---:|---:|
| Ukuran kunci publik | 32 bytes | 1.952 bytes |
| Ukuran tanda tangan | 64 bytes | 3.309 bytes |
| Waktu penandatanganan | 0,055442 ms | 131,209194 ms |
| Waktu verifikasi | 0,164512 ms | 23,532162 ms |

## 4. Notebook dan Dokumentasi

Notebook lengkap pengerjaan UAS:

[UAS_KID_KELOMPOK_10.ipynb](UAS_KID_KELOMPOK_10.ipynb)

---

**KELOMPOK 10**  
UAS Mata Kuliah Keamanan dan Integritas Data
