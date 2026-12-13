# Analisis Finansial Usaha Pre-Order (PO) Rumahan

| Metadata      | Value                      |
| ------------- | -------------------------- |
| Author        | Lyzander Marciano Andrylie |
| Creation Date | Oct 24, 2026               |
| Last Updated  | Dec 13, 2026               |

## References

- [3_income_statement.md](../saham/stockbit-academy/2_memahami_laporan_keuangan/3_income_statement.md): Prinsip dasar laporan laba rugi (Pendapatan, HPP, Laba Kotor, OPEX, dan Laba Bersih)
- [5_rasio_laporan_keuangan.md](../saham/stockbit-academy/2_memahami_laporan_keuangan/5_rasio_laporan_keuangan.md): Rumus dan interpretasi Gross Profit Margin (GPM) dan Net Profit Margin (NPM)

## Description

Panduan finansial untuk usaha rumahan berbasis _Pre-Order_ (PO) yang dikerjakan secara perorangan tanpa karyawan maupun iklan berbayar, mencakup perhitungan HPP per unit, alokasi OPEX rumahan, margin keuntungan (GPM & NPM), serta titik balik modal (_Break-Even Point_ / BEP).

## Concepts

### 1. Alur laba rugi perorangan berfokus pada lima pos utama

Perhitungan keuntungan usaha rumahan menyederhanakan laporan laba rugi menjadi tiga tahap aliran dari pendapatan hingga laba bersih:

```mermaid
flowchart LR
    Rev["1. Pendapatan (Revenue)<br/>Harga Jual x Jumlah Unit Terjual"] -->|Dikurangi HPP| GP["2. Laba Kotor (Gross Profit)<br/>Pendapatan - HPP"]
    GP -->|Dikurangi OPEX Rumahan| NP["3. Laba Bersih (Net Income)<br/>Uang untung murni masuk kantong"]
```

- **Pendapatan (_Revenue_)**: Total uang yang diterima dari pembeli ($\text{Harga Jual} \times \text{Jumlah Unit}$).
- **Harga Pokok Penjualan (_HPP / COGS_)**: Total biaya bahan baku langsung ditambah kemasan langsung per unit.
- **Laba Kotor (_Gross Profit_)**: Keuntungan kotor setelah biaya bahan dan kemasan tertutup ($\text{Pendapatan} - \text{HPP}$).
- **Beban Operasional (_OPEX_)**: Alokasi biaya utilitas pendukung rumahan (listrik alat, kantong luar, sabun cuci).
- **Laba Bersih (_Net Income_)**: Keuntungan murni yang menjadi penghasilan pribadi setelah seluruh biaya terbayar.

### 2. HPP per unit dihitung dari harga satuan bahan dan takaran resep

$$
\text{HPP per Unit} = \text{Total Biaya Bahan Baku Terpakai} + \text{Biaya Wadah / Kemasan Langsung}
$$

#### a. Langkah 1: Konversi harga beli kemasan ke harga per satuan

$$
\text{Harga per Satuan} = \frac{\text{Harga Beli Kemasan}}{\text{Ukuran / Berat Bersih Kemasan}}
$$

| No  | Komponen                         | Ukuran Kemasan | Satuan | Harga Beli | Harga per Satuan  |
| :-: | :------------------------------- | :------------: | :----: | :--------: | :---------------: |
|  1  | **Bahan Baku A**                 |     1.000      |   g    | Rp100.000  |   **Rp100 / g**   |
|  2  | **Bahan Baku B**                 |      500       |   ml   |  Rp75.000  |  **Rp150 / ml**   |
|  3  | **Bahan Baku C**                 |      250       |   g    |  Rp50.000  |   **Rp200 / g**   |
|  4  | **Bahan Tambahan D**             |      100       |   g    |  Rp20.000  |   **Rp200 / g**   |
|  5  | **Kemasan Langsung (Box/Wadah)** |       10       |  pcs   |  Rp25.000  | **Rp2.500 / pcs** |

#### b. Langkah 2: Kalikan takaran per unit dengan harga satuan

| Komponen Produk              | Takaran per Unit | Rumus Perhitungan Modal            |  Biaya (Rp)  |
| :--------------------------- | :--------------: | :--------------------------------- | :----------: |
| Bahan Baku A                 |       80 g       | $80\text{ g} \times \text{Rp100}$  |   Rp8.000    |
| Bahan Baku B                 |      40 ml       | $40\text{ ml} \times \text{Rp150}$ |   Rp6.000    |
| Bahan Baku C                 |       20 g       | $20\text{ g} \times \text{Rp200}$  |   Rp4.000    |
| Bahan Tambahan D             |       5 g        | $5\text{ g} \times \text{Rp200}$   |   Rp1.000    |
| **Subtotal Bahan Baku**      |                  |                                    | **Rp19.000** |
| Kemasan Langsung (Box/Wadah) |      1 pcs       | 1 pcs kemasan produk               |   Rp2.500    |
| **TOTAL HPP PER UNIT**       |                  |                                    | **Rp21.500** |

### 3. OPEX rumahan dialokasikan secara proporsional per unit

Tanpa sewa tempat, gaji karyawan, dan iklan berbayar, beban operasional cukup dialokasikan dari utilitas produksi:

| Pos Biaya Operasional Rumahan | Keterangan                                 | Estimasi per Unit  |
| :---------------------------- | :----------------------------------------- | :----------------: |
| **Listrik & Utilitas Alat**   | Pemakaian listrik alat produksi / kulkas   |      Rp1.500       |
| **Kemasan Luar**              | Plastik pembungkus luar / kresek / kantong |      Rp1.000       |
| **Sanitasi & Cuci Alat**      | Air dan sabun pembersih peralatan          |       Rp500        |
| **TOTAL OPEX RUMAHAN**        | **Alokasi biaya per unit**                 | **Rp3.000 / unit** |

### 4. Margin keuntungan (GPM & NPM) mengukur ketebalan profitabilitas

- **Gross Profit Margin (GPM)**: Persentase sisa keuntungan kotor setelah HPP tertutup, digunakan untuk menutup OPEX dan mencetak laba bersih:

$$
\text{GPM} = \frac{\text{Laba Kotor}}{\text{Pendapatan}} \times 100\% = \frac{\text{Harga Jual} - \text{HPP}}{\text{Harga Jual}} \times 100\%
$$

- **Net Profit Margin (NPM)**: Persentase keuntungan murni yang masuk kantong setelah seluruh biaya (bahan, kemasan, dan operasional) terbayar:

$$
\text{NPM} = \frac{\text{Laba Bersih}}{\text{Pendapatan}} \times 100\% = \frac{\text{Laba Bersih per Unit}}{\text{Harga Jual per Unit}} \times 100\%
$$

- **Target margin sehat usaha makanan rumahan**: Usahakan **GPM $\ge 40\%$** dan **NPM $\ge 25\%–30\%$** (NPM di atas 30% tergolong sangat sehat).

### 5. Break-Even Point (BEP) memisahkan balik modal bahan dan investasi alat

```mermaid
flowchart TD
    BEP["Analisis Balik Modal (BEP)"]
    BEP --> B1["1. Balik Modal Belanja Bahan (Per Kloter PO)<br/>Berapa unit agar uang belanja bahan hari ini kembali?"]
    BEP --> B2["2. Balik Modal Investasi Alat (Jangka Panjang)<br/>Berapa unit agar modal beli mixer/oven kembali?"]
```

- **BEP Belanja per Kloter (_Cashflow Safety_)**: Jumlah unit yang harus laku agar total modal belanja bahan satu kloter kembali 100%:

$$
\text{BEP Belanja per Kloter (Unit)} = \frac{\text{Total Modal Belanja Bahan yang Dikeluarkan}}{\text{Harga Jual per Unit}}
$$

- **BEP Investasi Alat (_Fixed Cost BEP_)**: Total unit kumulatif yang harus terjual lintas kloter agar harga pembelian peralatan baru (misal mixer atau cetakan) tertutup dari laba bersih:

$$
\text{BEP Investasi Alat (Unit)} = \frac{\text{Harga Beli Peralatan}}{\text{Laba Bersih per Unit}}
$$

## Applications

### Simulasi 1 Kloter PO (10 Unit @ Rp40.000)

| Pos Keuangan                  | Cara Hitung                        | Per Unit (Rp) | Total 1 Kloter / 10 Unit (Rp) |
| :---------------------------- | :--------------------------------- | :-----------: | :---------------------------: |
| **Pendapatan (Revenue)**      | 10 unit $\times$ Rp40.000          | **Rp40.000**  |         **Rp400.000**         |
| Harga Pokok Penjualan (HPP)   | 10 unit $\times$ Rp21.500          |  (Rp21.500)   |          (Rp215.000)          |
| **LABA KOTOR (GROSS PROFIT)** | $\text{Pendapatan} - \text{HPP}$   | **Rp18.500**  |         **Rp185.000**         |
| Beban Operasional (OPEX)      | 10 unit $\times$ Rp3.000           |   (Rp3.000)   |          (Rp30.000)           |
| **LABA BERSIH (NET INCOME)**  | **Keuntungan murni masuk kantong** | **Rp15.500**  |         **Rp155.000**         |

- **Hasil GPM**: $\dfrac{\text{Rp18.500}}{\text{Rp40.000}} \times 100\% = \mathbf{46,25\%}$ (dari setiap Rp100 harga jual, tersisa Rp46,25 sebagai laba kotor).
- **Hasil NPM**: $\dfrac{\text{Rp15.500}}{\text{Rp40.000}} \times 100\% = \mathbf{38,75\%}$ (dari setiap Rp100 harga jual, Rp38,75 merupakan keuntungan bersih pribadi — sangat sehat karena > 30%).
- **Hasil BEP Belanja per Kloter** (modal bahan Rp215.000): $\dfrac{\text{Rp215.000}}{\text{Rp40.000}} = 5,375 \approx \mathbf{6\text{ unit}}$ — setelah 6 unit pertama terjual, uang belanja bahan kembali 100% dan 4 unit berikutnya menjadi porsi keuntungan tanpa risiko rugi modal bahan.
- **Hasil BEP Investasi Alat** (contoh beli mixer/cetakan Rp620.000): $\dfrac{\text{Rp620.000}}{\text{Rp15.500}} = \mathbf{40\text{ unit}}$ (4 kloter PO @ 10 unit) — penjualan mulai unit ke-41 bebas beban investasi alat.

### Pedoman Praktis Sistem PO Perorangan

- **Minimal Kuota Pemesanan (_Slot Batch_)**: Jadikan BEP belanja per kloter sebagai batas minimum buka PO (contoh: jika BEP = 6 unit, pasang kuota minimal 8–10 unit agar pasti mengantongi laba bersih).
- **Pembayaran Lunas / DP di Depan**: Minta transfer saat pesanan dicatat agar dana pembeli langsung membiayai belanja bahan baku tanpa menguras modal pribadi.
- **Jaga Margin Sehat**: Pertahankan **GPM $\ge 40\%$** dan **NPM $\ge 25\%–30\%$** agar tenaga produksi sebanding dengan keuntungan.
