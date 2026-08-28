# Overview Project: Analisis Data Penjualan & Customer Churn Buttonscarves

## Business Understanding

**Problem:**
Buttonscarves telah menjalankan penjualan di berbagai channel — marketplace (Shopee, Tokopedia, TikTok Shop), digital (Website, Mobile App), maupun offline store — namun tim manajemen belum memiliki gambaran performa penjualan yang terstruktur dan menyeluruh. Mereka tidak mengetahui channel dan kategori mana yang paling menghasilkan revenue, seberapa loyal basis pelanggan yang ada, serta yang paling kritis: berapa banyak pelanggan yang sudah berhenti bertransaksi (churn) dan berapa besar nilai revenue yang berisiko hilang akibat hal tersebut. Tanpa data yang tervisualisasi dengan baik, keputusan bisnis seperti alokasi budget marketing, strategi retensi pelanggan, dan program win-back menjadi kurang tepat sasaran.

**Objective:**
Membangun dashboard analisis penjualan dan customer churn Buttonscarves yang informatif dan interaktif untuk memberikan gambaran performa bisnis secara menyeluruh, dilengkapi dengan model churn prediction berbasis rule (recency-based), guna menghasilkan rekomendasi strategis berbasis data untuk meningkatkan retensi dan penjualan ke depannya.

**Specific Questions:**
- Berapa total revenue, AOV, dan total order Buttonscarves secara keseluruhan?
- Bagaimana tren penjualan bulanan sepanjang Januari 2024 – Desember 2025?
- Channel penjualan mana yang memberikan kontribusi revenue terbesar?
- Kategori dan sub-kategori produk apa yang paling dominan dalam penjualan?
- Bagaimana tingkat retur produk (return rate) dan apakah masih dalam batas wajar?
- Seberapa besar tingkat repeat purchase pelanggan?
- Berapa banyak pelanggan yang sudah tidak aktif (churned), dan berapa nilai revenue historis yang berisiko hilang akibat itu?
- Siapa pelanggan bernilai tinggi yang mulai menunjukkan indikasi churn dan perlu diprioritaskan untuk win-back campaign?

---

## Result Summary of The Project

**Total Performa Penjualan**
Buttonscarves berhasil membukukan total revenue sebesar **Rp2,21 Miliar** dengan Average Order Value (AOV) sebesar **±Rp173.300** per transaksi dan total **12.742 order** sepanjang periode Januari 2024 – Desember 2025.

**Tren Penjualan Bulanan**
Berdasarkan grafik Revenue by Month, tren penjualan berjalan relatif stabil di kisaran Rp75–104 juta per bulan sepanjang dua tahun periode analisis, tanpa penurunan drastis — mengindikasikan permintaan yang konsisten, meski belum menunjukkan lonjakan musiman yang tajam.

**Kualitas Produk & Layanan**
Return rate tercatat sebesar **5,96%**, masih berada dalam batas wajar untuk industri fashion & beauty (umumnya di bawah 8–10%), sehingga bukan indikasi masalah kualitas produk yang serius.

**Kategori Produk Terlaris**
Berdasarkan visualisasi Revenue by Category, **Scarves** menjadi kategori dengan kontribusi revenue tertinggi sebesar **59,6%**, diikuti **Beauty** sebesar **40,4%** — memvalidasi posisi Scarves sebagai lini produk utama, sekaligus menunjukkan ruang pertumbuhan yang masih terbuka untuk kategori Beauty.

**Sub-Kategori Terlaris (Top 5)**
Bergo menjadi sub-kategori terlaris dengan revenue Rp269,3 juta, diikuti Segiempat (Rp264,1 juta), Voal Scarf (Rp263,2 juta), Pashmina (Rp262,0 juta), dan Syar'i (Rp257,5 juta). Selisih antar sub-kategori sangat tipis, menandakan tidak ada satu produk yang jauh mendominasi — portofolio produk sudah cukup seimbang.

**Channel Penjualan Terbesar**
Shopee menjadi kontributor revenue tertinggi, diikuti Mobile App dan Tokopedia. Offline Store tetap kompetitif dan tidak jauh tertinggal dari kanal digital, menunjukkan pentingnya strategi omnichannel.

**Loyalitas Pelanggan**
Repeat customer rate tercatat sebesar **70,00%**, menunjukkan basis pelanggan yang secara umum loyal terhadap brand.

**Customer Churn Analysis**
Menggunakan pendekatan rule-based churn prediction (pelanggan dianggap churned jika tidak bertransaksi >90 hari), ditemukan bahwa **50% pelanggan (churn rate)** sudah tidak aktif, membawa **Revenue at Risk sebesar Rp755,16 juta** — setara 34,2% dari total historical revenue. Rata-rata nilai historis per pelanggan churned tercatat Rp457.670. Dari segmentasi risk level, distribusinya: Healthy/Active (1.313 pelanggan), Slowing Down (337), Churning/At Risk (660), dan Churned/Lost (990).

**Pelanggan Bernilai Tinggi Berisiko**
Teridentifikasi 5 pelanggan bernilai tinggi (lifetime revenue rata-rata di atas Rp1,8 juta, jauh di atas rata-rata pelanggan churned pada umumnya) yang sudah tidak aktif 108–180 hari — menjadi prioritas utama untuk win-back campaign.

---

## Key Takeaways

**Apa yang dipelajari?**
- Melakukan data modeling di Power BI dengan pendekatan star schema (Date table terpisah, relasi one-to-many) untuk mendukung time intelligence
- Membangun measure DAX bertingkat, mulai dari agregasi dasar (Total Revenue, Total Orders) hingga logika bisnis kompleks seperti Repeat Customer Rate dan rule-based Churn Prediction menggunakan `SUMMARIZE`, `DATEDIFF`, dan `SWITCH`
- Merancang customer lifecycle segmentation (Champion, Loyal, At Risk, Churned, New) pada tahap pembuatan dataset agar hasil analisis churn merepresentasikan pola perilaku pelanggan yang realistis
- Membangun dashboard Power BI interaktif dengan slicer multi-dimensi (kategori, channel, segmen, bulan, churn status) agar analisis lebih fleksibel dan mudah digunakan oleh stakeholder non-teknis
- Memahami cara menerjemahkan temuan data-driven (revenue at risk, customer risk level) menjadi rekomendasi bisnis yang actionable, khususnya prioritisasi retensi pelanggan berbasis nilai historis (value-based prioritization)

---

## Process

1. **Data Understanding & Data Inspection** — memahami struktur dataset transaksi, tipe data tiap kolom, serta kolom kunci seperti Order_Date, Customer_ID, Category, Sales_Channel, dan Total_Sales
2. **Data Preparation** — menyusun dataset simulasi dengan pola perilaku pelanggan yang realistis (5 segmen lifecycle) agar hasil churn analysis representatif, bukan sekadar tanggal transaksi acak
3. **Data Modeling** — membangun Date table terpisah dengan `CALENDAR()`, kolom pendukung (Year, Month Number, Year-Month), serta relasi one-to-many ke tabel transaksi
4. **DAX Measure Development** — membangun measure bertahap: Sales & Revenue (Total Revenue, AOV) → Customer & Retur (Repeat Customer Rate, Return Rate) → Churn Prediction (Customer_Summary table, Days Since Last Purchase, Churn Status, Revenue at Risk)
5. **Exploratory Data Analysis** — mengidentifikasi pola distribusi revenue per kategori/channel/segmen, serta pola recency pelanggan untuk kebutuhan churn segmentation
6. **Visualization & Dashboard Design** — menyusun dashboard satu halaman terintegrasi (line chart tren, donut chart kategori, bar chart channel & segmen, tabel top produk, bar chart risk level, tabel top customer at risk) dengan color palette konsisten dan slicer interaktif
7. **Validation & Refinement** — quality check angka lintas visual, perbaikan formatting (display units, decimal places, regional number format), dan penyempurnaan estetika (radius sudut, skema warna gradien, ukuran label)

---

## Rekomendasi Bisnis

Berdasarkan hasil analisis data penjualan dan churn Buttonscarves, berikut rekomendasi strategis yang dapat diimplementasikan:

1. **Prioritaskan retention program untuk segmen "Churning (At Risk)"** — 660 pelanggan di segmen ini masih berpeluang diselamatkan sebelum sepenuhnya churn, misalnya melalui personalized email/WhatsApp campaign dengan penawaran khusus.
2. **Jalankan win-back campaign bertarget untuk pelanggan bernilai tinggi** — 5 pelanggan teridentifikasi dengan lifetime revenue tinggi namun sudah tidak aktif; potential recovery revenue dari kelompok ini jauh di atas rata-rata pelanggan churned pada umumnya.
3. **Perkuat kategori Beauty melalui strategi bundling dengan Scarves** — mengingat gap revenue antar kategori sudah relatif dekat (59,6% vs 40,4%), momentum ini dapat didorong lebih jauh untuk meningkatkan AOV.
4. **Evaluasi efektivitas program membership** — ditemukan bahwa pelanggan Regular berkontribusi signifikan terhadap revenue, mengindikasikan perlunya peninjauan ulang terhadap benefit program membership berbayar.
5. **Pantau Revenue at Risk sebagai KPI strategis berkala** (bulanan/kuartalan), bukan hanya dianalisis satu kali, agar tren churn dapat dideteksi lebih dini dan direspons secara proaktif.
6. **Pertahankan omnichannel presence** — meski Shopee memimpin, kontribusi Offline Store yang tetap kompetitif menunjukkan pentingnya investasi merata di seluruh kanal, bukan hanya kanal digital.

# Dashboard Preview
👉 [View Interactive Dashboard](https://drive.google.com/file/d/1iYQtLSIy_a1qGkqin-P2wCgUbd5r_8Qa/view?usp=sharing)
<img width="1366" height="768" alt="Screenshot (453)" src="https://github.com/user-attachments/assets/287a545f-d9b6-4aef-af0a-e1a73bc9a4bd" />


*Catatan: Dashboard ini dibangun menggunakan dataset simulasi (dummy dataset) untuk keperluan pembelajaran data analytics, bukan merepresentasikan data transaksi perusahaan Buttonscarves yang sesungguhnya. Tools yang digunakan: Power BI Desktop (Data Modeling, DAX, Visualization).*
