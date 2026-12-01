# Code Review Agent AI: Systematic Literature Review dan Eksperimen Evaluasi

**Proyek UAS Kelompok** | Disusun November 2026 | **Anggota:** 
1. Abdul Hafid rr (11230910000056)
2. Rayhan Aghno Zakri Setiawan (12409011030042)

> **Catatan penggunaan.** Dokumen ini adalah kerangka tulisan lengkap yang menggabungkan SLR, landasan teori, desain eksperimen, dan dokumentasi. Bagian literatur memakai sumber nyata yang sudah ditemukan lewat pencarian. Bagian hasil eksperimen (Bab 6) sengaja **masih kosong** karena eksperimen harus dijalankan oleh kelompok; jangan mengisinya dengan angka karangan. Bagian bertanda **[ISI]** perlu dilengkapi tim.

---

## Abstrak

Code review adalah praktik memeriksa perubahan kode sebelum digabungkan ke basis kode utama untuk menjaga kualitas, namun memakan waktu pengembang. Seiring berkembangnya Large Language Model (LLM), muncul *code review agent*: sistem AI yang tidak hanya membaca diff, tetapi menjelajahi repositori, memakai alat bantu, dan memberi komentar review. Makalah ini (1) merangkum literatur melalui systematic literature review (SLR) berbasis protokol PICOC dan alur seleksi gaya PRISMA, (2) memaparkan landasan teori, dan (3) merancang serta mendokumentasikan eksperimen perbandingan tiga konfigurasi reviewer: diff-only, diff dengan konteks repositori, dan agen multi-langkah. Metrik utama adalah precision, recall, F1, dan tingkat false positive terhadap bug yang disisipkan pada kode uji. **[ISI: satu kalimat temuan utama setelah eksperimen selesai]**

**Kata kunci:** code review, LLM, agen AI, systematic literature review, evaluasi, benchmark

---

## 1. Pendahuluan

### 1.1 Latar belakang

Modern code review adalah proses ketika rekan setim menilai perubahan kode sebelum merge. Prosesnya efektif tetapi mahal: pengembang menghabiskan banyak waktu membaca dan mengomentari kode orang lain. Karena itu, otomatisasi code review menjadi topik riset yang aktif.

Penelitian awal memakai model pra-latih khusus code review seperti CodeReviewer (2022), lalu bergeser ke LLM serbaguna yang di-fine-tune (LLaMA-Reviewer, 2023). Generasi terbaru adalah **agen**: reviewer yang menjelajahi repositori, mencari konteks, dan menyusun temuan secara bertahap. Perusahaan juga mulai melaporkan pengalaman industri, misalnya laporan Ericsson (2025) dan evaluasi daring skala besar di Atlassian (2026).

### 1.2 Rumusan masalah

- **RQ1.** Apa tugas, teknik, dan tren utama dalam otomatisasi code review berbasis AI?
- **RQ2.** Bagaimana kualitas code review agent dievaluasi (dataset, metrik, benchmark) dan apa keterbatasannya?
- **RQ3.** Apa temuan empiris tentang efektivitas dan tantangan code review agent?
- **RQ4 (eksperimen).** Apakah penambahan konteks repositori dan alur agentik meningkatkan kemampuan menemukan bug dibanding review diff-only, dan berapa biayanya?

### 1.3 Tujuan dan kontribusi

Kontribusi proyek ini: ringkasan literatur terstruktur, protokol dan hasil seleksi studi, rancangan eksperimen yang dapat direplikasi, serta dokumentasi alat dan konfigurasi.

---

## 2. Landasan Teori

### 2.1 Modern code review

Code review adalah penilaian kode oleh sesama pengembang untuk meningkatkan kualitas. Dalam literatur otomatisasi, tiga tugas inti yang sering dipakai (Li dkk., 2022) adalah: (a) *code change quality estimation*, memprediksi apakah sebuah diff butuh komentar review; (b) *review comment generation*, menghasilkan komentar; dan (c) *code refinement*, memperbaiki kode berdasarkan komentar reviewer. Tinjauan Tufano dan Bavota (2025) menunjukkan cakupan yang jauh lebih luas: terdapat 34 tugas review yang pernah diotomatisasi.

### 2.2 Dari model pra-latih ke LLM dan agen

1. **Model pra-latih khusus.** CodeReviewer memakai arsitektur encoder-decoder dengan empat tugas pra-latih (diff tag prediction, denoising code diff, denoising review comment, review comment generation), dilatih pada data nyata dari sembilan bahasa pemrograman.
2. **LLM dengan fine-tuning efisien.** LLaMA-Reviewer menerapkan parameter-efficient fine-tuning (PEFT) pada LLaMA dan menunjukkan bahwa bahkan model 6,7 miliar parameter dapat menyamai model yang dirancang khusus untuk code review.
3. **LLM dengan prompting dan konteks.** Review dilakukan tanpa pelatihan ulang, dengan prompt yang memuat diff dan konteks tambahan.
4. **Agen.** LLM diberi alat (membaca berkas, mencari simbol, menjalankan tes) dan alur multi-langkah, kadang dengan beberapa agen reviewer yang berfokus pada aspek berbeda.

### 2.3 Definisi code review agent

Dalam makalah ini, *code review agent* adalah sistem berbasis LLM yang menerima perubahan kode (diff atau pull request), secara otonom memutuskan konteks tambahan yang perlu dibaca dari repositori, dan menghasilkan temuan terstruktur (lokasi, kategori, penjelasan, saran perbaikan). Pembeda utama dari review satu-kali adalah adanya eksplorasi lingkungan dan perencanaan.

### 2.4 Teori pendukung

- **Task-Technology Fit (TTF).** Salah satu studi pemetaan menggunakan TTF untuk menilai kecocokan antara karakteristik tugas pembuatan dan review kode dengan atribut teknologi LLM. TTF berguna sebagai lensa adopsi: agen berguna bila kemampuannya cocok dengan tugas review.
- **Evaluasi precision-recall.** Review otomatis dinilai dari kemampuan menemukan masalah nyata (recall) tanpa membanjiri pengembang dengan komentar keliru (precision). Komentar palsu menurunkan kepercayaan, sehingga kedua sisi sama penting.
- **LLM-as-a-judge.** Sejumlah benchmark memakai LLM untuk mencocokkan temuan agen dengan temuan acuan. Pendekatan ini skalabel tetapi memiliki bias dan ketidakpastian yang harus dilaporkan.

---

## 3. Metodologi SLR

SLR mengikuti pedoman Kitchenham dan pelaporan gaya PRISMA. **[ISI: tim memverifikasi dan menjalankan protokol ini sendiri.]**

### 3.1 Kerangka PICOC

| Unsur | Isi |
| --- | --- |
| Population | Proses code review perangkat lunak (open source dan industri) |
| Intervention | LLM dan agen AI untuk review kode |
| Comparison | Review manual, alat statis, atau model non-LLM |
| Outcome | Akurasi temuan, kualitas komentar, waktu, biaya, adopsi |
| Context | Studi empiris, benchmark, dan laporan industri 2018 hingga 2026 |

### 3.2 Sumber dan string pencarian

Database: IEEE Xplore, ACM Digital Library, Scopus, SpringerLink, ScienceDirect, serta arXiv sebagai sumber preprint (dicatat terpisah).

```text
("code review" OR "pull request review" OR "review comment")
AND ("large language model" OR LLM OR "AI agent" OR "agentic" OR "generative AI")
AND (automat* OR benchmark OR evaluat* OR generation)
```

### 3.3 Kriteria inklusi dan eksklusi

| Inklusi | Eksklusi |
| --- | --- |
| Membahas otomatisasi code review dengan model pembelajaran mesin atau LLM | Hanya membahas code generation tanpa unsur review |
| Ada evaluasi empiris, benchmark, atau studi kasus industri | Opini, poster satu halaman, atau tanpa metode jelas |
| Bahasa Inggris atau Indonesia, 2018 hingga 2026 | Duplikat atau versi lama dari studi yang sama |

### 3.4 Alur seleksi

Catat jumlah di setiap tahap: identifikasi, penghapusan duplikat, penyaringan judul dan abstrak, penilaian teks penuh, studi terpilih. Dua anggota menyaring secara independen, selisih diselesaikan dengan diskusi, lalu hitung Cohen's kappa. **[ISI: angka PRISMA tim]**

Sebagai pembanding skala, SLR Tufano dan Bavota (2025) menyaring 11.165 hasil menjadi 119 studi, sedangkan studi pemetaan Siqueira dkk. (2024) memilih 19 studi dari 1.257 hasil pencarian. Skripsi Leiden (Harrewijn, 2025) menunjukkan bahwa metode SYMBALS, yang memakai active learning untuk mempercepat penyaringan, dapat dipakai bila volume literatur besar.

### 3.5 Ekstraksi data

Formulir ekstraksi per studi: tahun, jenis kontribusi, tugas review, model dan teknik, ada tidaknya arsitektur agen, dataset, metrik, bahasa pemrograman, hasil utama, deployment industri, keterbatasan.

---

## 4. Hasil SLR

### 4.1 Studi awal (seed set) yang sudah teridentifikasi

Tabel berikut adalah titik awal. Semua entri berasal dari pencarian nyata, tetapi tim wajib memeriksa ulang bibliografi lengkap setiap sumber dan menambah studi dari hasil protokol Bab 3.

| No | Studi | Tahun | Jenis | Inti kontribusi |
| --- | --- | --- | --- | --- |
| 1 | Li dkk., *Automating Code Review Activities by Large-Scale Pre-training* (CodeReviewer) | 2022 | Model | Pra-latih encoder-decoder dengan empat tugas khusus review, dataset sembilan bahasa |
| 2 | Lu dkk., *LLaMA-Reviewer* | 2023 | Model | PEFT pada LLaMA; model 6,7 miliar parameter menyamai model khusus review |
| 3 | Tufano dan Bavota, *Automating Code Review: A Systematic Literature Review* | 2025 | SLR | 119 studi, 34 tugas, dari 11.165 hasil pencarian |
| 4 | Siqueira dkk., *Generating and Reviewing Programming Codes with LLMs: A Systematic Mapping Study* | 2024 | Mapping | 19 studi dari 1.257; 23 model, 13 strategi penggunaan, 15 tantangan |
| 5 | Harrewijn, *A Systematic Literature Review of Generative AI for Code Review* (skripsi, Leiden) | 2025 | Skripsi | SLR dengan metode SYMBALS berbantuan active learning |
| 6 | Khan dkk., *A Survey of Code Review Benchmarks and Evaluation Practices in Pre-LLM and LLM Era* | 2026 | Survei | 99 makalah (58 era pra-LLM, 41 era LLM) tentang dataset dan metrik |
| 7 | Ericsson, *Automated Code Review Using LLMs at Ericsson: An Experience Report* (arXiv 2507.19115) | 2025 | Industri | Sistem review otomatis berbasis LLM di perusahaan |
| 8 | *RovoDev Code Reviewer* (arXiv 2601.01129) | 2026 | Industri | Evaluasi daring skala besar di Atlassian |
| 9 | *AACR-Bench* (arXiv 2601.19494) | 2026 | Benchmark | Benchmark multibahasa berkesadaran konteks repositori; ground truth diperkaya anotasi manusia |
| 10 | Wang dkk., *SWE-Review* (arXiv 2607.06065) | 2026 | Agen | Reviewer agentik untuk PR hasil agen coding; 1.384 PR kandidat dari 500 isu SWE-bench Verified |
| 11 | LangChain, *ReviewBench* (blog, 31 Juli 2026) | 2026 | Benchmark | Dibangun dari umpan balik PR nyata; basic harness hanya memulihkan sekitar 30% isu terkurasi |
| 12 | GitHub, *ReviewBench: An open benchmark for AI code review* | 2026 | Benchmark | 219 pull request, metrik grounded F1, hakim LLM |
| 13 | Zeng dkk., *Benchmarking and Studying the LLM-based Code Review* (arXiv 2509.01494) | 2025 | Benchmark | Studi benchmark review berbasis LLM |

*Catatan: nomor 11 dan 12 bernama sama (ReviewBench) tetapi berasal dari dua organisasi berbeda. Sebutkan penerbitnya agar tidak tertukar. Nomor 11 dan 12 adalah sumber blog, dan angka dari situ harus dilabeli sebagai bukan peer-reviewed.*

### 4.2 Sintesis per pertanyaan penelitian

**RQ1: Tugas dan teknik.** Cakupan tugas sangat luas. Tufano dan Bavota mencatat 34 tugas yang pernah diotomatisasi, mulai dari rekomendasi reviewer hingga pembuatan komentar dan perbaikan kode. Arah teknik berpindah dari model pra-latih khusus (CodeReviewer), ke LLM yang di-fine-tune secara efisien (LLaMA-Reviewer), lalu ke sistem agentik. Survei pemetaan Siqueira dkk. menambahkan bahwa pemanfaatan LLM membawa tantangan dan mekanisme penanganan yang perlu dipertimbangkan saat adopsi.

**RQ2: Evaluasi.** Survei Khan dkk. (2026) menemukan pergeseran fokus dari era pra-LLM ke era LLM, dengan tugas peer review mendominasi sekitar 60% dataset di era LLM, dan menyoroti kebutuhan benchmark yang lebih realistis. AACR-Bench menyebut dua kelemahan benchmark yang ada: ground truth dari komentar PR mentah yang berisik dan tidak lengkap, serta konteks yang terbatas pada tingkat diff. Benchmark GitHub sendiri mengakui bahwa temuan acuan dapat tidak lengkap, dan hakimnya adalah LLM, sehingga skor harus dibaca hati-hati.

**RQ3: Efektivitas dan tantangan.** Hasil SWE-Review menunjukkan bahwa review agentik mengungguli review satu-kali dengan konteks tetap, dan dapat menaikkan resolve rate pipeline hingga 10,6 poin pada skenario generate-review-revise. Di sisi lain, benchmark LangChain menunjukkan bahwa harness dasar hanya memulihkan sekitar 30% isu yang ditemukan reviewer manusia tepercaya, dan menyimpulkan bahwa strategi review sangat berpengaruh, bukan hanya pilihan model. Pada leaderboard ReviewBench GitHub, skor teratas yang tercantum untuk satu konfigurasi komersial berada sekitar 40,1% pada metrik utamanya, yang menunjukkan ruang perbaikan besar.

### 4.3 Celah penelitian

1. Benchmark sering bergantung pada komentar manusia yang tidak lengkap, sehingga recall terukur bias.
2. Biaya (token, latensi) jarang dilaporkan bersama kualitas.
3. Bukti dari konteks Indonesia dan proyek skala kecil hampir tidak ada.
4. Perbandingan terkontrol antara diff-only, konteks repositori, dan agen pada model dan dataset yang sama masih jarang, dan inilah yang diisi eksperimen kelompok.

---

## 5. Desain Eksperimen

### 5.1 Hipotesis

- **H1.** Review dengan konteks repositori menemukan lebih banyak bug daripada diff-only.
- **H2.** Review agentik multi-langkah meningkatkan recall lebih lanjut, dengan biaya token dan waktu lebih tinggi.
- **H3.** Peningkatan recall pada agen disertai kenaikan false positive yang perlu diukur, bukan diasumsikan.

### 5.2 Perangkat (bebas, usulan)

| Kebutuhan | Usulan |
| --- | --- |
| Bahasa | Python 3.11 |
| LLM | API model apa pun yang tersedia (contoh: Claude, GPT, atau model terbuka via Ollama bila anggaran terbatas) |
| Kerangka agen | Implementasi sendiri (loop tool-calling sederhana) atau LangChain/LangGraph |
| Alat agen | `read_file`, `grep_repo`, `list_dir`, `git_diff` |
| Penyimpanan hasil | CSV atau SQLite, lengkap dengan log prompt dan respons |
| Analisis | pandas, matplotlib |
| Kontrol versi | Git, repositori publik untuk replikasi |

### 5.3 Dataset

Dua sumber, dilaporkan terpisah:

1. **Bug-injection set (disarankan, terkontrol).** Ambil 3 sampai 5 repositori kecil open source (Python atau JavaScript). Buat 30 sampai 60 perubahan, masing-masing menyisipkan satu bug yang diketahui (off-by-one, null handling, kondisi balapan sederhana, kebocoran sumber daya, kerentanan injeksi, salah logika kondisi). Sertakan 30 perubahan **bersih** sebagai kontrol false positive. Catat lokasi dan jenis bug sebagai ground truth. Cantumkan bahwa bug sintetis tidak mewakili seluruh bug nyata.
2. **Sampel PR nyata (opsional).** Sampel dari dataset CodeReviewer atau PR repositori publik, dengan penilaian manual oleh dua anggota untuk menghindari ketergantungan pada komentar mentah.

### 5.4 Kondisi yang dibandingkan

| Kode | Konfigurasi | Deskripsi |
| --- | --- | --- |
| A | Diff-only | Satu prompt berisi diff saja |
| B | Diff + konteks | Diff ditambah berkas terkait yang dipilih otomatis (impor, fungsi yang dipanggil) |
| C | Agen | Loop multi-langkah dengan alat baca repositori, rencana review, lalu temuan terstruktur |

Variabel kontrol: model yang sama, suhu rendah (misal 0 sampai 0,2), format keluaran JSON yang sama, dan tiga kali pengulangan per kondisi untuk melihat variasi.

### 5.5 Format keluaran temuan

```json
{
  "findings": [
    {"file": "path.py", "line": 42, "category": "bug|security|style|perf",
     "severity": "low|medium|high", "explanation": "...", "suggestion": "..."}
  ]
}
```

### 5.6 Metrik

- **True positive:** temuan yang cocok dengan bug yang disisipkan (lokasi dalam rentang baris yang ditentukan dan kategori sesuai).
- **Precision** = TP / (TP + FP), **Recall** = TP / (TP + FN), **F1**.
- **False positive rate pada perubahan bersih:** rata-rata komentar per perubahan bersih.
- **Biaya:** total token masukan dan keluaran, serta waktu per perubahan.
- **Kualitas penjelasan (opsional):** skor manusia 1 sampai 5 pada sampel acak, dinilai oleh dua anggota, dengan kesepakatan antarpenilai.
- Bila memakai LLM-as-judge untuk pencocokan, validasi terhadap sampel manual dan laporkan kesepakatannya.

### 5.6 Prosedur

1. Siapkan repositori dan sisipkan bug, simpan ground truth.
2. Implementasikan kondisi A, B, C dengan antarmuka yang sama.
3. Jalankan semua perubahan, tiga ulangan, simpan log lengkap.
4. Hitung metrik, uji perbedaan (misal uji Wilcoxon berpasangan atau bootstrap interval kepercayaan).
5. Analisis kesalahan: kategorikan false negative dan false positive.

### 5.7 Dokumentasi teknis (isi saat praktik)

| Item | Isi |
| --- | --- |
| Struktur repositori proyek | **[ISI]** |
| Versi model dan tanggal akses | **[ISI]** |
| Prompt sistem tiap kondisi | **[ISI, lampirkan lengkap]** |
| Parameter (suhu, batas token) | **[ISI]** |
| Cara menjalankan ulang | **[ISI, perintah dan dependensi]** |
| Biaya total percobaan | **[ISI]** |

---

## 6. Hasil Eksperimen

**[ISI setelah eksperimen dijalankan. Jangan mengisi angka sebelum ada data.]**

| Kondisi | Precision | Recall | F1 | FP per perubahan bersih | Token rata-rata | Waktu rata-rata |
| --- | --- | --- | --- | --- | --- | --- |
| A: Diff-only | | | | | | |
| B: Diff + konteks | | | | | | |
| C: Agen | | | | | | |

Sertakan: grafik batang F1 dan biaya per kondisi, tabel recall per kategori bug, dan 3 sampai 5 contoh kasus (satu keberhasilan, satu kegagalan, satu false positive menarik).

---

## 7. Pembahasan

Bahas hasil terhadap hipotesis H1 sampai H3 dan hubungkan dengan literatur: apakah temuan sejalan dengan klaim SWE-Review bahwa review agentik lebih baik daripada review satu-kali berkonteks tetap, dan dengan temuan LangChain bahwa strategi review berpengaruh besar? Diskusikan trade-off antara recall dan beban false positive bagi pengembang, serta implikasi biaya.

### 7.1 Ancaman terhadap validitas

- **Validitas internal:** variasi acak LLM (mitigasi: ulangan dan suhu rendah), kebocoran data pelatihan bila repositori terkenal sudah dilihat model.
- **Validitas konstruk:** bug sintetis tidak sepenuhnya mewakili bug nyata; pencocokan lokasi bisa terlalu longgar atau ketat.
- **Validitas eksternal:** sedikit repositori dan bahasa, satu keluarga model.
- **Validitas SLR:** bias publikasi, dominasi preprint, sumber blog yang tidak ditelaah sejawat, dan literatur yang bergerak cepat.

---

## 8. Kesimpulan dan Saran

**[ISI: ringkas jawaban RQ1 sampai RQ4.]** Saran lanjutan: perluas ke PR nyata, uji beberapa model dan agen multi-reviewer, ukur dampak terhadap pengembang sungguhan, dan dukung bahasa serta konteks lokal.

---

## 9. Rencana Kerja Sampai Akhir Bulan

| Minggu | Pekerjaan |
| --- | --- |
| Minggu 1 | Finalisasi protokol SLR, pencarian di database, penyaringan judul dan abstrak; siapkan repositori dan bug-injection set |
| Minggu 2 | Teks penuh dan ekstraksi data SLR; implementasi kondisi A, B, C |
| Minggu 3 | Jalankan eksperimen, kumpulkan log; sintesis SLR |
| Minggu 4 | Analisis, penulisan bab hasil dan pembahasan, rapikan sitasi, presentasi |

Saran pembagian peran: (1) pemimpin SLR dan penulisan, (2) pencarian dan seleksi literatur, (3) implementasi agen, (4) dataset dan evaluasi, (5) dokumentasi dan presentasi.

---

## Daftar Pustaka (awal)

Format disederhanakan; rapikan ke gaya sitasi yang diminta dosen (APA atau IEEE) dan lengkapi detail venue dari halaman sumber.

1. Li, Z., Lu, S., Guo, D., Duan, N., Jannu, S., Jenks, G., dkk. (2022). *Automating Code Review Activities by Large-Scale Pre-training*. arXiv:2203.09095.
2. Lu, J., Yu, L., Li, X., Yang, L., Zuo, C. (2023). *LLaMA-Reviewer: Advancing Code Review Automation with Large Language Models through Parameter-Efficient Fine-Tuning*. arXiv:2308.11148.
3. Tufano, R., Bavota, G. (2025). *Automating Code Review: A Systematic Literature Review*. arXiv:2503.09510.
4. Siqueira, S. W. M., dos Santos, R. P. (2024). *Generating and Reviewing Programming Codes with LLMs: A Systematic Mapping Study*. SBSI 2024. https://sol.sbc.org.br/index.php/sbsi/article/view/30892
5. van Harrewijn, D. (2025). *A Systematic Literature Review of Generative AI for Code Review*. Skripsi, Leiden University. https://theses.liacs.nl/pdf/2024-2025-HarrewijnDvanDavid.pdf
6. Khan, T. I., Wang, S., Zhang, H., Chen, T.-H. (2026). *A Survey of Code Review Benchmarks and Evaluation Practices in Pre-LLM and LLM Era*. arXiv:2602.13377.
7. Ericsson (2025). *Automated Code Review Using Large Language Models at Ericsson: An Experience Report*. arXiv:2507.19115.
8. *RovoDev Code Reviewer: A Large-Scale Online Evaluation of LLM-based Code Review Automation at Atlassian* (2026). arXiv:2601.01129.
9. *AACR-Bench* (2026). arXiv:2601.19494.
10. Wang, R., Chen, J., Wang, S., dkk. (2026). *SWE-Review: Closing the Loop on Issue Resolution with Agentic Code Review*. arXiv:2607.06065.
11. Zeng, Z., dkk. (2025). *Benchmarking and Studying the LLM-based Code Review*. arXiv:2509.01494.
12. LangChain (2026, 31 Juli). *ReviewBench* (pengumuman benchmark, blog). Sumber non-peer-reviewed.
13. GitHub (2026). *ReviewBench: An open benchmark for AI code review*. https://github.blog/ai-and-ml/github-copilot/reviewbench-an-open-benchmark-for-ai-code-review/ Sumber non-peer-reviewed.
14. Kitchenham, B., Charters, S. (2007). *Guidelines for performing systematic literature reviews in software engineering*. EBSE Technical Report.
15. Page, M. J., dkk. (2021). The PRISMA 2020 statement. *BMJ*, 372, n71.

---

## Lampiran A. Kode Eksperimen (Python)

Kode ini mengimplementasikan Bab 5: tiga kondisi reviewer (A diff-only, B diff + konteks, C agen), evaluasi otomatis terhadap ground truth, dan analisis hasil. Kode belum dijalankan oleh penulis dokumen ini, jadi uji dulu pada 2 sampai 3 kasus sebelum menjalankan seluruh dataset. Model dan API bebas diganti; contoh memakai Anthropic SDK dan model dibaca dari variabel lingkungan.

### A.1 Persiapan

```bash
pip install anthropic pandas scipy
export ANTHROPIC_API_KEY=isi_kunci_api
export REVIEW_MODEL=claude-sonnet-5-5   # ganti sesuai model yang dipakai
```

Struktur folder:

```text
project/
  harness.py           # reviewer A, B, C + evaluasi + runner
  analyze.py           # rekap metrik dan uji statistik
  cases/
    meta.json          # ground truth semua kasus
    case01/
      repo/            # isi repositori SESUDAH perubahan
      change.diff      # hasil git diff perubahan
    case02/ ...
```

Buat `change.diff` dengan `git diff sebelum sesudah > change.diff` pada repositori yang sudah disisipi bug. Nomor baris ground truth mengacu pada file **sesudah** perubahan. Format `cases/meta.json`:

```json
[
  {"id": "case01", "has_bug": true, "bug_file": "app/utils.py",
   "bug_start": 41, "bug_end": 43, "bug_category": "bug"},
  {"id": "case02", "has_bug": false, "bug_file": "",
   "bug_start": 0, "bug_end": 0, "bug_category": ""}
]
```

### A.2 `harness.py`

```python
import os, json, time, sys
from pathlib import Path
import anthropic

MODEL = os.environ.get('REVIEW_MODEL', 'claude-sonnet-5-5')
client = anthropic.Anthropic()  # membaca ANTHROPIC_API_KEY dari environment
NL = chr(10)
MAX_STEPS = 8    # batas langkah agen (kondisi C)
REPEATS = 3      # jumlah ulangan per kondisi
CASES_DIR = Path('cases')

SYSTEM = NL.join([
    'Kamu adalah code reviewer senior.',
    'Cari bug fungsional, masalah keamanan, dan kesalahan logika pada perubahan kode.',
    'Laporkan hanya masalah nyata yang kamu yakini. Jangan komentar gaya jika tidak berdampak.',
    'Nomor baris merujuk ke versi file SESUDAH perubahan.',
    'Akhiri dengan memanggil submit_findings. Kirim list kosong jika tidak ada masalah nyata.',
])

# ---------- definisi alat ----------
SUBMIT = {
    'name': 'submit_findings',
    'description': 'Kirim hasil review akhir.',
    'input_schema': {
        'type': 'object',
        'properties': {
            'findings': {'type': 'array', 'items': {
                'type': 'object',
                'properties': {
                    'file': {'type': 'string'},
                    'line': {'type': 'integer'},
                    'category': {'type': 'string', 'enum': ['bug', 'security', 'style', 'perf']},
                    'severity': {'type': 'string', 'enum': ['low', 'medium', 'high']},
                    'explanation': {'type': 'string'},
                    'suggestion': {'type': 'string'},
                },
                'required': ['file', 'line', 'category', 'severity', 'explanation'],
            }},
        },
        'required': ['findings'],
    },
}
READ_FILE = {
    'name': 'read_file',
    'description': 'Baca file di repositori dengan nomor baris. Default baris 1 sampai 200.',
    'input_schema': {'type': 'object', 'properties': {
        'path': {'type': 'string'}, 'start': {'type': 'integer'}, 'end': {'type': 'integer'}},
        'required': ['path']},
}
GREP = {
    'name': 'grep_repo',
    'description': 'Cari teks (substring, bukan regex) di semua file kode repositori.',
    'input_schema': {'type': 'object', 'properties': {'pattern': {'type': 'string'}},
        'required': ['pattern']},
}
LIST_DIR = {
    'name': 'list_dir',
    'description': 'Daftar isi direktori di repositori.',
    'input_schema': {'type': 'object', 'properties': {'path': {'type': 'string'}},
        'required': ['path']},
}

def safe(root, rel):
    base = root.resolve()
    p = (base / rel).resolve()
    if p != base and base not in p.parents:
        raise ValueError('path di luar repositori')
    return p

def t_read_file(root, path, start=1, end=200):
    lines = safe(root, path).read_text(errors='replace').splitlines()
    chunk = lines[max(start, 1) - 1:end]
    return NL.join(f'{i}: {l}' for i, l in enumerate(chunk, max(start, 1)))

def t_grep(root, pattern):
    hits = []
    for p in root.rglob('*'):
        if p.is_file() and '.git' not in p.parts and p.suffix in ('.py', '.js', '.ts', '.java', '.go'):
            for i, l in enumerate(p.read_text(errors='replace').splitlines(), 1):
                if pattern in l:
                    hits.append(f'{p.relative_to(root)}:{i}: {l.strip()}')
                    if len(hits) >= 30:
                        return NL.join(hits)
    return NL.join(hits) or 'tidak ada hasil'

def t_list_dir(root, path):
    d = safe(root, path)
    return NL.join(sorted(x.name + ('/' if x.is_dir() else '') for x in d.iterdir()))

def run_tool(root, name, args):
    try:
        if name == 'read_file':
            return t_read_file(root, args['path'], args.get('start', 1), args.get('end', 200))
        if name == 'grep_repo':
            return t_grep(root, args['pattern'])
        if name == 'list_dir':
            return t_list_dir(root, args['path'])
        return 'alat tidak dikenal'
    except Exception as e:
        return f'error: {e}'

# ---------- pemanggilan model ----------
def call(messages, tools, force=None):
    kw = dict(model=MODEL, max_tokens=2000, temperature=0.0,
              system=SYSTEM, messages=messages, tools=tools)
    # jika model menolak parameter temperature, hapus baris di atas dan catat di dokumentasi
    if force:
        kw['tool_choice'] = {'type': 'tool', 'name': force}
    return client.messages.create(**kw)

def extract(resp):
    for b in resp.content:
        if b.type == 'tool_use' and b.name == 'submit_findings':
            return b.input.get('findings', [])
    return None

def add_usage(tot, r):
    tot['in'] += r.usage.input_tokens
    tot['out'] += r.usage.output_tokens

def changed_files(diff):
    out = []
    for l in diff.splitlines():
        if l.startswith('+++ b/'):
            out.append(l[6:].strip())
    return out

# ---------- kondisi A, B, C ----------
def review_a(case):
    diff = (case['dir'] / 'change.diff').read_text()
    tot = {'in': 0, 'out': 0, 'steps': 1}
    msgs = [{'role': 'user', 'content': 'Review perubahan berikut:' + NL + diff}]
    r = call(msgs, [SUBMIT], force='submit_findings')
    add_usage(tot, r)
    return extract(r) or [], tot

def review_b(case):
    root = case['dir'] / 'repo'
    diff = (case['dir'] / 'change.diff').read_text()
    ctx = []
    for f in changed_files(diff):
        ctx.append('=== ' + f + ' (isi lengkap sesudah perubahan) ===')
        ctx.append(t_read_file(root, f, 1, 400))
    tot = {'in': 0, 'out': 0, 'steps': 1}
    text = 'Review perubahan berikut.' + NL + diff + NL + 'Konteks file:' + NL + NL.join(ctx)
    r = call([{'role': 'user', 'content': text}], [SUBMIT], force='submit_findings')
    add_usage(tot, r)
    return extract(r) or [], tot

def review_c(case):
    root = case['dir'] / 'repo'
    diff = (case['dir'] / 'change.diff').read_text()
    tot = {'in': 0, 'out': 0, 'steps': 0}
    first = ('Review perubahan berikut. Jelajahi repositori dengan alat yang tersedia '
             'sebelum menyimpulkan.' + NL + diff)
    msgs = [{'role': 'user', 'content': first}]
    tools = [READ_FILE, GREP, LIST_DIR, SUBMIT]
    for _ in range(MAX_STEPS):
        r = call(msgs, tools)
        add_usage(tot, r)
        tot['steps'] += 1
        found = extract(r)
        if found is not None:
            return found, tot
        msgs.append({'role': 'assistant', 'content': r.content})
        results = [{'type': 'tool_result', 'tool_use_id': b.id,
                    'content': run_tool(root, b.name, b.input)}
                   for b in r.content if b.type == 'tool_use']
        if not results:
            break
        msgs.append({'role': 'user', 'content': results})
    msgs.append({'role': 'user', 'content': 'Batas langkah tercapai. Kirim temuan sekarang.'})
    r = call(msgs, [SUBMIT], force='submit_findings')
    add_usage(tot, r)
    return extract(r) or [], tot

REVIEWERS = {'A': review_a, 'B': review_b, 'C': review_c}

# ---------- evaluasi ----------
def is_hit(f, case, tol=3):
    fn = f.get('file') or ''
    same_file = bool(fn) and (fn.endswith(case['bug_file']) or case['bug_file'].endswith(fn))
    line = f.get('line', -999)
    return same_file and case['bug_start'] - tol <= line <= case['bug_end'] + tol

def score(case, findings):
    if case['has_bug']:
        hits = [f for f in findings if is_hit(f, case)]
        tp = 1 if hits else 0
        fp = len(findings) - len(hits)
        fn = 0 if hits else 1
    else:
        tp, fp, fn = 0, len(findings), 0
    return tp, fp, fn

# ---------- runner ----------
def main(out='results.jsonl'):
    metas = json.loads((CASES_DIR / 'meta.json').read_text())
    done = set()
    if Path(out).exists():
        for l in Path(out).read_text().splitlines():
            r = json.loads(l)
            done.add((r['cond'], r['rep'], r['case']))
    for rep in range(1, REPEATS + 1):
        for cond, fn in REVIEWERS.items():
            for m in metas:
                if (cond, rep, m['id']) in done:
                    continue  # lanjutkan jika proses terputus
                case = dict(m, dir=CASES_DIR / m['id'])
                t0 = time.time()
                try:
                    findings, tot = fn(case)
                except Exception as e:
                    print('gagal', cond, rep, m['id'], e, file=sys.stderr)
                    continue
                sec = time.time() - t0
                tp, fp, fnn = score(m, findings)
                row = {'cond': cond, 'rep': rep, 'case': m['id'], 'has_bug': m['has_bug'],
                       'tp': tp, 'fp': fp, 'fn': fnn, 'in': tot['in'], 'out': tot['out'],
                       'steps': tot['steps'], 'sec': round(sec, 2), 'findings': findings}
                with open(out, 'a') as fh:
                    fh.write(json.dumps(row, ensure_ascii=False) + NL)
                print(cond, rep, m['id'], 'TP/FP/FN =', tp, fp, fnn)

if __name__ == '__main__':
    main()
```

### A.3 `analyze.py`

```python
import pandas as pd
from scipy.stats import wilcoxon

df = pd.read_json('results.jsonl', lines=True)

def agg(g):
    tp, fp, fn = g.tp.sum(), g.fp.sum(), g.fn.sum()
    p = tp / (tp + fp) if tp + fp else 0.0
    r = tp / (tp + fn) if tp + fn else 0.0
    f1 = 2 * p * r / (p + r) if p + r else 0.0
    clean = g[~g.has_bug.astype(bool)]
    return pd.Series({
        'precision': p, 'recall': r, 'f1': f1,
        'fp_per_clean': clean.fp.mean() if len(clean) else float('nan'),
        'tokens': (g['in'] + g['out']).mean(),
        'sec': g.sec.mean(),
    })

# metrik per ulangan, lalu rata-rata dan simpangan baku antar ulangan
per_run = df.groupby(['cond', 'rep']).apply(agg)
summary = per_run.groupby('cond').agg(['mean', 'std']).round(3)
print(summary.to_string())
summary.to_csv('summary.csv')

# deteksi per kasus bug (rata-rata antar ulangan), uji berpasangan
d = df[df.has_bug.astype(bool)].groupby(['cond', 'case']).tp.mean().unstack(0)
for a, b in [('A', 'B'), ('B', 'C'), ('A', 'C')]:
    try:
        print(a, 'vs', b, 'p-value Wilcoxon =', round(wilcoxon(d[a], d[b]).pvalue, 4))
    except ValueError as e:
        print(a, 'vs', b, 'tidak dapat diuji:', e)

# recall per kategori bug
meta = pd.read_json('cases/meta.json')[['id', 'bug_category']].rename(columns={'id': 'case'})
cat = df[df.has_bug.astype(bool)].merge(meta, on='case')
print(cat.groupby(['bug_category', 'cond']).tp.mean().unstack().round(2).to_string())
```

### A.4 Cara menjalankan

1. Uji kecil: ubah `REPEATS = 1` dan sementara isi `meta.json` dengan 2 kasus, lalu jalankan `python harness.py`.
2. Periksa `results.jsonl`, terutama isi `findings`, untuk memastikan aturan pencocokan (`tol=3` baris) masuk akal. Sesuaikan toleransi lalu catat di Bab 5.6.
3. Jalankan penuh dengan `REPEATS = 3`: `python harness.py`. Proses bisa dilanjutkan bila terputus karena kasus yang sudah selesai dilewati.
4. Rekap: `python analyze.py`, lalu salin angka dari `summary.csv` ke tabel Bab 6.

### A.5 Catatan penting

- **Biaya.** Kondisi C memakai paling banyak `MAX_STEPS` panggilan per kasus. Dengan 60 kasus, 3 kondisi, dan 3 ulangan, jumlah panggilan bisa mencapai ribuan. Hitung estimasi biaya dari 2 kasus uji sebelum menjalankan penuh.
- **Model lokal.** Jika memakai model terbuka lewat Ollama atau API lain, ganti fungsi `call` dan `extract` agar sesuai format tool-calling penyedia tersebut. Bagian lain tidak berubah.
- **Keamanan alat agen.** Fungsi `safe` membatasi akses ke dalam folder repositori. Jangan menambah alat yang menjalankan kode tanpa sandbox.
- **Keterbatasan pencocokan.** Aturan hit berbasis file dan rentang baris tidak menilai apakah penjelasan benar. Untuk sampel acak, nilai kualitas penjelasan secara manual (Bab 5.6).
- **Bukti replikasi.** Simpan `results.jsonl`, versi model, tanggal eksekusi, dan commit Git harness untuk dilampirkan sebagai artefak.