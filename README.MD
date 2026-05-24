# 📘 RAG Parameter Exploration Assignment

Pada tugas ini kamu akan bereksperimen dengan **6 parameter utama Retrieval-Augmented Generation (RAG)** menggunakan **RAG Playground**.

### 🎯 Tujuan Pembelajaran

Kamu akan:

✅ Memahami **apa fungsi** masing-masing parameter RAG

✅ Mengamati **pengaruh** tuning terhadap kualitas jawaban vs kecepatan

✅ Belajar **trade-off** antara retrieval & generation

✅ Menulis **insight praktis** dari eksperimen yang kamu lakukan

> **Tools sudah disediakan.** Kamu **tidak perlu ngoding**, hanya ubah nilai parameter di file `app.py` & restart server.

### ⚠️ Notes Penting

- **Ikuti video di LMS jika kamu kebingungan.**
- **Sediakan penyimpanan at least 2GB**, akan ada download model yang cukup besar ke laptopmu.
- **Hapus proyek ini kalau sudah selesai**, biar laptop-mu tidak tercekik.
- **Ketika proyek ini sudah diisi & dikerjakan di bawah, upload ke GitHub.**

---

## ⚙️ Parameter yang Diuji

Semua parameter berikut dapat ditemukan di file `app.py`:

```python
# Buka app.py, cari bagian KONFIGURASI INTI
CHUNK_SIZE = 300
TOP_K_INITIAL = 20
FINAL_TOP_M = 5
USE_RERANKER = True
TEMPERATURE = 0.2
GROQ_MODEL = "llama-3.1-8b-instant"
```

---

### 📏 1. CHUNK_SIZE

```python
CHUNK_SIZE = 300  # ubah angka ini
```

**Apa itu CHUNK_SIZE?**

Saat dokumen PDF diupload, teksnya dipotong-potong menjadi bagian kecil (chunk) agar bisa diproses dan dicari. `CHUNK_SIZE` menentukan berapa banyak **kata** per potongan.

**Fungsi:** *(Jelaskan dengan kata-katamu sendiri apa fungsi dari CHUNK_SIZE)*

> Jawab: CHUNK_SIZE menentukan seberapa besar potongan teks yang dibuat saat dokumen PDF diproses. Misalnya, dengan CHUNK_SIZE = 300, setiap chunk berisi maksimal 300 kata. Fungsinya adalah mengatur seberapa besar "blok informasi" yang akan dicocokkan dengan pertanyaan pengguna

**Pengaruhnya:**

| Range Nilai | Efek |
| --- | --- |
| **Kecil (100–200)** | Presisi tinggi karena setiap chunk sangat spesifik, tapi risiko konteks terpotong besar,satu chunk mungkin tidak cukup untuk menjawab pertanyaan yang butuh beberapa kalimat berurutan |
| **Sedang (250–400)** ⭐ Recommended | Keseimbangan antara presisi dan kelengkapan konteks. Chunk cukup besar untuk menyimpan satu ide utuh, tapi tidak terlalu besar sehingga masih relevan saat dicari dengan vektor. |
| **Besar (500–1000)** | Setiap chunk mengandung lebih banyak informasi, tapi vektor embedding-nya menjadi "rata-rata" dari terlalu banyak topik, pencarian jadi kurang presisi dan chunk yang tidak relevan bisa ikut terbawa. |

**Pertanyaan Refleksi:**

* Chunk besar atau kecil yang lebih tepat untuk dokumen yang kamu tes? Mengapa?
  > Jawab: saya menggunakan dokumen yang 5 page manual dan mendapat chunck sedang (350) lebih cocok.Chunk kecil berisiko memotong penjelasan di tengah-tengah, sementara chunk besar membuat embedding terlalu umum sehingga hasil pencarian kurang akurat.

* Apa yang terjadi kalau jawaban terasa "terpotong" atau kurang konteks? Parameter mana yang harus diubah?
  > Jawab: dapat menaikan nilai CHUNK_SIZE agar setiap potongan mengandung lebih banyak informasi,bisa juga menaikan CHUNK_OVERLAP pada seksi non-tunable agarr informasi di batas antar-chunk tidak hilang

---

### 🔍 2. TOP_K_INITIAL

```python
TOP_K_INITIAL = 20
```

**Apa itu TOP_K_INITIAL?**

Setelah pertanyaan diubah jadi vektor, sistem mencari chunk yang paling mirip. `TOP_K_INITIAL` menentukan berapa banyak **kandidat awal** yang diambil dari hasil pencarian vektor sebelum di-filter/rerank.

**Fungsi:** *(Jelaskan dengan kata-katamu sendiri apa fungsi dari TOP_K_INITIAL)*

> Jawab: TOP_K_INITIAL menentukan berapa banyak chunk kandidat yang diambil dari hasil pencarian vektor tahap pertama. Ini adalah "jaring" awal sebelum disaring lebih ketat oleh reranker. Semakin besar nilainya, semakin banyak kandidat yang dipertimbangkan sebelum dipilih yang terbaik.

**Pengaruhnya:**

| Range Nilai | Efek |
| --- | --- |
| **Kecil (5–10)** | Proses cepat, tapi recall rendah ada risiko chunk yang sebenarnya relevan tidak masuk ke kandidat awal sama sekali, sehingga reranker tidak bisa menyelamatkannya. |
| **Sedang (15–25)** ⭐ Recommended | Cukup banyak kandidat untuk reranker bekerja optimal tanpa membebani proses terlalu berat. Recall terjaga, latency tetap wajar. |
| **Besar (30–50)** | Recall semakin tinggi karena lebih banyak chunk ditimbang, tapi waktu reranking meningkat signifikan karena reranker harus memproses lebih banyak query dan chunk. |

> 💡 **Catatan:** Nilai ini hanya berpengaruh signifikan jika `USE_RERANKER = True`. Tanpa reranker, yang dipakai langsung hanya `FINAL_TOP_M` teratas.

**Pertanyaan Refleksi:**

* Apakah top-k kecil (5–10) cukup untuk dataset kamu? Jelaskan alasannya.
  > Jawab: untuk dokument 1 page cukup karena chucknya tidak banyak,namun pada saat test dokumen 5 page dengan topik manual dapat melewatkan chunk penting yang skornya tidak teratas tapi tetap relevan secara semantik.

* Apa hubungan antara `TOP_K_INITIAL` dan `USE_RERANKER`?
  > Jawab: Keduanya bekerja berpasangan. TOP_K_INITIAL menentukan berapa banyak kandidat yang "lolos" dari vector search, lalu reranker yang mengurutkan ulang kandidat tersebut secara lebih akurat. Jika USE_RERANKER = False, TOP_K_INITIAL tidak berpengaruh banyak karena sistem langsung mengambil FINAL_TOP_M teratas dari cosine similarity tanpa evaluasi ulang.

---

### 📋 3. FINAL_TOP_M

```python
FINAL_TOP_M = 5
```

**Apa itu FINAL_TOP_M?**

Dari sekian banyak kandidat yang ditemukan, hanya **M teratas** (setelah reranking) yang dikirim ke LLM sebagai konteks untuk menjawab pertanyaan.

**Fungsi:** *(Jelaskan dengan kata-katamu sendiri apa fungsi dari FINAL_TOP_M)*

> Jawab: FINAL_TOP_M menentukan berapa banyak chunk yang akhirnya dikirim ke LLM sebagai konteks untuk menjawab pertanyaan. Ini adalah "output" dari proses retrieval jumlah chunk yang benar-benar dibaca oleh model bahasa.

**Pengaruhnya:**

| Range Nilai | Efek |
| --- | --- |
| **Sedikit (2–3)** | Jawaban lebih fokus dan latency rendah, tapi berisiko melewatkan informasi penting jika pertanyaan butuh konteks dari beberapa bagian dokumen yang berbeda. |
| **Sedang (4–6)** ⭐ Recommended | Konteks cukup kaya tanpa membebani model dengan terlalu banyak token. Keseimbangan antara kelengkapan dan efisiensi. |
| **Banyak (7–10)** | Lebih sedikit risiko melewatkan informasi, tapi latency meningkat karena token yang dikirim ke LLM lebih banyak |

> 💡 **Catatan:** Semakin banyak konteks = semakin banyak token yang dikirim ke LLM = latency lebih tinggi. Jaga agar tetap efisien.

**Pertanyaan Refleksi:**

* Benarkah "semakin banyak konteks semakin bagus"? Jelaskan berdasarkan eksperimenmu.
  > Jawab: Tidak selalu. Mengirim terlalu banyak konteks justru bisa menurunkan kualitas jawaban karena LLM harus memproses lebih banyak informasi dan rentan teralihkan oleh chunk yang kurang relevan. Selain itu, latency naik dan biaya token meningkat. Kuncinya adalah konteks yang tepat, bukan konteks yang banyak.

* Apa yang terjadi kalau konteks yang dikirim ke LLM saling bertentangan?
  > Jawab: LLM bisa menghasilkan jawaban yang ambigu, tidak konsisten, atau bahkan salah. Dalam kasus terburuk, model akan menggabungkan informasi yang bertentangan dan menghasilkan jawaban yang tampak masuk akal tapi sebenarnya tidak akurat. Ini adalah salah satu alasan reranker penting untuk memastikan chunk yang masuk sebagai konteks memang saling mendukung dan relevan.

---

### 🎯 4. USE_RERANKER

```python
USE_RERANKER = True  # atau False
```

**Apa itu Reranker?**

Reranker adalah model tambahan (Cross-Encoder) yang mengevaluasi ulang pasangan `[pertanyaan, chunk]` untuk mengurutkan relevansi lebih akurat daripada hanya cosine similarity biasa.

**Fungsi:** *(Jelaskan dengan kata-katamu sendiri apa fungsi dari USE_RERANKER)*

> Jawab: USE_RERANKER mengaktifkan model Cross-Encoder yang mengevaluasi ulang setiap pasangan pertanyaan dan chunk secara mendalam, berbeda dari vector search yang hanya menghitung kemiripan vektor secara kasar. Reranker "membaca" pertanyaan dan chunk secara bersamaan sehingga penilaian relevansinya jauh lebih akurat.

**Pengaruhnya:**

| Mode | Efek |
| --- | --- |
| `True` | Presisi retrieval meningkat signifikan, terutama untuk pertanyaan yang ambigu. Chunk yang benar-benar relevan secara semantik diprioritaskan meski skor cosine similarity-nya tidak tertinggi. Konsekuensinya adalah latency bertambah karena ada proses evaluasi tambahan. |
| `False` | Sistem hanya mengandalkan cosine similarity dari embedding. Lebih cepat, tapi rentan meloloskan chunk yang "mirip kata-katanya" tapi tidak relevan secara maknawi terhadap pertanyaan |

> 💡 **Catatan:** Untuk dokumen teknis atau pertanyaan yang ambigu, reranker sangat membantu. Untuk kecepatan maksimal, matikan.

**Pertanyaan Refleksi:**

* Pada query jenis apa reranker paling terasa manfaatnya? Berikan contoh.
  > Jawab: Reranker paling terasa manfaatnya pada query yang ambigu atau membutuhkan pemahaman konteks penuh. Contoh: query seperti "Apa risiko utama yang disebutkan di bagian kesimpulan?" — kata "risiko" mungkin muncul di banyak chunk, tapi hanya reranker yang bisa menilai mana yang paling relevan dengan frasa "bagian kesimpulan". Vector search saja mungkin mengambil chunk yang menyebut "risiko" di tempat lain.

* Berapa kira-kira tambahan latency saat reranker dinyalakan di eksperimenmu?
  > Jawab: Secara umum, pengaktifan reranker menambah latency sekitar 200–800ms tergantung jumlah kandidat chunk TOP_K_INITIAL dan hardware yang digunakan. Semakin banyak kandidat yang harus dievaluasi reranker, semakin besar tambahan waktunya.

---

### 🌡️ 5. TEMPERATURE

```python
TEMPERATURE = 0.2  # range: 0.0 - 1.0
```

**Apa itu Temperature?**

Temperature mengatur distribusi probabilitas saat LLM memilih kata berikutnya. Semakin rendah, semakin "pasti" dan konsisten jawabannya.

**Fungsi:** *(Jelaskan dengan kata-katamu sendiri apa fungsi dari TEMPERATURE)*

> Jawab: Temperature mengontrol seberapa "acak" LLM dalam memilih kata berikutnya saat menghasilkan jawaban. Nilai rendah membuat model selalu memilih kata yang paling probable, sedangkan nilai tinggi memberi ruang bagi model untuk memilih kata yang lebih bervariasi dan kreatif.

**Pengaruhnya:**

| Range Nilai | Efek |
| --- | --- |
| **0.0–0.2** ⭐ Recommended untuk RAG | Jawaban sangat konsisten, faktual, dan "grounded" pada konteks. Model hampir selalu mereproduksi informasi dari dokumen tanpa berimprovisasi. Ideal untuk RAG. |
| **0.3–0.5** | Jawaban masih cukup akurat tapi mulai ada variasi dalam cara penyampaian. Cocok untuk ringkasan atau parafrase yang butuh sedikit fleksibilitas bahasa. |
| **0.6–0.8** | Jawaban lebih kreatif dan bervariasi antar percobaan. Cocok untuk brainstorming atau penulisan kreatif, tapi kurang ideal untuk QA berbasis dokumen. |
| **0.9–1.0** | Jawaban sangat bervariasi dan berisiko tinggi menghasilkan halusinasi,model bisa menambahkan informasi yang tidak ada di konteks karena "bebas" memilih token apapun. |

> ⚠️ **Catatan:** Untuk RAG (jawaban berdasarkan dokumen), gunakan temperature rendah (0.1–0.3) agar jawaban tetap *grounded* pada konteks yang diberikan.

**Pertanyaan Refleksi:**

* Untuk QA berbasis dokumen perusahaan, temperatur ideal berapa? Jelaskan alasannya.
  > Jawab: Temperatur ideal adalah 0.1–0.2. Dokumen perusahaan biasanya berisi informasi spesifik (kebijakan, angka, prosedur) yang harus disampaikan persis seperti di dokumen. Temperature rendah memastikan model tidak "berkreasi" di luar konteks dan jawabannya bisa diverifikasi langsung dari sumber.

* Apa yang terjadi pada jawaban saat kamu naikkan temperature ke 0.9?
  > Jawab: Jawaban menjadi lebih panjang, mengalir, dan terdengar percaya diri tapi akurasinya menurun. Model mulai menambahkan detail yang tidak ada di dokumen, mengubah angka atau nama, atau menarik kesimpulan yang tidak didukung konteks. Setiap kali pertanyaan yang sama diajukan, jawabannya bisa berbeda-beda.

---

### 🤖 6. GROQ_MODEL

```python
GROQ_MODEL = "llama-3.1-8b-instant"  # model default
```

**Model lain yang bisa dicoba:**

```python
# Ganti value GROQ_MODEL ke salah satu di bawah:
GROQ_MODEL = "openai/gpt-oss-120b"
GROQ_MODEL = "llama-3.3-70b-versatile"
```

**Apa bedanya tiap model?**

Setiap model punya ukuran parameter dan kemampuan yang berbeda. Isi tabel di bawah berdasarkan eksperimenmu:

| Model | Ukuran | Pengaruh terhadap Kecepatan & Kualitas |
| --- | --- | --- |
| `llama-3.1-8b-instant` (Default) | 8B parameter | Sangat cepat,respons dalam hitungan detik, cocok untuk development, testing, atau use-case yang butuh throughput tinggi. Kualitas jawaban baik untuk pertanyaan sederhana, tapi bisa kurang akurat untuk pertanyaan kompleks yang butuh reasoning mendalam |
| `openai/gpt-oss-120b` | 120B parameter | Paling lambat di antara tiga pilihan, tapi kualitas jawabannya paling tinggi — mampu memahami konteks kompleks, menjawab dengan nuansa, dan lebih tahan terhadap ambiguitas. Cocok untuk produksi di mana akurasi adalah prioritas utama. |
| `llama-3.3-70b-versatile` | 70B parameter | Titik tengah yang baik antara kecepatan dan kualitas. Lebih lambat dari 8B tapi jauh lebih akurat, dan lebih cepat dari 120B dengan kualitas yang mendekati. Cocok untuk use-case produksi dengan budget komputasi terbatas. |

> 💡 **Tips:** Mulai dengan `llama-3.1-8b-instant` untuk development. Saat butuh akurasi tinggi, switch ke `llama-3.3-70b-versatile` atau `openai/gpt-oss-120b`.

**Pertanyaan Refleksi:**

* Apakah peningkatan kualitas jawaban dari model besar sebanding dengan penambahan waktu? Jelaskan.
  > Jawab: Tergantung use case dan jenis dokumen. Untuk pertanyaan yang sederhana dan langsung , model llama instant sudah cukup dan tidak perlu membayar latency. Tapi untuk pertanyaan yang butuh sintesis informasi dari beberapa bagian dokumen atau reasoning berlapis, model gpt (dan bsai juga llama versatile) memberikan peningkatan kualitas yang signifikan dan layak menunggu lebih lama. 

* Model mana yang paling cocok untuk use-case dokumenmu? Mengapa?
  > Jawab: Untuk dokumen 1 page llam instant sudah cukup menghitung kualitas jawaban dan latency,sedangkan dokumen besar seperti 5 page manual,model llama versatile dan gpt sangat cocok namun latency yang relatif lama

---

## ⚙️ Parameter Tambahan (Non-Tunable)

Parameter ini sudah di-set optimal. Ubah hanya jika paham dampaknya.

```python
CHUNK_OVERLAP = 60     # overlap antar chunk (kata)
SCORE_THRESHOLD = 0.30 # skor minimum cosine similarity
```

**Penjelasan:**

| Parameter | Nilai Default | Fungsi |
| --- | --- | --- |
| `CHUNK_OVERLAP` | 60 | Menentukan berapa banyak kata yang "dibagi" antara dua chunk yang berurutan. Fungsinya agar informasi di perbatasan antar-chunk tidak hilang. Jika terlalu kecil, kalimat yang melintasi batas chunk bisa terpotong; jika terlalu besar, banyak konten yang duplikat dan pemborosan storage serta komputasi. |
| `SCORE_THRESHOLD` | 0.30 | Batas minimum cosine similarity agar sebuah chunk dianggap relevan. Chunk dengan skor di bawah 0.30 langsung dibuang sebelum reranking. Naikkan threshold jika terlalu banyak chunk tidak relevan masuk ke konteks; turunkan jika sistem terlalu sering menjawab "I don't know" padahal informasinya ada di dokumen. |

---

## 📝 Tips Eksperimen

* Pakai PDF minimal 1 halaman, maksimal 10 halaman, biar gak berat
* Coba berbagai jenis pertanyaan: **definisi**, **konteks**, dan **reasoning**
* Catat kapan sistem salah & mengapa
* Ubah **satu parameter pada satu waktu** agar bisa melihat pengaruhnya secara jelas
* Prioritaskan kualitas insight dalam laporan

---

## 🔗 Referensi

* Dokumentasi lengkap parameter: buka `docs.html` di browser atau akses via menu **📖 Dokumentasi** di RAG Playground
* Source code: `app.py` — semua parameter ada di bagian `KONFIGURASI INTI`
