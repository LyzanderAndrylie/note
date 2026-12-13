# Balance Sheet (Neraca Keuangan)

| Metadata      | Value                      |
| ------------- | -------------------------- |
| Author        | Lyzander Marciano Andrylie |
| Creation Date | Sep 6, 2026                |
| Last Updated  | Dec 13, 2026               |

## References

- [Stockbit Academy - Balance Sheet](https://stockbit.com/academy/modules/2/chapters/10): Konsep persamaan dasar akuntansi, aset, ekuitas, dan prinsip pencatatan neraca
- [Stockbit Academy - Liabilitas](https://stockbit.com/academy/modules/2/chapters/10/lessons/71): Klasifikasi liabilitas berdasarkan kurun waktu dan beban bunga
- [1_laporan_keuangan.md](./1_laporan_keuangan.md): Pengantar empat komponen utama laporan keuangan
- [3_income_statement.md](./3_income_statement.md): Laporan laba rugi dan dampak beban depresiasi serta bunga utang
- [4_cash_flow_statement.md](./4_cash_flow_statement.md): Keterkaitan saldo kas akhir periode di arus kas dengan pos kas di neraca
- [5_rasio_laporan_keuangan.md](./5_rasio_laporan_keuangan.md): Rasio neraca seperti Current Ratio, Asset Turnover, ROA, ROE, dan DER

## Description

Laporan Posisi Keuangan (_Balance Sheet_) memotret kekayaan, kewajiban, dan permodalan perusahaan pada satu tanggal tutup buku tertentu berdasarkan persamaan dasar akuntansi $\text{Aset} = \text{Liabilitas} + \text{Ekuitas}$. Memahami struktur komponennya dan prinsip pencatatannya membantu investor menilai kekuatan modal kerja, beban utang, dan nilai buku bisnis.

## Concepts

### 1. Persamaan dasar akuntansi menyeimbangkan aset dengan sumber pendanaannya

$$
\text{Aset} = \text{Liabilitas} + \text{Ekuitas}
$$

![Persamaan dasar akuntansi Aset sama dengan Liabilitas ditambah Ekuitas](./attachments/aset.jpg)

- **Aset**: Seluruh kekayaan dan sumber daya ekonomi yang dimiliki serta dikuasai perusahaan.
- **Liabilitas**: Kewajiban atau utang perusahaan kepada pihak ketiga untuk mendanai operasional maupun ekspansi.
- **Ekuitas**: Modal bersih milik pemegang saham atau pendiri perusahaan ($\text{Ekuitas} = \text{Aset} - \text{Liabilitas}$).
- **Ilustrasi (_Stockbit Chickz_)**: Kebutuhan modal awal **Rp12 miliar** dipenuhi dari setoran Pak Agus Rp5 miliar + Pak Budi Rp5 miliar (**Ekuitas = Rp10 miliar**) dan pinjaman bank (**Liabilitas = Rp2 miliar**), sehingga kas awal menghasilkan **Total Aset = Rp12 miliar** ($\text{Rp12 M} = \text{Rp2 M} + \text{Rp10 M}$).

### 2. Aset terbagi menjadi aset lancar dan aset tidak lancar berdasarkan likuiditas

```mermaid
flowchart LR
    TotalAset["Total Aset"] --> Lancar["Aset Lancar"]
    TotalAset --> TakLancar["Aset Tidak Lancar"]

    Lancar --> Kas["Kas dan Setara Kas"]
    Lancar --> Stok["Persediaan (Stok)"]
    Lancar --> AR["Piutang Dagang (AR)"]
    Lancar --> Prepaid["Beban Dibayar di Muka (Prepaid Expense)"]

    TakLancar --> PPE["Aset Tetap (PPE & Depresiasi)"]
    TakLancar --> Intangible["Aset Tidak Berwujud (Intangible & Amortisasi)"]
    TakLancar --> Goodwill["Goodwill"]
    TakLancar --> Investasi["Investasi Jangka Panjang"]
```

![Klasifikasi aset lancar dan aset tidak lancar](./attachments/aset_2.jpg)

#### a. Aset lancar (_current assets_)

![Komponen aset lancar](./attachments/aset_lancar.jpg)

Aset likuid yang mudah dicairkan menjadi uang tunai dalam **kurang dari 1 tahun**:

- **Kas dan Setara Kas (_Cash and Cash Equivalents_)**: Uang tunai di kasir/kantor/rekening bank serta instrumen sangat likuid berjangka < 1 tahun (cek, giro, deposito 3–9 bulan).
- **Persediaan (_Inventory_)**: Bahan mentah, barang dalam proses, atau produk jadi untuk penjualan (pada _Stockbit Chickz_: ayam mentah, minyak goreng, kemasan).
- **Piutang Dagang (_Accounts Receivable / AR_)**: Hak tagih atas penjualan barang/jasa kredit yang umumnya tertagih dalam hitungan minggu hingga bulan (< 1 tahun).
- **Beban Dibayar di Muka (_Prepaid Expense_)**: Biaya yang dibayar di awal sebelum manfaatnya dinikmati (misal sewa ruko tahunan dibayar setiap 1 Januari).

#### b. Aset tidak lancar (_non-current assets_)

![Komponen aset tidak lancar](./attachments/aset_tidak_lancar.jpg)

Aset dengan masa manfaat **lebih dari 1 tahun** yang relatif lebih lama dikonversi menjadi kas:

- **Aset Tetap (_Property, Plant, and Equipment / PPE_)**: Aset berwujud penunjang operasional jangka panjang (tanah, gedung, pabrik, mesin, kendaraan, peralatan) yang mengalami **Depresiasi** (penyusutan nilai berkala):

$$
\text{Beban Depresiasi per Tahun} = \frac{\text{Harga Beli}}{\text{Masa Manfaat (Tahun)}}
$$

- _Contoh_: _Kitchen set_ **Rp1 miliar** (masa manfaat **10 tahun**) menyusut **Rp100 juta/tahun** (dicatat sebagai beban di _income statement_). Nilai buku di _balance sheet_ mulai Rp1 miliar pada Tahun ke-0, lalu menjadi Rp900 juta di akhir Tahun ke-1, Rp800 juta di akhir Tahun ke-2, hingga Rp0 pada akhir Tahun ke-10.

![Tabel depresiasi kitchen set selama 10 tahun](./attachments/tabel_depresiasi.jpg)

- **Aset Tidak Berwujud (_Intangible Assets_)**: Aset non-moneter tanpa wujud fisik yang dapat diidentifikasi (hak paten, hak cipta, lisensi, merek dagang, izin konsesi tambang); penyusutannya disebut **Amortisasi**.
- **Goodwill**: Selisih lebih harga akuisisi perusahaan lain di atas nilai buku/ekuitasnya. _Contoh_: _Stockbit Chickz_ mengakuisisi 100% saham _Bibit Chickz_ seharga **Rp15 miliar** saat ekuitasnya **Rp12 miliar** $\implies \text{Goodwill} = \text{Rp15 M} - \text{Rp12 M} = \mathbf{Rp3\text{ miliar}}$.
- **Investasi Jangka Panjang**: Kepemilikan saham/obligasi pada anak usaha atau entitas strategis lain berjangka > 1 tahun.

### 3. Liabilitas diklasifikasikan berdasarkan jatuh tempo dan beban bunga

![Ilustrasi liabilitas pada neraca keuangan](./attachments/liabilitas.jpg)

**Liabilitas** adalah kewajiban finansial masa kini yang harus dilunasi perusahaan kepada pihak ketiga, antara lain utang dagang (_accounts payable_), utang gaji, utang pajak (PPh/PPN), utang dividen yang telah disahkan RUPS, beban masih harus dibayar (_accrued expenses_: listrik, air, telepon, sewa), utang bank, utang obligasi, dan pendapatan diterima di muka (_unearned revenue_).

```mermaid
flowchart TD
    Liabilitas["Liabilitas (Kewajiban / Utang)"]

    Liabilitas --> Waktu["Berdasarkan Kurun Waktu"]
    Liabilitas --> Bunga["Berdasarkan Beban Bunga"]

    Waktu --> JkPendek["Liabilitas Jangka Pendek<br/>(Current Liabilities)<br/>< 1 Tahun"]
    Waktu --> JkPanjang["Liabilitas Jangka Panjang<br/>(Non-Current Liabilities)<br/>> 1 Tahun"]

    JkPendek --> ExPendek["Contoh: Utang dagang, utang gaji, cicilan < 1 tahun"]
    JkPanjang --> ExPanjang["Contoh: Pinjaman bank jangka panjang, obligasi, cicilan > 1 tahun"]

    Bunga --> IBL["Interest Bearing Liabilities<br/>(Utang Berbunga)"]
    Bunga --> NIBL["Non-Interest Bearing Liabilities<br/>(Utang Tanpa Bunga)"]

    IBL --> ExIBL["Contoh: Pinjaman bank, obligasi, sukuk<br/>(Tujuan: Ekspansi Bisnis)"]
    NIBL --> ExNIBL["Contoh: Utang pemasok/AP, utang gaji, utang dividen<br/>(Tujuan: Operasional Harian)"]
```

| Dimensi Klasifikasi | Kategori                                 | Kriteria & Contoh                                                                                                       |
| :------------------ | :--------------------------------------- | :---------------------------------------------------------------------------------------------------------------------- |
| **Kurun Waktu**     | **Jangka Pendek (_Current_)**            | Jatuh tempo **< 1 tahun** sejak tanggal neraca (contoh: cicilan kompor bekas 3 bulan, utang dagang, utang gaji)         |
| **Kurun Waktu**     | **Jangka Panjang (_Non-Current_)**       | Jatuh tempo **> 1 tahun** (contoh: cicilan pembelian tanah cabang baru selama 5 tahun, obligasi)                        |
| **Beban Bunga**     | **Berbunga (_Interest-Bearing_)**        | Membebankan bunga berkala ke _income statement_; umumnya untuk ekspansi/_capex_ (pinjaman bank, obligasi, sukuk)        |
| **Beban Bunga**     | **Tanpa Bunga (_Non-Interest-Bearing_)** | Tidak membebankan bunga; timbul alami dari operasional harian (utang dagang/AP, utang gaji, utang pajak, utang dividen) |

#### a. Alur kerja utang dagang (_accounts payable_) sebagai pendanaan tanpa bunga

```mermaid
sequenceDiagram
    autonumber
    actor Supplier as Pemasok (PT Ayam Segar)
    actor Company as Stockbit Chickz
    Supplier->>Company: 1. Kirim pasokan ayam + Invoice tempo 30 hari (Rp25 Jt)
    Note over Company: Persediaan (+) Rp25 Jt<br/>Utang Dagang (+) Rp25 Jt (Kas belum keluar)
    Company->>Company: 2. Ayam diolah & dijual ke pelanggan (Menghasilkan Kas)
    Company->>Supplier: 3. Pelunasan tagihan saat jatuh tempo (Hari ke-30)
    Note over Company: Kas (-) Rp25 Jt<br/>Utang Dagang (-) Rp25 Jt (Kewajiban lunas)
```

- **Hari Transaksi (TOP 30)**: _Stockbit Chickz_ memesan 1.000 ekor ayam + minyak goreng senilai **Rp25 juta** dari _PT Ayam Segar_ $\implies$ Persediaan `+Rp25.000.000` dan Utang Dagang `+Rp25.000.000` (kas belum keluar).
- **Perputaran & Pelunasan (Hari ke-30)**: Ayam dijual tunai terlebih dahulu; saat jatuh tempo dibayar $\implies$ Kas `-Rp25.000.000` dan Utang Dagang `-Rp25.000.000`.

> [!TIP]
> Utang dagang adalah sumber pendanaan modal kerja tanpa bunga (_interest-free financing_) yang memungkinkan emiten memutar persediaan menjadi kas sebelum tagihan pemasok jatuh tempo (_Cash Conversion Cycle_ sehat).

### 4. Ekuitas mencerminkan kekayaan bersih dari setoran pemilik dan laba ditahan

$$
\text{Ekuitas} = \text{Aset} - \text{Liabilitas}
$$

- **Perusahaan Perseorangan / CV / Firma**: Ekuitas cukup tercatat dalam satu akun tunggal (**Modal Pemilik**).
- **Perseroan Terbatas (PT)**: Terbagi menjadi kontribusi pemegang saham dan akumulasi hasil operasional:

```mermaid
flowchart TD
    Ekuitas["Total Ekuitas (Nilai Bersih)"]

    Ekuitas --> ModalPemilik["Komponen Modal Pemilik / Pemegang Saham"]
    Ekuitas --> HasilOperasional["Komponen Hasil Operasional"]

    ModalPemilik --> ModalDisetor["1. Modal Disetor<br/>(Setoran modal awal para pendiri)"]
    ModalPemilik --> TambahanModal["2. Tambahan Modal Disetor<br/>(Agio saham dari IPO, Rights Issue, Private Placement)"]
    ModalPemilik --> SahamTreasuri["3. Saham Treasuri<br/>(Pengurang ekuitas dari aksi buyback saham)"]

    HasilOperasional --> RetainedEarnings["4. Saldo Laba Ditahan<br/>(Retained Earnings)"]
    RetainedEarnings --> Alokasi1["Reinvestasi ekspansi cabang/pabrik"]
    RetainedEarnings --> Alokasi2["Pelunasan kewajiban/utang"]
    RetainedEarnings --> Alokasi3["Cadangan operasional bisnis"]
```

- **Modal Disetor (_Paid-in Capital_)**: Setoran modal awal sah para pendiri yang nilainya tetap kecuali ada perubahan anggaran dasar (contoh: **Rp10 miliar** dari Pak Agus Rp5 M + Pak Budi Rp5 M).
- **Tambahan Modal Disetor (_Additional Paid-in Capital / APIC_)**: Modal tambahan pasca-pendirian melalui IPO, _Rights Issue_, atau _Private Placement_ (contoh: IPO 10 juta lembar saham baru menghimpun **Rp40 miliar** setelah 8 tahun beroperasi).
- **Saham Treasuri (_Treasury Shares_)**: Akun kontra-ekuitas (**pengurang ekuitas**) dari pembelian kembali saham (_buyback_) di bursa (contoh: _buyback_ 1 juta lembar @ Rp500 = **Rp500 juta** saat manajemen menilai saham _undervalued_).
- **Saldo Laba Ditahan (_Retained Earnings_)**: Akumulasi laba bersih operasional yang **tidak dibagikan sebagai dividen**.

#### a. Opsi alokasi laba bersih perusahaan

```mermaid
flowchart TD
    LabaBersih["Laba Bersih Perusahaan"] --> Opsi1["1. Dibagikan 100% sebagai Dividen"]
    LabaBersih --> Opsi2["2. Sebagian Dibagi Dividen & Sebagian Ditahan"]
    LabaBersih --> Opsi3["3. Ditahan 100% (Retained Earnings)"]

    Opsi2 --> DividenKas["Dividen Kas ke Investor"]
    Opsi2 --> DiputarKembali["Diputar Kembali ke Operasional"]

    Opsi3 --> Ekspansi["Ekspansi & Pertumbuhan Masa Depan"]
    Opsi3 --> PelunasanUtang["Membayar Utang & Beban Finansial"]
    Opsi3 --> Ketahanan["Memperkuat Ketahanan Likuiditas"]
```

- **Alasan menahan laba**: Perusahaan dalam fase ekspansi agresif sering membatasi atau meniadakan dividen agar laba dapat membiayai cabang baru, pabrik, peralatan, pelunasan utang, atau R&D.
- **Contoh**: Laba bersih _Stockbit Chickz_ 2019 sebesar **Rp850 juta** diputuskan RUPS untuk ditahan 100% (dividen 0%) demi ekspansi cabang ke kota lain, sehingga seluruh Rp850 juta masuk ke **Saldo Laba Ditahan**.

### 5. Neraca dicatat dengan prinsip biaya historis atau nilai wajar

```mermaid
flowchart LR
    subgraph Historis["1. Prinsip Biaya Historis (Historical Cost)"]
        H1["Perolehan di Masa Lalu"] --> H2["Dicatat Sesuai Harga Beli Asli"]
        H2 --> H3["Nilai Buku Tetap Tidak Berubah<br/>(Kecuali Beban Depresiasi/Amortisasi)"]
    end

    subgraph Wajar["2. Prinsip Nilai Wajar (Fair Value)"]
        W1["Perubahan Harga Pasar"] --> W2["Revaluasi Independen oleh KJPP"]
        W2 --> W3["Nilai Tercatat Disesuaikan Nilai Pasar Terkini"]
    end
```

- **Biaya Historis (_Historical Cost_)**: Nilai tercatat tetap sebesar harga perolehan saat transaksi (hanya berkurang akibat akumulasi depresiasi/amortisasi), tidak mengikuti kenaikan harga pasar.
- **Nilai Wajar (_Fair Value_)**: Nilai tercatat disesuaikan ke estimasi pasar terkini melalui **revaluasi aset** oleh penilai independen terakreditasi, yaitu **Kantor Jasa Penilai Publik (KJPP)** — tidak boleh ditentukan sepihak oleh emiten.
- **Contoh**: Sebidang tanah dibeli 3 tahun lalu seharga **Rp700 juta**. Dengan _Historical Cost_, neraca tetap mencatat **Rp700 juta**. Dengan _Fair Value_, setelah sertifikat penilaian KJPP menyatakan nilai pasar menjadi **Rp900 juta**, neraca baru boleh diperbarui ke **Rp900 juta**.
