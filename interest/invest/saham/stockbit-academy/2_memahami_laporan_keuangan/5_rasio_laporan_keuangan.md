# Rasio Laporan Keuangan (Financial Ratios)

| Metadata      | Value                      |
| ------------- | -------------------------- |
| Author        | Lyzander Marciano Andrylie |
| Creation Date | Oct 4, 2026                |
| Last Updated  | Dec 13, 2026               |

## References

- [Stockbit Academy - Memahami Laporan Keuangan](https://stockbit.com/academy/modules/2): Pembahasan Activity Ratio, Profitability Ratio, Solvency Ratio, dan praktik Stockbit Pro
- [Stockbit Academy - Cheatsheet Modul 2](https://academy-content.stockbit.com/module-2/Cheatsheet-Modul-2.pdf): Tautan unduh resmi rangkuman materi Modul 2
- _Advanced Financial Statement Analysis_ — Investopedia: Artikel daring analisis laporan keuangan lanjutan
- _Financial Intelligence: A Manager's Guide to Knowing What the Numbers Really Mean_ — Karen Berman, Joe Knight, John Case: Panduan membaca makna angka laporan keuangan
- _The Interpretation of Financial Statements_ — Mary Buffett: Interpretasi laporan keuangan untuk analisis investasi
- _Cara Mudah Memahami Laporan Keuangan_ — Joeliardi Sunendar: Buku pengantar praktis laporan keuangan
- [Cheatsheet-Modul-2.pdf](./attachments/Cheatsheet-Modul-2.pdf): Salinan offline rangkuman terpadu Modul 2
- [1_laporan_keuangan.md](./1_laporan_keuangan.md): Pengantar struktur laporan keuangan emiten
- [2_balance_sheet.md](./2_balance_sheet.md): Sumber komponen neraca (aset lancar, persediaan, piutang, utang, ekuitas)
- [3_income_statement.md](./3_income_statement.md): Sumber komponen laba rugi (pendapatan, HPP, laba kotor, EBIT, beban bunga, laba bersih)
- [4_cash_flow_statement.md](./4_cash_flow_statement.md): Keterkaitan perputaran modal kerja dan solvabilitas terhadap arus kas riil
- [platform.md](../../platform.md): Gambaran platform Stockbit dan sekuritas kompetitor di Indonesia
- [preorder.md](../../../usaha/preorder.md): Penerapan GPM dan NPM pada simulasi usaha rumahan

## Description

Rasio laporan keuangan mengubah angka mentah dari _Balance Sheet_, _Income Statement_, dan _Cash Flow Statement_ menjadi indikator proporsional untuk mengevaluasi efisiensi operasional (_Activity Ratio_), kemampuan mencetak laba (_Profitability Ratio_), dan ketahanan utang jangka panjang (_Solvency Ratio_) lintas waktu maupun kompetitor.

## Concepts

### 1. Analisis rasio memampukan komparasi objektif lintas periode dan emiten

- **Analisis performa komprehensif**: Membaca likuiditas, efisiensi aset, profitabilitas, dan solvabilitas secara terukur.
- **Analisis kuantitatif**: Mengonversi angka nominal absolut menjadi indikator proporsional yang objektif.
- **Komparasi kompetitor (_Benchmarking_)**: Membandingkan kualitas fundamental antar-emiten seindustri meski skala modalnya berbeda.
- **Analisis tren (_Trend Analysis_)**: Mengamati arah kinerja perusahaan dari tahun ke tahun secara historis.

### 2. Activity Ratio mengukur efisiensi pemanfaatan aset dan modal kerja

Mengukur seberapa efektif perusahaan memutar aset dan modal kerja untuk menghasilkan penjualan serta arus kas.

#### a. Current Ratio (Rasio Lancar)

Mengukur kemampuan membayar liabilitas lancar (< 1 tahun) menggunakan aset lancar.

![Rumus Current Ratio](./attachments/current-ratio.png)

$$
\text{Current Ratio} = \frac{\text{Aset Lancar}}{\text{Liabilitas Lancar}}
$$

- **Tolok ukur**: $\ge 1$ menandakan posisi likuid/aman; $< 1$ menandakan risiko defisit likuiditas jangka pendek.
- **Studi kasus** (liabilitas lancar sama-sama **Rp1 Miliar**):
  - **Perusahaan A** (aset lancar Rp1,2 M): $\dfrac{1{,}2\text{ M}}{1\text{ M}} = \mathbf{1{,}2}$ (aman).
  - **Perusahaan B** (aset lancar Rp400 Jt): $\dfrac{400\text{ Jt}}{1\text{ M}} = \mathbf{0{,}4}$ (defisit Rp600 Jt).

> [!WARNING]
> Rasio lancar di bawah 1 dapat memaksa perusahaan melakukan _fire sale_ aset tetap, menambah utang baru (_refinancing_), atau menerbitkan saham baru (_rights issue_ / _private placement_) yang mendilusi pemegang saham lama.

#### b. Asset Turnover Ratio (Rasio Perputaran Aset)

Mengukur berapa rupiah penjualan yang dihasilkan dari setiap rupiah total aset; semakin tinggi semakin efisien dan cenderung _asset-light_.

![Rumus Asset Turnover Ratio](./attachments/asset-turnover-ratio.png)

$$
\text{Asset Turnover Ratio} = \frac{\text{Pendapatan (Revenue)}}{\text{Total Aset}}
$$

- **Studi kasus** (total aset sama-sama **Rp1 Miliar**): **Perusahaan A** (pendapatan Rp1,5 M) mencetak **1,5×**, sedangkan **Perusahaan B** (pendapatan Rp600 Jt) hanya **0,6×** — Perusahaan A 2,5 kali lebih efisien dan lebih _capital-light_.

#### c. Days in Inventory (DII / Days Sales of Inventory)

Rata-rata jumlah hari untuk menjual habis persediaan barang; semakin rendah semakin cepat perputaran stok dan kas.

![Rumus Days in Inventory](./attachments/days-in-inventory.png)

$$
\text{DII} = \left(\frac{\text{Jumlah Persediaan Rata-rata}}{\text{HPP}}\right) \times 365\text{ hari}
$$

- **Studi kasus**: Perusahaan A (**45 hari**) memutar stok jauh lebih cepat dibanding Perusahaan B (**105 hari**).

> [!IMPORTANT]
> Persediaan yang mengendap terlalu lama menaikkan _holding cost_ (gudang, listrik, pendingin, asuransi), memicu risiko rusak/kadaluarsa (_write-off_), dan menahan modal kerja dalam bentuk barang fisik.

#### d. Days in Receivable (DIR / Days Sales Outstanding)

Rata-rata hari penagihan piutang dagang sejak faktur terbit; semakin rendah semakin lancar arus kas dan rendah risiko macet.

![Rumus Days in Receivable](./attachments/days-in-receivable.png)

$$
\text{DIR} = \left(\frac{\text{Piutang Dagang}}{\text{Penjualan}}\right) \times 365\text{ hari}
$$

- **Studi kasus**: Perusahaan A (**45 hari**) menerima kas jauh lebih cepat dibanding Perusahaan B (**105 hari**) sehingga dapat segera memutar kas untuk bahan baku, gaji, dan ekspansi tanpa utang berbunga.

#### e. Days in Payable (DIP / Days Payable Outstanding)

Rata-rata hari pelunasan utang dagang kepada pemasok (_supplier_); mencerminkan durasi penahanan kas sebelum pembayaran.

![Rumus Days in Payable](./attachments/days-in-payable.png)

$$
\text{DIP} = \left(\frac{\text{Utang Dagang}}{\text{HPP}}\right) \times 365\text{ hari}
$$

- **Studi kasus**: Perusahaan A (**70 hari**) vs Perusahaan B (**250 hari**) harus dibaca secara kontekstual — membedakan _bargaining power_ kuat (fasilitas tempo panjang tanpa denda bunga dari pemasok) versus kesulitan likuiditas (menunda bayar karena kas kosong sehingga berisiko pemutusan suplai atau penalti).

> [!WARNING]
> DIP panjang (misal 250 hari) menguntungkan jika berasal dari _bargaining power_ kuat (konsinyasi/tempo panjang tanpa bunga), tetapi berbahaya jika disebabkan ketidakmampuan kas membayar pemasok.

#### f. Rangkuman Activity Ratio dan Cash Conversion Cycle (CCC)

|  No   | Nama Rasio                   | Formula                                                                   |                Target Ideal                 | Makna bagi Investor                         |
| :---: | :--------------------------- | :------------------------------------------------------------------------ | :-----------------------------------------: | :------------------------------------------ |
| **1** | **Current Ratio**            | $\dfrac{\text{Aset Lancar}}{\text{Liabilitas Lancar}}$                    | $\ge 1{,}0\times$ (lebih tinggi lebih baik) | Keamanan likuiditas jangka pendek           |
| **2** | **Asset Turnover Ratio**     | $\dfrac{\text{Pendapatan}}{\text{Total Aset}}$                            |           Lebih tinggi lebih baik           | Produktivitas aset mencetak omzet           |
| **3** | **Days in Inventory (DII)**  | $\left(\dfrac{\text{Persediaan Rata-rata}}{\text{HPP}}\right) \times 365$ |           Lebih rendah lebih baik           | Kecepatan barang terjual dari gudang        |
| **4** | **Days in Receivable (DIR)** | $\left(\dfrac{\text{Piutang Dagang}}{\text{Penjualan}}\right) \times 365$ |           Lebih rendah lebih baik           | Kecepatan penagihan pembayaran pelanggan    |
| **5** | **Days in Payable (DIP)**    | $\left(\dfrac{\text{Utang Dagang}}{\text{HPP}}\right) \times 365$         |                 Kontekstual                 | Durasi penahanan kas sebelum bayar supplier |

Ketiga rasio hari membentuk **Cash Conversion Cycle (CCC)** — semakin pendek (DII rendah, DIR rendah, DIP optimal tanpa bunga), semakin efisien modal kerja dan tinggi _Return on Capital_:

$$
\text{CCC} = \text{DII} + \text{DIR} - \text{DIP}
$$

![Garis waktu Siklus Konversi Kas atau Cash Conversion Cycle](./attachments/cash_conversion_cycle.svg)

### 3. Profitability Ratio mengukur margin penjualan dan imbal hasil modal

Terbagi ke dalam dua pilar utama: **rasio margin penjualan** (GPM, NPM) dan **rasio imbal hasil modal** (ROA, ROE).

#### a. Gross Profit Margin (GPM) & Net Profit Margin (NPM)

![Rumus Gross Profit Margin dan Net Profit Margin](./attachments/gpm-npm-formula.png)

$$
\text{GPM} = \frac{\text{Pendapatan} - \text{HPP}}{\text{Pendapatan}} = \frac{\text{Laba Kotor}}{\text{Pendapatan}}, \qquad \text{NPM} = \frac{\text{Laba Bersih}}{\text{Pendapatan}}
$$

- **GPM**: Mengukur _pricing power_ dan efisiensi biaya produksi langsung (HPP).
- **NPM**: Mengukur laba bersih final setelah seluruh OPEX, bunga, dan pajak terpotong.
- **Studi kasus** (omzet sama **Rp1 Miliar**):

![Tabel perbandingan GPM dan NPM Perusahaan A vs Perusahaan B](./attachments/tabel-perbandingan-gpm-npm.png)

| Perusahaan | Pendapatan | Laba Kotor | Laba Bersih |   GPM   |   NPM   |
| :--------: | :--------: | :--------: | :---------: | :-----: | :-----: |
|   **A**    | Rp1 Miliar | Rp450 Juta | Rp200 Juta  | **45%** | **20%** |
|   **B**    | Rp1 Miliar | Rp320 Juta | Rp100 Juta  | **32%** | **10%** |

#### b. Return on Asset (ROA) & Return on Equity (ROE)

![Rumus Return on Asset dan Return on Equity](./attachments/roa-roe-formula.png)

$$
\text{ROA} = \frac{\text{Laba Bersih}}{\text{Total Aset}}, \qquad \text{ROE} = \frac{\text{Laba Bersih}}{\text{Total Ekuitas}}
$$

- **ROA**: Efisiensi seluruh aset perusahaan dalam menghasilkan laba bersih.
- **ROE**: Tolok ukur utama pemegang saham atas imbal hasil modal sendiri (_shareholders' equity_).
- **Studi kasus** (Total Aset **Rp1 Miliar**, Total Ekuitas **Rp500 Juta**):

![Tabel perbandingan ROA dan ROE Perusahaan A vs Perusahaan B](./attachments/tabel-perbandingan-roa-roe.png)

| Perusahaan | Total Aset | Total Ekuitas | Laba Bersih |   ROA   |   ROE   |
| :--------: | :--------: | :-----------: | :---------: | :-----: | :-----: |
|   **A**    | Rp1 Miliar |  Rp500 Juta   | Rp100 Juta  | **10%** | **20%** |
|   **B**    | Rp1 Miliar |  Rp500 Juta   |  Rp40 Juta  | **4%**  | **8%**  |

### 4. Solvency Ratio mengukur beban utang jangka panjang dan kemampuan bayar bunga

Mengevaluasi struktur permodalan (_capital structure_), risiko kebangkrutan, dan ketergantungan pada utang berbunga melalui dua rasio yang wajib dibaca berpasangan: **DER** (ukuran pokok utang) dan **ICR** (kemampuan laba membayar bunga).

#### a. Debt-to-Equity Ratio (DER)

![Rumus Debt-to-Equity Ratio](./attachments/der-formula.png)

$$
\text{DER} = \frac{\text{Total Utang Berbunga}}{\text{Ekuitas Pemegang Saham}}
$$

- **Fokus utang berbunga (_Interest-Bearing Debt_)**: Dalam analisis saham profesional, pembilang mengutamakan pinjaman bank dan obligasi berbunga, bukan total seluruh liabilitas non-bunga seperti utang dagang/pajak.
- **Interpretasi**: DER rendah menunjukkan struktur modal konservatif; DER tinggi memperbesar risiko likuiditas saat ekonomi melemah — namun tetap perlu dikonfirmasi dengan **Interest Coverage Ratio** untuk melihat daya bayar bunganya.
- **Studi kasus** (ekuitas sama **Rp1 Miliar**): Perusahaan A (utang berbunga Rp2 M) memiliki $\text{DER} = \mathbf{2{,}0\times}$ (_leveraged_), sedangkan Perusahaan B (utang berbunga Rp500 Jt) memiliki $\text{DER} = \mathbf{0{,}5\times}$ (konservatif).

#### b. Interest Coverage Ratio (ICR)

![Rumus Interest Coverage Ratio](./attachments/interest-coverage-formula.png)

$$
\text{ICR} = \frac{\text{Laba Sebelum Bunga dan Pajak (EBIT)}}{\text{Beban Bunga}}
$$

- **Tolok ukur**: $\text{ICR} > 1$ berarti laba operasional menutup beban bunga; semakin tinggi semakin besar _margin of safety_ dan semakin kecil risiko pailit/_default_. $\text{ICR} < 1$ menandakan sinyal bahaya (_distress_).
- **Studi kasus** (beban bunga sama **Rp200 Juta/tahun**):
  - **Perusahaan A** (EBIT Rp5 M): $\dfrac{5\text{ M}}{200\text{ Jt}} = \mathbf{25\times}$ (sangat aman).
  - **Perusahaan B** (EBIT Rp100 Jt): $\dfrac{100\text{ Jt}}{200\text{ Jt}} = \mathbf{0{,}5\times}$ (defisit Rp100 Jt; terpaksa menguras kas atau menambah utang baru).

![Perbandingan studi kasus Perusahaan A vs Perusahaan B untuk Activity dan Solvency Ratio](./attachments/perbandingan_rasio_studi_kasus.png)

## Applications

### Kerangka analisis rasio secara efektif

Angka rasio tidak berdiri sendiri; gabungkan tiga perspektif berikut sebelum mengambil keputusan investasi:

- **Time-Series Analysis**: Bandingkan rasio 3–5 tahun terakhir untuk melihat apakah performa membaik (_improving_), stagnan, atau memburuk (_deteriorating_).
- **Cross-Sectional Benchmarking**: Bandingkan dengan emiten sejenis di sektor/sub-sektor yang sama untuk mendeteksi _competitive moat_.
- **Sinergi Kuantitatif & Kualitatif**: Lengkapi angka rasio (CR, Asset Turnover, GPM/NPM, ROA/ROE, DER/ICR) dengan integritas manajemen, inovasi produk, kekuatan merek (_brand power_), prospek industri, dan kepatuhan regulasi.

### Praktik analisis rasio menggunakan Stockbit Pro

Stockbit Pro mengalkulasi rasio historis dan komparasi industri secara otomatis tanpa perlu menghitung manual — cukup ketik kode saham (misal `TLKM`) lalu buka tab **`Financials`**:

- **Tab `Financials` → `Key Ratio`**: Memantau tren tahunan (_annualized_) untuk _Share Outstanding_, EPS, PE Ratio, Price to Sales, ROA, ROE, ROCE, dan Interest Coverage Ratio.

![Tampilan tab Key Ratio pada Stockbit Pro](./attachments/stockbit-pro-key-ratio.png)

- **Sub-tab `Efficiency`**: Menyajikan siklus modal kerja (DSO/DIR, Days Inventory/DII, Payables Period/DIP, CCC otomatis) dan rasio perputaran aset (_Receivables_, _Inventory_, _Fixed Assets_, _Asset_, _Working Capital Turnover_).

![Tampilan sub-tab Efficiency pada Stockbit Pro](./attachments/stockbit-pro-efficiency-ratio.png)

- **Fitur `Comparison`**: Membandingkan emiten langsung dengan _peer group_ serta rata-rata _Industry & Sector_ pada aspek valuasi (PE, PBV, EV/EBIT, Market Cap), profitabilitas (GPM, OPM, NPM), dan efektivitas manajemen (ROA, ROE, ROCE, ROIC, Asset Turnover, DSO). Contoh tangkapan layar sektor telekomunikasi menyandingkan **TLKM** dengan **ISAT**, **EXCL**, dan **FREN** (data historis sebelum penggabungan EXCL–FREN).

![Tampilan fitur Comparison Stockbit Pro untuk sektor telekomunikasi](./attachments/stockbit-pro-comparison.png)

- **Lanjutan ke Modul 3**: Fondasi empat laporan keuangan (`Balance Sheet`, `Income Statement`, `Cash Flow Statement`, dan `Rasio Keuangan`) menjadi prasyarat sebelum melangkah ke **Modul 3: Analisis Fundamental Saham**.
