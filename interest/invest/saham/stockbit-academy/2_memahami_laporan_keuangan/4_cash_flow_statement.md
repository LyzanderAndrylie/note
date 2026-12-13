# Cash Flow Statement (Laporan Arus Kas)

| Metadata      | Value                      |
| ------------- | -------------------------- |
| Author        | Lyzander Marciano Andrylie |
| Creation Date | Oct 4, 2026                |
| Last Updated  | Dec 13, 2026               |

## References

- [Stockbit Academy - Cash Flow Statement](https://stockbit.com/academy/modules/2/chapters/12): Tiga pilar arus kas (operasi, investasi, pendanaan), perbandingan basis kas vs akrual, dan _Free Cash Flow_
- [1_laporan_keuangan.md](./1_laporan_keuangan.md): Posisi _Cash Flow Statement_ di antara empat komponen utama laporan keuangan
- [2_balance_sheet.md](./2_balance_sheet.md): Saldo kas akhir periode di arus kas harus sama dengan pos Kas di neraca
- [3_income_statement.md](./3_income_statement.md): Perbedaan pengakuan pendapatan/beban berbasis akrual di laporan laba rugi
- [5_rasio_laporan_keuangan.md](./5_rasio_laporan_keuangan.md): Rasio efisiensi modal kerja dan solvabilitas yang memengaruhi arus kas

## Description

Laporan Arus Kas (_Cash Flow Statement_) mencatat penerimaan (_cash inflow_) dan pengeluaran (_cash outflow_) uang kas riil perusahaan selama satu periode melalui tiga pilar: operasi (CFO), investasi (CFI), dan pendanaan (CFF). Karena bebas dari distorsi pencatatan akrual, laporan ini mengungkap kesehatan likuiditas sesungguhnya serta _Free Cash Flow_ ($\text{FCF} = \text{CFO} - \text{Capex}$).

## Concepts

### 1. Laporan arus kas mencatat pergerakan kas riil tanpa distorsi akrual

> _"Income Statement is an opinion, Cash Flow Statement is a fact."_

- **Tujuan**: Memberikan gambaran objektif mengenai uang kas yang benar-benar masuk dan keluar selama periode pelaporan, terlepas dari aturan pengakuan akrual (_accrual accounting_).
- **Ilustrasi (_Stockbit Chickz_ Januari 2021)**: Menjual ayam secara tunai **Rp300 juta** dan secara kredit (tempo) **Rp150 juta**:
  - **Income Statement**: Mencatat pendapatan **Rp450 juta** karena barang telah diserahkan (_accrual basis_).
  - **Cash Flow Statement**: Hanya mencatat penerimaan kas **Rp300 juta** karena Rp150 juta sisanya masih berupa piutang usaha (_accounts receivable_).

```mermaid
flowchart TD
    Sales["Total Penjualan Stockbit Chickz<br/>Rp450 Juta"]
    Sales --> Cash["Penjualan Kas (Rp300 Juta)<br/>Uang riil langsung diterima"]
    Sales --> Credit["Penjualan Kredit (Rp150 Juta)<br/>Masih berupa piutang usaha"]

    Cash --> IS["Dicatat di Income Statement<br/>Pendapatan = Rp450 Juta"]
    Credit --> IS

    Cash --> CFS["Dicatat di Cash Flow Statement<br/>Penerimaan Kas = Rp300 Juta"]
```

### 2. Tiga pilar arus kas merangkum seluruh perputaran dana perusahaan

```mermaid
flowchart TD
    CFS["Cash Flow Statement<br/>(Laporan Arus Kas)"]
    CFS --> CFO["1. Arus Kas dari Aktivitas Operasi<br/>(Operating Cash Flow / CFO)"]
    CFS --> CFI["2. Arus Kas dari Aktivitas Investasi<br/>(Investing Cash Flow / CFI)"]
    CFS --> CFF["3. Arus Kas dari Aktivitas Pendanaan<br/>(Financing Cash Flow / CFF)"]

    CFO --> NetCF["Perubahan Bersih Kas & Setara Kas<br/>(Net Change in Cash)"]
    CFI --> NetCF
    CFF --> NetCF
```

#### a. Arus kas dari aktivitas operasi (_Operating Cash Flow / CFO_)

Mencatat pemasukan dan pengeluaran kas rutin dari bisnis inti perusahaan (penjualan, biaya produksi & pemasaran, gaji karyawan, bunga operasional, dan pajak).

![Komponen inflow dan outflow arus kas aktivitas operasi](./attachments/arus-kas-aktivitas-operasi.png)

| Kategori        | Pos Transaksi                        | Keterangan                                                           |
| :-------------- | :----------------------------------- | :------------------------------------------------------------------- |
| **Inflow (+)**  | **Penerimaan dari pelanggan**        | Kas tunai hasil penjualan barang/jasa serta pelunasan piutang        |
| **Inflow (+)**  | **Penerimaan bunga dan dividen**     | Kas dari bunga deposito/rekening atau dividen investasi operasional  |
| **Outflow (-)** | **Pembayaran ke pegawai & supplier** | Gaji/tunjangan karyawan dan pembelian bahan baku ke pemasok          |
| **Outflow (-)** | **Pembayaran biaya lainnya**         | Biaya operasional harian, pemasaran, listrik, sewa, dan administrasi |
| **Outflow (-)** | **Pembayaran biaya keuangan**        | Beban bunga pinjaman atau fasilitas kredit operasional               |
| **Outflow (-)** | **Pembayaran pajak**                 | Pembayaran pajak penghasilan badan (PPh) ke kas negara               |

> [!NOTE]
> Perusahaan yang gagal mencetak CFO positif secara konsisten berarti bergantung pada pendanaan luar (utang atau modal baru) untuk bertahan.

#### b. Arus kas dari aktivitas investasi (_Investing Cash Flow / CFI_)

Mencatat pergerakan kas dari pembelian atau penjualan aset jangka panjang dan instrumen investasi; pengeluaran kas utamanya berupa belanja modal ekspansi (**_Capital Expenditure / Capex_**) seperti mesin pabrik, gedung, atau outlet baru.

![Komponen inflow dan outflow arus kas aktivitas investasi](./attachments/arus-kas-aktivitas-investasi.png)

| Kategori        | Pos Transaksi                      | Keterangan                                                                |
| :-------------- | :--------------------------------- | :------------------------------------------------------------------------ |
| **Inflow (+)**  | **Penjualan aset tetap**           | Pelepasan properti, tanah, mesin, peralatan, atau kendaraan bekas         |
| **Inflow (+)**  | **Penjualan instrumen investasi**  | Hasil jual surat berharga, saham anak usaha, obligasi, atau reksa dana    |
| **Inflow (+)**  | **Penerimaan pokok piutang**       | Pelunasan pokok pinjaman yang pernah diberikan ke pihak ketiga            |
| **Outflow (-)** | **Pembelian aset tetap (_Capex_)** | Belanja mesin pabrik, _kitchen set_, renovasi, atau pembukaan cabang baru |
| **Outflow (-)** | **Pembelian instrumen investasi**  | Penempatan dana di instrumen jangka panjang atau akuisisi bisnis          |
| **Outflow (-)** | **Pinjaman kepada pihak lain**     | Penyaluran pinjaman modal ke pihak ketiga atau entitas asosiasi           |

> [!TIP]
> CFI bernilai **negatif** (_net outflow_) bukan selalu sinyal buruk — pada _growth company_, ini sering menandakan manajemen aktif berinvestasi (_capex_) untuk memperbesar kapasitas laba masa depan.

#### c. Arus kas dari aktivitas pendanaan (_Financing Cash Flow / CFF_)

Mencatat perubahan struktur permodalan, penarikan/pelunasan pokok utang, dan pembayaran imbal hasil ke pemegang saham. Perusahaan umumnya menarik pendanaan luar saat kas operasional belum cukup atau untuk membiayai ekspansi besar maupun pelunasan utang jatuh tempo.

![Komponen inflow dan outflow arus kas aktivitas pendanaan](./attachments/arus-kas-aktivitas-pendanaan.png)

| Kategori        | Pos Transaksi                   | Keterangan                                                                                                      |
| :-------------- | :------------------------------ | :-------------------------------------------------------------------------------------------------------------- |
| **Inflow (+)**  | **Penerimaan pokok utang**      | Pencairan pinjaman bank/kreditur atau penerbitan obligasi (contoh: _Stockbit Chickz_ meminjam bank Rp20 miliar) |
| **Inflow (+)**  | **Penerimaan penerbitan saham** | Kas masuk dari IPO, _rights issue_, atau _private placement_                                                    |
| **Outflow (-)** | **Pembayaran pokok utang**      | Cicilan pokok utang bank atau pelunasan obligasi jatuh tempo                                                    |
| **Outflow (-)** | **Pembelian kembali saham**     | Pengeluaran kas untuk _share buyback_ di bursa                                                                  |
| **Outflow (-)** | **Pembayaran dividen**          | Pembagian dividen tunai dari laba ditahan kepada pemegang saham                                                 |

### 3. Operating Cash Flow berbeda mendasar dari Income Statement

```mermaid
flowchart LR
    subgraph IS["Income Statement (Accrual Basis)"]
        A1["Penjualan diakui saat transaksi terjadi<br/>(Termasuk penjualan tempo/piutang)"]
        A2["Beban diakui saat kewajiban timbul<br/>(Termasuk utang & beban penyusutan)"]
    end

    subgraph CFS["Operating Cash Flow (Cash Basis)"]
        B1["Kas masuk diakui saat uang fisik diterima<br/>(Hanya uang tunai riil)"]
        B2["Kas keluar diakui saat uang fisik dibayarkan<br/>(Beban non-kas dieliminasi)"]
    end
```

| Parameter                   | Income Statement                                                 | Operating Cash Flow (CFS)                                          |
| :-------------------------- | :--------------------------------------------------------------- | :----------------------------------------------------------------- |
| **Basis Pencatatan**        | **Akrual (_Accrual Basis_)**                                     | **Kas (_Cash Basis_)**                                             |
| **Pengakuan Pendapatan**    | Saat barang/jasa diserahkan (termasuk piutang tempo)             | Saat uang kas riil masuk ke rekening perusahaan                    |
| **Pengakuan Beban**         | Saat kewajiban biaya timbul (termasuk utang usaha belum dibayar) | Saat uang kas riil dibayarkan ke luar                              |
| **Depresiasi & Amortisasi** | Diakui sebagai pengurang laba bersih                             | Ditambahkan kembali (_add back_) karena tidak ada kas fisik keluar |
| **Fokus Penilaian**         | Profitabilitas kinerja operasional                               | Likuiditas dan daya tahan kas bisnis                               |

### 4. Free Cash Flow (FCF) menunjukkan kas bebas setelah belanja modal

$$
\text{Free Cash Flow (FCF)} = \text{Operating Cash Flow (CFO)} - \text{Capital Expenditure (Capex)}
$$

```mermaid
flowchart LR
    OCF["Arus Kas Operasional<br/>(Operating Cash Flow)"] -->|Dikurangi| Capex["Belanja Modal Aset Tetap<br/>(Capital Expenditure / Capex)"]
    Capex --> FCF["Free Cash Flow (FCF)<br/>(Kas Bebas Siap Pakai)"]

    FCF --> Div["Pembayaran Dividen Tunai"]
    FCF --> Buyback["Buyback Saham Perseroan"]
    FCF --> Debt["Pelunasan Pokok Utang Bank"]
    FCF --> Reserve["Cadangan Likuiditas Perusahaan"]
```

> [!IMPORTANT]
> Nilai **_Free Cash Flow_ tidak dicantumkan secara eksplisit** di laporan keuangan resmi; investor harus menghitungnya sendiri dari CFO dikurangi pos belanja modal aset tetap (_Capex_) pada CFI.

- **Kegunaan FCF positif yang konsisten**: Memberi fleksibilitas perusahaan untuk membagikan dividen tunai bertumbuh, melakukan _share buyback_, melunasi utang berbunga, serta menghadapi krisis tanpa menambah utang baru atau mendilusi pemegang saham.

## Applications

### Ringkasan format komprehensif Cash Flow Statement

|   No    | Pos Laporan Arus Kas                            | Formula / Sumber Perhitungan                         | Makna bagi Investor                            |
| :-----: | :---------------------------------------------- | :--------------------------------------------------- | :--------------------------------------------- |
|  **1**  | **Arus Kas Bersih Aktivitas Operasi (_CFO_)**   | $\text{Inflow Operasi} - \text{Outflow Operasi}$     | Kesehatan dan kemandirian bisnis inti          |
|  **2**  | **Arus Kas Bersih Aktivitas Investasi (_CFI_)** | $\text{Inflow Investasi} - \text{Outflow Investasi}$ | Laju dan komitmen ekspansi jangka panjang      |
|  **3**  | **Arus Kas Bersih Aktivitas Pendanaan (_CFF_)** | $\text{Inflow Pendanaan} - \text{Outflow Pendanaan}$ | Kebijakan permodalan, utang, dan dividen       |
| **(=)** | **Kenaikan / (Penurunan) Bersih Kas**           | $\text{CFO} + \text{CFI} + \text{CFF}$               | Perubahan riil saldo kas selama periode        |
| **(+)** | **Kas & Setara Kas Awal Periode**               | Saldo penutup periode sebelumnya                     | Saldo kas pembuka tahun/kuartal                |
| **(=)** | **Kas & Setara Kas Akhir Periode**              | $\text{Saldo Awal} + \text{Perubahan Kas Bersih}$    | **Harus sama dengan pos Kas di Balance Sheet** |
| **FCF** | **Free Cash Flow**                              | $\text{CFO} - \text{Capex}$                          | Kas murni yang bebas dialokasikan              |
