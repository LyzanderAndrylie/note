# Income Statement (Laporan Laba Rugi)

| Metadata      | Value                      |
| ------------- | -------------------------- |
| Author        | Lyzander Marciano Andrylie |
| Creation Date | Oct 3, 2026                |
| Last Updated  | Dec 13, 2026               |

## References

- [Stockbit Academy - Memahami Laporan Keuangan](https://stockbit.com/academy/modules/2): Struktur laporan laba rugi (_Profit and Loss Statement_) dari _Top Line_ hingga _Bottom Line_
- [1_laporan_keuangan.md](./1_laporan_keuangan.md): Posisi _Income Statement_ di antara empat komponen utama laporan keuangan
- [2_balance_sheet.md](./2_balance_sheet.md): Keterkaitan saldo neraca (depresiasi aset tetap, utang berbunga, laba ditahan) dengan laba rugi
- [4_cash_flow_statement.md](./4_cash_flow_statement.md): Perbedaan basis akrual di _Income Statement_ vs basis kas di _Operating Cash Flow_
- [5_rasio_laporan_keuangan.md](./5_rasio_laporan_keuangan.md): Rasio profitabilitas (GPM, NPM, ROA, ROE) dan Interest Coverage Ratio
- [preorder.md](../../../usaha/preorder.md): Penerapan prinsip dasar laporan laba rugi pada usaha _Pre-Order_ rumahan

## Description

Laporan Laba Rugi (_Income Statement_ / P&L) merangkum akumulasi pendapatan, biaya produksi, beban usaha, beban keuangan, dan pajak selama satu rentang periode akuntansi dari _Top Line_ (_Revenue_) hingga _Bottom Line_ (_Net Income_). Analisis lapis demi lapis membantu investor menilai skala bisnis, efisiensi struktur biaya, dan kualitas laba dari operasi inti.

## Concepts

### 1. Laporan laba rugi mengalir berurutan dari Top Line ke Bottom Line

Berbeda dari _Balance Sheet_ yang bersifat _snapshot_ satu tanggal, _Income Statement_ merekam aktivitas bisnis selama periode berjalan (kuartal, semester, atau tahunan) untuk mengevaluasi **skala bisnis**, **struktur biaya**, **efisiensi & profitabilitas**, serta **kualitas laba**.

![Contoh tampilan Laporan Laba Rugi Stockbit Chickz](./attachments/laporan-laba-rugi-stockbit-chickz.png)

- **Top Line (_Revenue_)**: Baris paling atas yang menunjukkan total penjualan kotor.

![Sorotan baris Top Line pada laporan laba rugi](./attachments/top-line.png)

- **Bottom Line (_Net Income_)**: Baris akhir yang mencerminkan keuntungan murni tersisa setelah seluruh biaya dipotong.

![Sorotan baris Bottom Line pada laporan laba rugi](./attachments/bottom-line.png)

```mermaid
flowchart LR
    A["Top Line<br/>(Pendapatan / Revenue)"] -->|Dikurangi HPP| B["Laba Kotor<br/>(Gross Profit)"]
    B -->|Dikurangi Beban Usaha| C["Laba Operasional<br/>(Operating Profit)"]
    C -->|Disesuaikan Keuangan & Pajak| D["Bottom Line<br/>(Laba Bersih / Net Income)"]
```

### 2. Pendapatan dikurangi HPP menghasilkan Laba Kotor

- **Pendapatan (_Revenue / Sales_)**: Total nilai moneter yang diakui dari penjualan barang atau jasa dalam satu periode; motor utama pertumbuhan laba bersih jangka panjang (contoh _Stockbit Chickz_: penjualan paket menu ayam goreng).
- **Harga Pokok Penjualan (_HPP / COGS_)**: Seluruh biaya langsung (_direct costs_) dalam proses produksi barang atau penyediaan jasa:

```mermaid
flowchart TD
    HPP["Harga Pokok Penjualan (HPP / COGS)"]
    HPP --> Raw["1. Biaya Bahan Baku (Raw Materials)<br/>Contoh: Daging ayam, bumbu, tepung, minyak"]
    HPP --> Labor["2. Biaya Tenaga Kerja Langsung (Direct Labor)<br/>Contoh: Upah juru masak / koki penggorengan"]
    HPP --> Overhead["3. Biaya Pabrikasi Lainnya (Factory Overhead)<br/>Contoh: Gas dapur, listrik dapur, kemasan makanan"]
```

- **Laba Kotor (_Gross Profit_)**: Keuntungan awal sebelum beban operasional, keuangan, dan pajak:

$$
\text{Laba Kotor} = \text{Pendapatan} - \text{HPP}, \qquad \text{GPM} = \frac{\text{Laba Kotor}}{\text{Pendapatan}} \times 100\%
$$

- **Contoh (_Stockbit Chickz_ Q4 2020)**: Pendapatan **Rp150 miliar** dikurangi HPP **Rp50 miliar** menghasilkan Laba Kotor **Rp100 miliar** (GPM **66,7%**).

> [!TIP]
> Semakin efisien pengendalian HPP, semakin tebal _Gross Profit Margin_ sebagai bantalan untuk menutup beban operasional berikutnya.

### 3. Beban operasional dan pos lain-lain menentukan Laba Operasional (EBIT)

#### a. Beban operasional (_Operating Expenses / OPEX_)

Biaya rutin harian di luar produksi langsung:

```mermaid
flowchart TD
    Opex["Beban Operasional (OPEX)"]
    Opex --> Selling["1. Beban Penjualan & Pemasaran (Selling & Marketing Expenses)"]
    Opex --> GA["2. Beban Umum & Administrasi (General & Administrative Expenses)"]

    Selling --> S1["Iklan digital (YouTube, Instagram)"]
    Selling --> S2["Promosi, diskon, endorsement"]
    Selling --> S3["Biaya logistik & armada distribusi"]

    GA --> G1["Gaji manajemen & staf kantor pusat"]
    GA --> G2["Sewa gedung kantor administrasi"]
    GA --> G3["Biaya IT & sistem informasi"]
    GA --> G4["Jasa konsultan hukum, pajak, & audit"]
```

- **Beban Penjualan & Pemasaran**: Iklan (cetak, TV, YouTube, Instagram), promosi, event, _endorsement_, distribusi/kurir ke gerai (contoh: kampanye media sosial menu ayam krispi pedas _Stockbit Chickz_).
- **Beban Umum & Administrasi (_G&A_)**: Gaji direksi, akuntansi, HRD, legal, lisensi merek & software kantor, audit independen, _training_, perlengkapan kantor, dan IT (contoh: gaji bulanan divisi keuangan dan HRD).

#### b. Pendapatan dan beban lain-lain (_Other Income & Expenses_)

Mencatat transaksi **non-inti (_non-core_)** yang bersifat **insidental / tidak rutin** dan dipisahkan dari operasi utama:

```mermaid
flowchart LR
    subgraph PosLain["Akun Lain-Lain (Non-Core)"]
        Income["Pendapatan Lain-lain (Other Income)"]
        Expense["Beban Lain-lain (Other Expense)"]
    end

    Income --> I1["Laba penjualan aset tetap (Gain on sale)"]
    Income --> I2["Pendapatan sewa aset menganggur"]
    Income --> I3["Keuntungan selisih kurs valas"]

    Expense --> E1["Rugi penjualan aset tetap (Loss on sale)"]
    Expense --> E2["Rugi penjualan surat berharga"]
    Expense --> E3["Kerugian selisih kurs valas"]
```

- **Contoh pelepasan aset**: Truk operasional _Stockbit Chickz_ bernilai buku **Rp80 juta**; jika dijual **Rp70 juta** timbul rugi **-Rp10 juta** (**Beban Lain-lain**), sedangkan jika dijual **Rp100 juta** timbul untung **+Rp20 juta** (**Pendapatan Lain-lain**).

#### c. Laba operasional (_Operating Profit / EBIT_)

Laba murni bisnis inti sebelum bunga dan pajak (_Earnings Before Interest and Taxes_ / EBIT), mengisolasi efisiensi operasi tanpa terdistorsi struktur utang maupun pajak:

$$
\text{Laba Operasional (EBIT)} = \text{Laba Kotor} - (\text{Beban Penjualan} + \text{Beban G\&A}) \pm \text{Pendapatan/(Beban) Lain-Lain}
$$

- **Contoh (Q4 2020)**: Laba Kotor **Rp4.200 miliar** dikurangi Beban Operasional **Rp3.904,5 miliar** = **Rp295,5 miliar**.

### 4. Aktivitas keuangan dan pajak membawa EBIT ke Laba Bersih

```mermaid
flowchart TD
    Finance["Aktivitas Keuangan (Financing)"]
    Finance --> Positif["Pendapatan Keuangan (Finance Income)<br/>Berasal dari simpanan kas & investasi likuid"]
    Finance --> Negatif["Beban Keuangan (Finance Costs)<br/>Berasal dari kewajiban bunga utang pinjaman"]

    Positif --> ExPos["Contoh: Bunga tabungan giro, bunga deposito"]
    Negatif --> ExNeg["Contoh: Bunga pinjaman bank, kupon obligasi"]
```

- **Pendapatan Keuangan (_Finance Income_)**: Bunga simpanan giro/deposito (contoh: kas menganggur **Rp10 miliar** $\times$ bunga **4%/tahun** = **Rp400 juta/tahun**).
- **Beban Keuangan (_Finance Costs / Interest Expense_)**: Bunga pinjaman bank atau kupon obligasi (contoh: pinjaman bank **Rp10 miliar** $\times$ bunga **12%/tahun** = **Rp1,2 miliar/tahun**).
- **Laba Sebelum Pajak (_EBT_)**: Dasar pengenaan pajak penghasilan badan:

$$
\text{EBT} = \text{Laba Operasional} + \text{Pendapatan Keuangan} - \text{Beban Keuangan}
$$

- **Beban Pajak Penghasilan (_Income Tax Expense_)**: Gabungan pajak kini (_current tax_) dan pajak tangguhan (_deferred tax_), dihitung sebagai $\text{Persentase Pajak Efektif} \times \text{EBT}$. Jika perusahaan membukukan rugi sebelum pajak, tidak dikenakan beban pajak penghasilan periode berjalan.
- **Laba Bersih (_Net Income / Bottom Line_)**: $\text{Laba Bersih} = \text{EBT} - \text{Beban Pajak Penghasilan}$; sumber utama pembagian dividen maupun penambahan ekuitas.

### 5. Laporan konsolidasian memisahkan laba pemilik induk dan kepentingan non-pengendali

Pada emiten yang memiliki anak usaha tidak 100%, total laba bersih konsolidasian dialokasikan berdasarkan porsi kepemilikan:

```mermaid
flowchart TD
    TotalNet["Total Laba Bersih Konsolidasian"]
    TotalNet --> Induk["1. Laba Bersih yang Diatribusikan kepada Pemilik Entitas Induk<br/>(Net Income Attributable to Owners of the Parent)"]
    TotalNet --> Minoritas["2. Kepentingan Non-Pengendali<br/>(Non-Controlling Interest / Minority Interest)"]

    Induk --> Saham["Hak sah milik investor pemegang saham induk perusahaan<br/>(Digunakan untuk hitung EPS, PER, ROE)"]
    Minoritas --> Luar["Hak pihak ketiga / mitra pemilik porsi minoritas di anak usaha"]
```

$$
\text{Laba Pemilik Entitas Induk} = \text{Laba Bersih Konsolidasian} - \text{Kepentingan Non-Pengendali}
$$

- **Contoh**: _Stockbit Chickz_ memiliki **51%** saham anak usaha _Bibit Chickz_ (mitra eksternal **49%**). Jika _Bibit Chickz_ mencetak laba bersih **Rp100 juta**, laporan konsolidasian menampilkan total Rp100 juta yang terbagi atas **Rp49 juta** (Kepentingan Non-Pengendali) dan **Rp51 juta** (Pemilik Entitas Induk).

> [!IMPORTANT]
> Selalu gunakan pos **Laba Bersih yang Diatribusikan kepada Pemilik Entitas Induk** saat menghitung EPS, PER, dan ROE karena pos inilah yang mencerminkan hak riil pemegang saham induk.

## Applications

### Format ringkas susunan Laporan Laba Rugi

Simbol operasi: `(+)` penambah, `(-)` pengurang, `(=)` hasil/subtotal, `(+/-)` penyesuaian fleksibel (menambah bila untung, mengurangi bila rugi).

|   No   | Pos Akun Keuangan                     | Operasi & Formula                                                        |   Posisi / Istilah    |
| :----: | :------------------------------------ | :----------------------------------------------------------------------- | :-------------------: |
| **1**  | **Pendapatan Bersih (_Revenue_)**     | `(+)` Total penjualan produk/jasa ke pelanggan                           |     **Top Line**      |
|   2    | Beban Pokok Penjualan (_HPP / COGS_)  | `(-)` Bahan baku, tenaga kerja langsung, overhead                        |       Pengurang       |
| **3**  | **Laba Kotor (_Gross Profit_)**       | `(=)` $\text{Pendapatan} - \text{HPP}$                                   |       Subtotal        |
|   4    | Beban Penjualan & Pemasaran           | `(-)` Iklan, promosi, endorsement, distribusi                            |       Pengurang       |
|   5    | Beban Umum & Administrasi (_G&A_)     | `(-)` Gaji kantor, sewa, IT, konsultan, audit                            |       Pengurang       |
|   6    | Pendapatan / (Beban) Lain-lain        | `(+/-)` Laba/rugi penjualan aset tetap, selisih kurs                     |      Penyesuaian      |
| **7**  | **Laba Operasional (_EBIT_)**         | `(=)` $\text{Laba Kotor} - \text{OPEX} \pm \text{Hasil Lain-lain}$       |       Subtotal        |
|   8    | Pendapatan Keuangan                   | `(+)` Bunga giro/deposito                                                |       Penambah        |
|   9    | Beban Keuangan                        | `(-)` Bunga pinjaman bank, kupon obligasi                                |       Pengurang       |
| **10** | **Laba Sebelum Pajak (_EBT_)**        | `(=)` $\text{EBIT} + \text{Pendapatan Keuangan} - \text{Beban Keuangan}$ |       Subtotal        |
|   11   | Beban Pajak Penghasilan               | `(-)` $\text{Tarif Pajak Efektif} \times \text{EBT}$                     |       Pengurang       |
| **12** | **Laba Bersih Tahun Berjalan**        | `(=)` $\text{EBT} - \text{Beban Pajak}$                                  |    **Bottom Line**    |
|   13   | _Kepentingan Non-Pengendali_          | `(-)` Porsi hak mitra minoritas di anak usaha                            |       Pengurang       |
| **14** | **Laba Bersih Pemilik Entitas Induk** | `(=)` Hak mutlak pemegang saham induk                                    | **Dasar EPS/PER/ROE** |
