# Platform Investasi Saham Indonesia

| Metadata      | Value                      |
| ------------- | -------------------------- |
| Author        | Lyzander Marciano Andrylie |
| Creation Date | Sep 6, 2026                |
| Last Updated  | Dec 13, 2026               |

## References

- [1_basic_pasar_modal.md](./stockbit-academy/1_basic_pasar_modal/1_basic_pasar_modal.md): Mekanisme transaksi saham, peran perusahaan sekuritas (broker), RDN, dan komponen biaya transaksi
- [5_rasio_laporan_keuangan.md](./stockbit-academy/2_memahami_laporan_keuangan/5_rasio_laporan_keuangan.md): Praktik analisis rasio keuangan emiten menggunakan fitur Stockbit Pro
- [certification.md](../certification.md): Sertifikasi WPPE, WAPERD, dan WMI bagi profesional sekuritas dan fintech

## Description

Platform sekuritas saham di Indonesia bertindak sebagai perantara transaksi efek antara investor ritel dan BEI dengan struktur biaya _all-in_ (komisi broker, levy bursa, PPN komisi, dan PPh final saat jual). Memahami rincian biaya transaksi dan kategori kompetitor membantu investor memilih platform sesuai kebutuhan fitur, modal awal, dan ekosistem perbankan.

## Concepts

### 1. Struktur biaya transaksi saham Stockbit bersifat all-in

Stockbit menerapkan tarif transaksi **0,15% untuk beli** dan **0,25% untuk jual** yang bersifat _all-in_, sehingga investor tidak membayar pungutan tambahan di luar persentase tersebut:

- **Biaya Broker**: Komisi untuk Stockbit Sekuritas sebagai perantara transaksi.
- **Biaya Levy (0,043%)**: Biaya penggunaan fasilitas bursa yang disetor ke BEI, KPEI, dan KSEI.
- **PPN Biaya Broker (11%)**: Pajak Pertambahan Nilai yang dikenakan hanya pada porsi komisi broker (bukan dari total nilai transaksi).
- **PPh Final (0,1%)**: Pajak penjualan yang hanya dikenakan saat **menjual** saham; menjadi penyebab fee jual (0,25%) lebih besar daripada fee beli (0,15%).

#### a. Ilustrasi perhitungan fee beli Rp10.000.000

| Komponen                   | Perhitungan             | Nominal      | Keterangan                            |
| :------------------------- | :---------------------- | :----------- | :------------------------------------ |
| **Total Fee Beli (0,15%)** | `Rp10.000.000 × 0,15%`  | **Rp15.000** | **Total akhir yang dibayar investor** |
| Biaya Levy (0,043%)        | `Rp10.000.000 × 0,043%` | Rp4.300      | Disetor ke BEI, KPEI, KSEI            |
| Komisi Broker + PPN 11%    | `Rp15.000 − Rp4.300`    | Rp10.700     | Porsi Stockbit & pajak komisi         |
| _— Porsi Komisi Broker_    | `Rp10.700 ÷ 1,11`       | ± Rp9.640    | Pendapatan bersih broker              |
| _— Porsi PPN 11%_          | `± Rp9.640 × 11%`       | ± Rp1.060    | Disetor oleh broker ke kas negara     |

> [!NOTE]
> Investor **tetap hanya membayar Rp15.000**, bukan Rp15.000 + PPN. PPN dibebankan kepada investor sebagai pengguna jasa, tetapi pemotongannya sudah otomatis tercakup di dalam total fee 0,15%.

### 2. Kompetitor platform saham terbagi menjadi tiga kategori ekosistem

Kompetitor Stockbit di pasar modal Indonesia dikelompokkan berdasarkan fokus pengguna, kelengkapan fitur trading, dan afiliasi perbankan:

#### a. Kompetitor langsung (fokus digital & milenial)

Antarmuka (_UI_) modern, pendaftaran 100% online, dan umumnya tanpa minimum deposit awal:

| Platform                           | Cakupan Instrumen                                                                                     | Fee & Keunggulan Utama                                                                                                                                          |
| :--------------------------------- | :---------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Ajaib**                          | Saham IDX, reksa dana, kripto (Ajaib Kripto)                                                          | Kompetitor terdekat Stockbit di segmen pemula; UI simpel; fee mirip Stockbit (Beli 0,15%, Jual 0,25%) dengan _tiering_ lebih murah untuk volume transaksi besar |
| **Pluang**                         | Multi-aset: saham IDX (via mitra sekuritas berizin OJK), saham AS (Nasdaq/NYSE), kripto, emas digital | Cocok untuk investor yang menginginkan satu aplikasi lintas kelas aset                                                                                          |
| **Reku**                           | Saham AS (_US Stocks & ETF_) dan kripto (berizin Bappebti / mekanisme PALN)                           | **Bukan** saham lokal IDX; relevan untuk diversifikasi ke bursa global                                                                                          |
| **SimInvest** (Sinarmas Sekuritas) | Saham lokal IDX                                                                                       | Platform digital murni tanpa minimum deposit dengan sistem poin loyalitas (StarPoin)                                                                            |

#### b. Kompetitor tradisional (pemain besar & institusi)

Sekuritas senior dengan riset mendalam dan stabilitas sistem tinggi; populer di kalangan _trader_ aktif dan institusi:

| Platform                                              | Minimum Deposit                                 | Fee Transaksi                     | Karakteristik Utama                                                                                                    |
| :---------------------------------------------------- | :---------------------------------------------- | :-------------------------------- | :--------------------------------------------------------------------------------------------------------------------- |
| **Mirae Asset Sekuritas** (HOTS / Neo HOTS / M-STOCK) | Umumnya Rp1 juta – Rp10 juta (sesuai tipe akun) | Beli 0,15%, Jual 0,25%            | Frekuensi & nilai transaksi salah satu terbesar di BEI; fitur _charting_, _screening_, dan _order book_ sangat lengkap |
| **Indo Premier Sekuritas** (IPOT)                     | Rp0 (tanpa minimum)                             | Beli 0,19%, Jual 0,29% (_all-in_) | Pionir reksa dana (IPOTFund) dan saham online; fitur analitik mendalam meski antarmuka lebih padat bagi pemula         |

#### c. Kompetitor milik bank (ekosistem perbankan)

Ideal bagi investor yang memprioritaskan integrasi langsung rekening bank utama dan keamanan konglomerasi perbankan:

- **Mandiri Sekuritas (Growin' / MOST)**: Bagian dari Bank Mandiri; terhubung erat dengan ekosistem Livin' by Mandiri dengan akses mudah ke pemesanan obligasi/SBN ritel.
- **BCA Sekuritas (BEST / BCAS Mobile)**: Terintegrasi langsung dengan ekosistem BCA sehingga pembukaan akun dan pemindahan dana sangat cepat bagi nasabah BCA.
- **BNI Sekuritas (BIONS)**: _BNI Sekuritas Innovative Online Trading Systems_; sistem trading stabil dengan produk multi-investasi (saham, reksa dana, SBN, EBA) dan edukasi masif.
