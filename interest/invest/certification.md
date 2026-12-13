# Financial & Capital Market Certifications

| Metadata      | Value                      |
| ------------- | -------------------------- |
| Author        | Lyzander Marciano Andrylie |
| Creation Date | Sep 6, 2026                |
| Last Updated  | Dec 13, 2026               |

## References

- [1_basic_pasar_modal.md](./saham/stockbit-academy/1_basic_pasar_modal/1_basic_pasar_modal.md): Peran OJK, perusahaan sekuritas, Manajer Investasi, dan instrumen pasar modal Indonesia
- [platform.md](./saham/platform.md): Platform sekuritas dan aplikasi investasi ritel yang beroperasi di bawah regulasi OJK

## Description

Sertifikasi profesi keuangan dan pasar modal memvalidasi kompetensi serta kewenangan legal profesional dalam perdagangan efek, pengelolaan reksa dana, dan perencanaan atau analisis investasi. Bagi _Software Engineer_ di industri finansial, sertifikasi ini memperkuat pemahaman _business logic_, siklus transaksi, dan kepatuhan regulasi (_compliance_).

## Concepts

### 1. Kelompok Sertifikasi Perusahaan Efek (OJK)

Perizinan resmi dari Otoritas Jasa Keuangan (OJK) melalui lembaga sertifikasi profesi pasar modal bagi staf perusahaan sekuritas, dibedakan berdasarkan ruang lingkup eksekusi dan pemasaran:

| Sertifikasi                                | Fokus & Target                                                             | Kewenangan Utama                                                                                                             |
| :----------------------------------------- | :------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------- |
| **WPPE** (_Wakil Perantara Pedagang Efek_) | Lisensi penuh (_full broker/dealer license_) untuk profesional sekuritas   | Perantara perdagangan efek, edukasi, pengelolaan rekening nasabah, dan eksekusi order jual-beli langsung ke sistem bursa     |
| **WPPE-P** (_WPPE Pemasaran_)              | Fungsi pemasaran (_sales_) produk efek                                     | Mencari nasabah dan menjelaskan produk efek, dengan batasan eksekusi transaksi langsung ke sistem bursa dibanding WPPE penuh |
| **WPPE-PT** (_WPPE Pemasaran Terbatas_)    | Tingkat dasar bagi staf administrasi pemasaran atau tim prospek tahap awal | Ruang lingkup paling terbatas; beroperasi di bawah pengawasan ketat                                                          |

### 2. Kelompok Pengelolaan Investasi

Sertifikasi profesi yang mengatur pengelolaan portofolio investasi kolektif maupun distribusi produk reksa dana secara legal:

- **WMI (_Wakil Manajer Investasi_)**: Sertifikasi wajib bagi profesional di perusahaan Manajer Investasi (MI) untuk mengelola portofolio kolektif (Reksa Dana) maupun individual; mencakup analisis ekonomi makro/mikro, alokasi aset (_asset allocation_), dan manajemen risiko portofolio.
- **WAPERD (_Wakil Agen Penjual Efek Reksa Dana_)**: Sertifikasi khusus pemasaran dan penjualan produk Reksa Dana; umumnya dimiliki staf perbankan (_Wealth Management_ / _Personal Banker_) atau agen penjual di platform Fintech (APERD).

### 3. Kelompok Perencanaan & Analisis Keuangan

Sertifikasi profesi independen berstandar nasional maupun internasional untuk perencanaan keuangan klien individu hingga analisis investasi institusional:

- **QWP (_Qualified Wealth Planner_)**: Sertifikasi _entry level_ sebelum CFP yang berfokus praktis pada simulasi dan kalkulasi rencana keuangan sederhana bagi nasabah ritel.
- **CFP (_Certified Financial Planner_)**: Sertifikasi internasional dari _Financial Planning Standards Board (FPSB)_ untuk menyusun strategi keuangan komprehensif klien individu (arus kas, asuransi, investasi, pajak, pensiun, dan warisan).
- **CFA (_Chartered Financial Analyst_)**: Sertifikasi global prestisius dari _CFA Institute_ (Level I, II, III) mencakup etika profesional, metode kuantitatif, analisis laporan keuangan (_financial reporting_), ekonomi, ekuitas, pendapatan tetap (_fixed income_), dan manajemen portofolio; umum dimiliki _Portfolio Manager_ dan _Equity Analyst_.

## Applications

Relevansi sertifikasi bagi _Software Engineer_ bergantung pada domain sistem finansial (Fintech, Perbankan, atau _Trading Platform_) yang dibangun:

- **Low-Level System & Trading (Paling Relevan — OMS, EMS, konektivitas bursa)**: Ambil **WPPE** untuk memahami alur transaksi saham end-to-end (input order, validasi batas limit/margin, siklus status order, _matching engine_, hingga penyelesaian kliring di KPEI/KSEI).
- **WealthTech & Robo-Advisor (Sangat Relevan — aplikasi ritel seperti Bareksa, Bibit, Ajaib, Pluang)**:
  - **WAPERD**: Memahami struktur produk reksa dana, siklus NAV harian, _cut-off time_, dan aturan transaksi (_subscription_, _redemption_, _switching_).
  - **WMI**: Mendukung pengembangan algoritma _portfolio management_, _auto-rebalancing_, dan pengelolaan aset.
  - **QWP**: Mendukung implementasi fitur simulasi finansial, _goal-based investing_, dan _Auto-Invest_.
- **Quantitative Finance & High-Level (Prestisius — hedge fund, quantitative trading, analisis kompleks)**: Ambil **CFA** (standar emas global) bagi _software engineer_ atau _quant developer_ untuk mendalami matematika keuangan, statistika tingkat lanjut, valuasi derivatif, dan analisis data finansial kompleks.

> [!TIP]
> **Intisari untuk Software Engineer di Fintech**:
>
> - **WAPERD / WPPE**: Kuat di alur transaksi (_transaction flow_), _state machine_ order, dan kepatuhan regulasi platform.
> - **WMI / CFA**: Kuat di algoritma pembentukan portofolio, optimasi risiko, dan analisis data finansial tingkat lanjut.
