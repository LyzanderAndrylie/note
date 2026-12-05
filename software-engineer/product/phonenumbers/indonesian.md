
## Indonesian Phone Number Formats

> Penomoran merupakan sumber daya terbatas yang pemakaiannya harus diatur dan dioptimalkan.
>
> Permen No. 14/2018 p.3

### International Telecommunication Union – Telecommunication Standardization Sector (ITU-T) E.164 Structure

![ITU-T E.164 number structure (Permen No. 14/2018 Gambar II.1)](attachments/itu_t_e164_structure.png)

- CC: Country Code (62 for Indonesia)
- NDC: National Destination Code
- SN: Subscriber Number

#### National Destination Code (NDC):

![NDC categories: geographic area codes and non-geographic access codes (Permen No. 14/2018 Gambar II.2)](attachments/ndc_categories.png)

### Format

#### Prefix

Prefixes are **not part of the phone number** and are not forwarded to inter-network or international network boundaries (Permen No. 14/2018, BAB II section B.7). They are dialed before the actual number for routing purposes only.

```
[International / SLI Prefix]    + [International Number = CC + NSN (max 15 digits)]
[National / SLJJ / ITKP Prefix] + [NSN (max 13 digits)]
```

##### International Prefix

- International prefix: `00`
- International carrier: the telecom operator that routes the call abroad (e.g., `001` for Indosat, `007` for Telkom)
- SLI (Sambungan Langsung Internasional) prefix: `00X` (X=1-9), identifying the international carrier.
  - Overflow format: `009X` (X=0-9) when initial codes are exhausted.
- This is listed here for completeness only.

> Note: With a proper phone number input field with the country code options, users won't need to type international or SLI prefixes manually. Eliminating a common source of formatting errors (e.g., users entering `0062`, `+062`, or `0021` instead of a valid number).

##### National Prefix

National Prefix: 0

> Note: With a proper phone number input field with the country code options, we don't need to imply national prefix 0 when user select country code +62.

##### SLJJ Prefix (Long-Distance)

- Long-distance carrier: the telecom operator that routes calls between different area codes within Indonesia (e.g., calling from Jakarta `021` to Surabaya `031`)
- SLJJ prefix: `01X` (X=1-9), identifying the long-distance carrier
  - Overflow format: `010XY` (X=0-9, Y≠0) when initial codes are exhausted
  - This format is shared with the ITKP prefix (see below)
- This is listed here for completeness only.

##### ITKP Prefix (Internet Telephony for Public)

- ITKP provider: a telecom operator licensed to provide voice calls over the internet (VoIP) for public use, essentially an early regulatory framework for VoIP services in Indonesia
- Single-stage ITKP prefix: `010XY` (X=0-9, Y=0-9), identifying the ITKP provider
- Two-stage ITKP does not use a prefix, instead it uses access code `170XY`
  - Unlike a prefix (dialed together with the destination number), an access code is dialed first to connect to the provider's system, then the destination number is dialed separately in a second step
- This is listed here for completeness only.

#### Fixed Line Number

##### Nomor Signifikan Nasional

###### Nomor Signifikan Nasional I (Standard)

NSN is **10 digits**: Area Code (2-3 digits) + Subscriber Number (8-7 digits)

![Fixed line NSN I format: (0)AB-DEFG-X1X2X3X4 or (0)ABC-DEF-X1X2X3X4](attachments/fixed_line_nsn_standard_format.png)

- AB or ABC = Area Code
- DEFG/DEF = Exchange Code (part of SN)
- X1-X4 = remaining Subscriber Number digits
- 3 digits reserved against the ITU-T max of 13

Maximum capacity per Area Code (D = 2-9 gives 8 options, every other digit 0-9 gives 10 options):

| Format             | Calculation   | Capacity   |
| ------------------ | ------------- | ---------- |
| `AB-DEFG-X1X2X3X4` | 8 × 10³ × 10⁴ | 80 million |
| `ABC-DEF-X1X2X3X4` | 8 × 10² × 10⁴ | 8 million  |

###### Nomor Signifikan Nasional II (Critical Areas)

For areas deemed critical (high demand), NSN is **11 digits**: Area Code (2-3 digits) + Subscriber Number (9-8 digits)

![Fixed line NSN II format for critical areas](attachments/fixed_line_nsn_critical_format.png)

- AB or ABC = Area Code
- DEFGH/DEFG = Exchange Code (part of SN)
- X1-X4 = remaining Subscriber Number digits
- 2 digits reserved against the ITU-T max of 13

Maximum capacity per Area Code (D = 2-9 gives 8 options, every other digit 0-9 gives 10 options):

| Format              | Calculation   | Capacity    |
| ------------------- | ------------- | ----------- |
| `AB-DEFGH-X1X2X3X4` | 8 × 10⁴ × 10⁴ | 800 million |
| `ABC-DEFG-X1X2X3X4` | 8 × 10³ × 10⁴ | 80 million  |

###### Area Code

![Map of the 7 area code numbering regions by digit A (Permen No. 14/2018 Gambar II.7)](attachments/area_code_numbering_regions_map.png)

- For Area Code allocation, Indonesia is divided into 7 numbering regions, each identified by the Area Code first digit A = 2, 3, 4, 5, 6, 7, or 9.
  - A = 1 and A = 8 are not used for Area Codes because they are already allocated for other purposes:
    - A = 1
      - `01X` / `010XY` are the SLJJ and ITKP carrier prefixes (see [Prefix](#prefix)).
    - A = 8
      - `08XY` is the non-geographic NDC range: mobile operator codes (cellular and mobile satellite)
      - Intelligent Network services (`0800`-`0809`, e.g. `0800` free call)
      - Packet data network access codes (`08611XY`, `08612XY`).
- Each numbering region (A) is divided into 10 sub-regions, identified by digits AB of the Area Code.
  - Each sub-region (AB) is further divided into 10 numbering areas, identified by digits ABC of the Area Code.
  - Exception: numbering areas that use a 2-digit Area Code (AB) are not subdivided further, e.g. `21` Jakarta, `22` Bandung, `24` Semarang, `31` Surabaya, `61` Medan.

<details>
<summary>Area Code with A = 2</summary>

Numbering region: Jakarta, Jawa Barat, Jawa Tengah, Yogyakarta (Permen No. 14/2018 Tabel II.2)

| Area Code | Area               |
| --------- | ------------------ |
| `21`      | Jakarta (2-digit)  |
| `22`      | Bandung (2-digit)  |
| `231`     | Cirebon            |
| `232`     | Kuningan           |
| `233`     | Majalengka         |
| `234`     | Indramayu          |
| `24`      | Semarang (2-digit) |
| `251`     | Bogor              |
| `252`     | Rangkasbitung      |
| `253`     | Pandeglang         |
| `254`     | Serang             |
| `260`     | Subang             |
| `261`     | Sumedang           |
| `262`     | Garut/Pameungpeuk  |
| `263`     | Cianjur            |
| `264`     | Purwakarta         |
| `265`     | Tasikmalaya        |
| `266`     | Sukabumi           |
| `267`     | Karawang           |
| `271`     | Solo               |
| `272`     | Klaten             |
| `273`     | Wonogiri           |
| `274`     | Yogyakarta         |
| `275`     | Purworejo          |
| `276`     | Boyolali           |
| `280`     | Majenang           |
| `281`     | Purwokerto         |
| `282`     | Cilacap            |
| `283`     | Tegal/Brebes       |
| `284`     | Pemalang           |
| `285`     | Pekalongan         |
| `286`     | Wonosobo           |
| `287`     | Kebumen            |
| `289`     | Bumiayu            |
| `291`     | Kudus              |
| `292`     | Purwodadi          |
| `293`     | Magelang           |
| `294`     | Kendal             |
| `295`     | Pati               |
| `296`     | Blora              |
| `297`     | Karimunjawa        |
| `298`     | Salatiga           |

</details>

<details>
<summary>Area Code with A = 3</summary>

Numbering region: Jawa Timur, Bali, NTB, NTT (Permen No. 14/2018 Tabel II.3)

| Area Code | Area                |
| --------- | ------------------- |
| `31`      | Surabaya (2-digit)  |
| `321`     | Mojokerto           |
| `322`     | Lamongan            |
| `323`     | Sampang             |
| `324`     | Pamekasan           |
| `325`     | Sangkapura          |
| `327`     | Pabean/Gayam        |
| `328`     | Sumenep             |
| `331`     | Jember              |
| `332`     | Bondowoso           |
| `333`     | Banyuwangi          |
| `334`     | Lumajang            |
| `335`     | Probolinggo         |
| `336`     | Tanggul             |
| `338`     | Situbondo           |
| `341`     | Malang              |
| `342`     | Blitar              |
| `343`     | Pasuruan            |
| `351`     | Madiun              |
| `352`     | Ponorogo            |
| `353`     | Bojonegoro          |
| `354`     | Kediri              |
| `355`     | Tulungagung         |
| `356`     | Tuban               |
| `357`     | Pacitan             |
| `358`     | Nganjuk             |
| `361`     | Denpasar            |
| `362`     | Singaraja/Pupuan    |
| `363`     | Amlapura            |
| `365`     | Negara              |
| `366`     | Klungkung           |
| `368`     | Baturiti            |
| `370`     | Mataram             |
| `371`     | Sumbawa Besar       |
| `372`     | Alas                |
| `373`     | Dompu               |
| `374`     | Bima                |
| `376`     | Selong              |
| `380`     | Kupang              |
| `381`     | Ende                |
| `382`     | Maumere             |
| `383`     | Larantuka           |
| `384`     | Bajawa              |
| `385`     | Ruteng              |
| `386`     | Kalabahi            |
| `387`     | Waingapu/Waikabubak |
| `388`     | Soe/Kefamananu      |
| `389`     | Atambua             |

</details>

<details>
<summary>Area Code with A = 4</summary>

Numbering region: Sulawesi (Permen No. 14/2018 Tabel II.4)

| Area Code | Area          |
| --------- | ------------- |
| `401`     | Kendari       |
| `402`     | Baubau        |
| `403`     | Raha          |
| `404`     | Wanci         |
| `405`     | Kolaka        |
| `406`     | Malamala      |
| `407`     | Waweheo       |
| `408`     | Unaaha        |
| `409`     | Bungku        |
| `410`     | Pangkep       |
| `411`     | Ujung Pandang |
| `413`     | Bantaeng      |
| `414`     | Benteng       |
| `415`     | Tanah Jampea  |
| `417`     | Malino        |
| `418`     | Takalar       |
| `419`     | Jeneponto     |
| `420`     | Enrekang      |
| `421`     | Parepare      |
| `422`     | Majene        |
| `423`     | Rantepao      |
| `426`     | Mamuju        |
| `427`     | Barru         |
| `428`     | Polewali      |
| `429`     | Karosa        |
| `430`     | Amurang       |
| `431`     | Manado        |
| `432`     | Tahuna        |
| `433`     | Beo           |
| `434`     | Kotamobagu    |
| `435`     | Gorontalo     |
| `438`     | Bitung        |
| `442`     | Kwandang      |
| `443`     | Marisa        |
| `444`     | Tilamuta      |
| `445`     | Paleleh, Buol |
| `450`     | Parigi        |
| `451`     | Palu          |
| `452`     | Poso          |
| `453`     | Toli-toli     |
| `454`     | Tinombo       |
| `455`     | Moutong       |
| `456`     | Pasangkayu    |
| `457`     | Donggala      |
| `458`     | Tentena       |
| `461`     | Luwuk         |
| `462`     | Banggai       |
| `463`     | Katupa        |
| `464`     | Ampana        |
| `465`     | Kolonedale    |
| `471`     | Palopo        |
| `472`     | Siwa          |
| `473`     | Masamba       |
| `474`     | Malili        |
| `475`     | Soroako       |
| `481`     | Watampone     |
| `482`     | Sinjai        |
| `484`     | Watansopeng   |
| `485`     | Sengkang      |

</details>

<details>
<summary>Area Code with A = 5</summary>

Numbering region: Kalimantan (Permen No. 14/2018 Tabel II.5)

| Area Code | Area                   |
| --------- | ---------------------- |
| `511`     | Banjarmasin/Marabahan  |
| `512`     | Pleihari               |
| `513`     | Kuala Kapuas           |
| `517`     | Kandangan              |
| `518`     | Kotabaru/Batu Licin    |
| `519`     | Muarateweh             |
| `522`     | Ampah                  |
| `525`     | Buntok                 |
| `526`     | Tanjung Tabalong       |
| `527`     | Amuntai                |
| `528`     | Purukcahu              |
| `531`     | Sampit                 |
| `532`     | Pangkalan Bun          |
| `533`     | Tumbang Samba          |
| `534`     | Ketapang               |
| `536`     | Palangkaraya           |
| `537`     | Kuala Kurun            |
| `538`     | Kuala Pembuang         |
| `539`     | Kuala Kuayan           |
| `541`     | Samarinda              |
| `542`     | Balikpapan             |
| `543`     | Tanah Grogot           |
| `544`     | Tiongohang             |
| `545`     | Longiram               |
| `546`     | Tabang                 |
| `547`     | Sangkulirang           |
| `548`     | Bontang                |
| `549`     | Sangata                |
| `551`     | Tarakan                |
| `552`     | Tanjung Selor          |
| `553`     | Malinau                |
| `554`     | Tanjungredep           |
| `555`     | Longnawang             |
| `556`     | Nunukan                |
| `561`     | Pontianak/Mempawah     |
| `562`     | Singkawang             |
| `563`     | Ngabang                |
| `564`     | Sanggau/Balai Karangan |
| `565`     | Sintang                |
| `567`     | Putussibau             |
| `568`     | Sambas/Nangapinoh      |
| `573`     | Sukadana               |
| `574`     | Nangatayap             |
| `575`     | Pd. Karimata           |
| `582`     | Semitau                |

</details>

<details>
<summary>Area Code with A = 6</summary>

Numbering region: Aceh, Sumatera Utara (Permen No. 14/2018 Tabel II.6)

| Area Code | Area              |
| --------- | ----------------- |
| `61`      | Medan (2-digit)   |
| `620`     | Pangk. Brandan    |
| `621`     | Tebingtinggi      |
| `622`     | Pg. Siantar       |
| `623`     | Kisaran           |
| `624`     | Rantau Prapat     |
| `625`     | Parapat           |
| `626`     | Pangururan        |
| `627`     | Sidikalang        |
| `628`     | Kabanjahe         |
| `629`     | Kutacane          |
| `630`     | Teluk Dalam       |
| `631`     | Sibolga           |
| `632`     | Balige            |
| `633`     | Tarutung          |
| `634`     | Pd. Sidempuan     |
| `635`     | Gunungtua         |
| `636`     | Panyabungan/Natal |
| `638`     | Barus             |
| `639`     | Gunung Sitoli     |
| `641`     | Langsa            |
| `642`     | Blangkejeren      |
| `643`     | Takengon          |
| `644`     | Bireun            |
| `645`     | Lhok Seumawe      |
| `646`     | Idi               |
| `650`     | Sinabang          |
| `651`     | Banda Aceh        |
| `652`     | Sabang            |
| `653`     | Sigli             |
| `654`     | Calang            |
| `655`     | Meulaboh          |
| `656`     | Tapaktuan         |
| `657`     | Bakongan          |
| `658`     | Singkil           |
| `659`     | Blang Pidie       |

</details>

<details>
<summary>Area Code with A = 7</summary>

Numbering region: Riau, Sumatera Barat, Jambi, Sumatera Selatan (Permen No. 14/2018 Tabel II.7)

| Area Code | Area                          |
| --------- | ----------------------------- |
| `702`     | Tebing Tinggi                 |
| `711`     | Palembang                     |
| `712`     | Kayu Agung                    |
| `713`     | Prabumulih                    |
| `714`     | Sekayu                        |
| `715`     | Belinyu                       |
| `716`     | Mentok                        |
| `717`     | Pangkal Pinang                |
| `718`     | Koba                          |
| `719`     | Tanjung Pandan                |
| `721`     | B. Lampung/Pringsewu          |
| `722`     | Kota Agung                    |
| `723`     | Blambangan Umpu               |
| `724`     | Kotabumi                      |
| `725`     | Metro/Bandar Jaya             |
| `726`     | Manggala                      |
| `727`     | Kalianda                      |
| `728`     | Krui, Liwa                    |
| `729`     | Pringsewu                     |
| `730`     | Pagaralam                     |
| `731`     | Lahat                         |
| `732`     | Curup                         |
| `733`     | Lubuk Linggau                 |
| `734`     | Muaraenim                     |
| `735`     | Baturaja                      |
| `736`     | Bengkulu                      |
| `737`     | Argamakmur                    |
| `738`     | Muara Aman                    |
| `739`     | Manna                         |
| `740`     | Mendara/Pangkalan Bulian      |
| `741`     | Jambi                         |
| `742`     | Kuala Tungkal                 |
| `743`     | Muarabulian                   |
| `744`     | Muaratebo                     |
| `745`     | Sarolangun                    |
| `746`     | Bangko                        |
| `747`     | Muarabungo                    |
| `748`     | Sungai Penuh                  |
| `751`     | Padang                        |
| `752`     | Bukittinggi                   |
| `753`     | Lubuk Sikaping                |
| `754`     | Sijunjung                     |
| `755`     | Solok                         |
| `756`     | Painan                        |
| `757`     | Balaisalasa                   |
| `758`     | Matobe                        |
| `759`     | Muara Siberut                 |
| `760`     | Teluk Kuantan                 |
| `761`     | Pekanbaru                     |
| `762`     | Bangkinang                    |
| `763`     | Selat Panjang                 |
| `764`     | Siak Sriindrapura             |
| `765`     | Dumai                         |
| `766`     | Bengkalis                     |
| `767`     | Bagan Siapiapi                |
| `768`     | Tembilahan                    |
| `769`     | Rengat                        |
| `770`     | Kawasan Khusus Batam - Bintan |
| `771`     | Tanjung Pinang                |
| `772`     | Tareumpa                      |
| `773`     | Ranai                         |
| `774`     | Natuna Selatan                |
| `775`     | P. Tembelan                   |
| `776`     | Dabosingkep                   |
| `777`     | Tanjungbalai Karimun          |
| `778`     | Sekupang (Batam)              |
| `779`     | Tanjung Batu                  |

</details>

<details>
<summary>Area Code with A = 9</summary>

Numbering region: Maluku, Papua (Permen No. 14/2018 Tabel II.8)

| Area Code | Area           |
| --------- | -------------- |
| `901`     | Timika         |
| `902`     | Agat           |
| `903`     | Enarotali      |
| `904`     | Semini         |
| `910`     | Bandaneira     |
| `911`     | Ambon          |
| `912`     | Piru           |
| `913`     | Namlea         |
| `914`     | Masohi         |
| `915`     | Bula           |
| `916`     | Tual           |
| `917`     | Dobo           |
| `918`     | Saumlaki       |
| `919`     | Tepa           |
| `921`     | Ternate/Soasiu |
| `922`     | Jailolo        |
| `923`     | Pitu (Morotai) |
| `924`     | Tobelo         |
| `925`     | Weda           |
| `926`     | Umera          |
| `927`     | Labuha         |
| `928`     | Laiwui         |
| `929`     | Sanana         |
| `931`     | Saparua        |
| `950`     | Babo           |
| `951`     | Sorong         |
| `952`     | Teminabuha     |
| `953`     | Kabare         |
| `955`     | Bintuni        |
| `956`     | Fak-Fak        |
| `957`     | Kaimana        |
| `958`     | Makbon         |
| `959`     | Seget          |
| `960`     | Tiom           |
| `962`     | Ilaga          |
| `963`     | Bokondini      |
| `964`     | Genyem         |
| `965`     | Senggi         |
| `966`     | Sarmi          |
| `967`     | Jayapura       |
| `969`     | Wamena         |
| `971`     | Merauke/Kimaan |
| `972`     | Okaba          |
| `974`     | Bade           |
| `975`     | Tanah Merah    |
| `977`     | Kamur          |
| `978`     | Waropko        |
| `979`     | Senggo         |
| `980`     | Ransiki        |
| `981`     | Biak           |
| `982`     | Waren          |
| `983`     | Serui          |
| `984`     | Nabire         |
| `986`     | Manokwari      |
| `987`     | Korido         |
| `988`     | Numfor         |
| `989`     | Windesi        |

</details>

##### Subscriber Number

###### Nomor Signifikan Nasional I

Subscriber Number is **8 digits** for areas with a 2-digit Area Code (AB), and **7 digits** for areas with a 3-digit Area Code (ABC).

![Fixed line Subscriber Number format, NSN I: DEF(G)-X1X2X3X4](attachments/subscriber_number_nsn_standard_format.png)

- D = first digit of the Subscriber Number, must be 2-9
  - D = 0 is not used, to avoid confusion with prefixes (see [Prefix](#prefix))
  - D = 1 is reserved for special numbers: emergency services, customer services, and public services (e.g. `112`, `1500XYZ`)

###### Nomor Signifikan Nasional II

For areas deemed critical, Subscriber Number is **9 digits** for areas with a 2-digit Area Code (AB), and **8 digits** for areas with a 3-digit Area Code (ABC).

![Fixed line Subscriber Number format, NSN II for critical areas](attachments/subscriber_number_nsn_critical_format.png)

- D = first digit of the Subscriber Number, must be 2-9
  - D = 0 is not used, to avoid confusion with prefixes (see [Prefix](#prefix))
  - D = 1 is reserved for special numbers (Nomor Khusus)

##### Caveat

- Within one numbering area, all Subscriber Numbers should have the same length. However, as a temporary measure to speed up expansion in that area, **mixed-length** Subscriber Numbers may be used (Permen No. 14/2018, BAB II section D.2.c).
  - This means the Area Code alone does not tell us the expected Subscriber Number length. Validation should not reject a number just because its length differs from the standard for its area (e.g. accept both 8 and 9 digits after a 2-digit Area Code, and both 7 and 8 digits after a 3-digit Area Code).
- New number blocks can be allocated at any time to new or existing telecom providers.
  - A block refers to one Exchange Code (DEF/DEFG/DEFGH), containing 10,000 numbers from the remaining `X1X2X3X4` digits (10⁴ = `0000`-`9999`).
- Subscriber Numbers no longer used by their owner must be reused for new subscribers, after a gap of at least 60 calendar days.
- For routing and charging, the exchange analyzes digits as follows:

  | Call type                                | Exchange analyzes         | Breakdown                                           |
  | ---------------------------------------- | ------------------------- | --------------------------------------------------- |
  | **Sambungan Langsung Jarak Jauh (SLJJ)** | Up to **7 digits** of NSN | Area Code (2-3 digits) + Exchange Code (3-5 digits) |
  | **Local**                                | Up to **5 digits** of SN  | Exchange Code only (3-5 digits)                     |

  | Format                         | Area Code | Exchange Code | Total |
  | ------------------------------ | --------- | ------------- | ----- |
  | `AB-DEFG-X1X2X3X4`             | 2         | 4             | 6     |
  | `ABC-DEF-X1X2X3X4`             | 3         | 3             | 6     |
  | `AB-DEFGH-X1X2X3X4` (critical) | 2         | 5             | 7     |
  | `ABC-DEFG-X1X2X3X4` (critical) | 3         | 4             | 7     |

  Note:
  - Sambungan Langsung Jarak Jauh (SLJJ): a long-distance call between two different area codes (e.g., Jakarta `021` to Surabaya `031`)
  - Local: A call within the same area code (e.g., both parties share `021`)
  - This means only the first 6-7 digits of the NSN (Area Code + Exchange Code) carry structure that can be validated: a known Area Code and D = 2-9.
    - The remaining 4 digits (X1X2X3X4) can be any of 0-9 and only count toward the total length.

#### Mobile Number

Mobile Subscriber ISDN Number (MSISDN) is the international number for a mobile (cellular) subscriber: Country Code (`62`) + NSN-Mobile, where NSN-Mobile = NDC + Subscriber Number.

![Mobile NSN format: ABC-X1X2X3X4…](attachments/mobile_nsn_format.png)

- ABC = NDC (3 digits), identifying the mobile operator
  - Mobile NDCs are allocated in the number group A = 8 (i.e. `8XY`, dialed nationally as `08XY`)
  - `08XY`: X ≠ 0, 6; Y = 0-9 (`080X` is for [Intelligent Network Service Number](#intelligent-network-service-number))
  - `086X`: X ≠ 1 (`0861` is for [Packet Data Network Access Code](#packet-data-network-access-code)) (Permen No. 14/2018 Tabel II.9)
  - Permen No. 7/2025 Pasal 8 further splits `08XY` by device type:
    - Consumer devices (mobile phones, handheld computers, tablets): `08XY`, X ≠ 0, 4, 6; Y = 0-9
    - Machine-to-Machine (M2M) and Internet of Things (IoT) devices: `084Y`, Y = 0-9
    - Consumer devices connected to M2M/IoT devices still use the consumer NDC format.
    - M2M/IoT devices using mobile numbers before Permen No. 7/2025 (11 April 2025) may keep them until inactive (Pasal 15), so older M2M/IoT numbers may still exist in consumer NDC ranges.
- X1 X2 X3 X4 … = Subscriber Number
- Only the NDC is regulated and allocated by the Directorate General.
- The Subscriber Number is managed by each operator, including its length and the purpose of each digit, as long as the NSN-Mobile stays within the maximum length (13 digits).

##### Known NDCs

The Directorate General assigns each NDC to a company by decree (SK Penetapan). Komdigi has published its register of these assignments as of December 2021 ([Komdigi 2021][ndc-komdigi]) and the list of numbering it revoked on 12 December 2023 ([Komdigi 2023][ndc-komdigi-revoked]). Neither maps NDCs to brands (e.g. XL vs AXIS under XLSmart, or IM3 vs Tri under IOH), so the brand mapping comes from operator pages, the press, Wikipedia and libphonenumber's carrier data.

- **41 NDCs are in commercial use**, all within the consumer mobile range `08XY` (X ≠ 0, 4, 6).
  - 34 of them are in the Komdigi 2021 register.
  - 7 are not: `0832`, `0833` (AXIS), `0879` (XL) and `0883`-`0886` (Smartfren).
    - Only press lists, Wikipedia and libphonenumber's carrier data list them.
    - AXIS's own page omits `0832` and `0833`, and no XL or Smartfren page listing NDCs was found.
    - The register is incomplete (`0811`, `0855` and `0856` have no SK on record), so their absence alone does not mean they are unallocated, but no source shows numbers in these blocks being issued today.
    - **Open decision:** keep accepting these 7 NDCs until internal data shows otherwise. To decide, count existing OTP-verified phone numbers by NDC. Any number in a block means the block is live and must stay accepted. Zero numbers across a large user base supports rejecting it. Validation applies to new input only, so wrongly rejecting a real number costs more than accepting an unused block.
  - Register status values: `Aktif` (active), `Evaluasi` (under evaluation, e.g. `0878`), `Masalah Administrasi` (administrative issue, no SK on record).
    - The register does not define these values.
    - For context, operators must report their numbering use to the Directorate General once a year, and the Directorate General evaluates that use (Permen No. 14/2018 Bab II H, p.66).
- **The remaining 29 NDCs in the consumer range have no active consumer service:**
  - `0825` and `0829`: assigned to PT Bakrie Telecom Tbk in 2011-2012 and revoked on 12 December 2023.
    - Bakrie Telecom's cellular operating licence was never issued ("Izin Penyelenggaraan Seluler tidak diterbitkan", noted on its PLMNID and SPC entries in the 2021 register).
  - `0827` and `0828`: formerly Ceria / Net1 (PT Sampoerna Telekomunikasi Indonesia).
    - Net1's 450 MHz frequency licence was revoked in November 2021, and `0828` was revoked on 12 December 2023. `0827` is in neither Komdigi document.
  - `0820`, `0824`, `0826`: analog AMPS codes in 2001 ([ITU-T 2001][ndc-itu]), not in the 2021 register. Other 2001 AMPS codes were reassigned later, e.g. `0821`-`0823` to Telkomsel in 2010.
  - `0870`: "Special Service for Indosat" in 2001 ([ITU-T 2001][ndc-itu]), not in the 2021 register.
  - `0810`, `0830`, `0834`-`0837`, `0839`, `0850`, `0854`, `0871`-`0876`, `0880`, `0890`-`0894`: not in the 2021 register or the 2023 revocation list.
- **`084Y` (0840-0849)** is reserved exclusively for Machine-to-Machine (M2M) and Internet of Things (IoT) devices under Permenkomdigi No. 7/2025 Pasal 8. No consumer mobile devices may be assigned `084Y`.
  - An operator's first `084Y` NDC request is exempt from the rules for additional NDCs (Pasal 8(5)), i.e. from the 33% rule below.
  - No `084Y` assignment to an operator has been published yet.
- XL, AXIS and Smartfren belong to XLSmart (merger completed 16 April 2025), and IM3 and Tri to Indosat Ooredoo Hutchison. Each brand retains its dedicated NDCs.

<details>
<summary>NDCs in use</summary>

| NDC    | Provider  | Operator                  | Komdigi 2021 register                                                               | Sources                                                                                                                                  | Notes                                                                                                |
| ------ | --------- | ------------------------- | ----------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `0811` | Telkomsel | Telkomsel                 | PT Telekomunikasi Selular, no SK on record, Masalah Administrasi                    | [Telkomsel][ndc-telkomsel], [detik][ndc-detik], [Fastpay][ndc-fastpay], [Wikipedia][ndc-wikipedia], [libphonenumber][ndc-libphonenumber] | -                                                                                                    |
| `0812` | Telkomsel | Telkomsel                 | PT Telekomunikasi Selular, SK 235/DITEL/BTS/VIII/97 (18 Aug 1997), Aktif            | [Telkomsel][ndc-telkomsel], [detik][ndc-detik], [Fastpay][ndc-fastpay], [Wikipedia][ndc-wikipedia], [libphonenumber][ndc-libphonenumber] | -                                                                                                    |
| `0813` | Telkomsel | Telkomsel                 | PT Telekomunikasi Selular, SK 235/DITEL/BTS/VIII/97 (18 Aug 1997), Aktif            | [Telkomsel][ndc-telkomsel], [detik][ndc-detik], [Fastpay][ndc-fastpay], [Wikipedia][ndc-wikipedia], [libphonenumber][ndc-libphonenumber] | -                                                                                                    |
| `0814` | IM3       | Indosat Ooredoo Hutchison | PT Indosat Tbk, SK 1813/M.Kominfo/PI.02.03/12/2018 (31 Dec 2018), Aktif             | [detik][ndc-detik], [Fastpay][ndc-fastpay], [Wikipedia][ndc-wikipedia], [libphonenumber][ndc-libphonenumber]                             | -                                                                                                    |
| `0815` | IM3       | Indosat Ooredoo Hutchison | PT Indosat Tbk, SK 1813/M.Kominfo/PI.02.03/12/2018 (31 Dec 2018), Aktif             | [detik][ndc-detik], [Fastpay][ndc-fastpay], [Wikipedia][ndc-wikipedia], [libphonenumber][ndc-libphonenumber]                             | -                                                                                                    |
| `0816` | IM3       | Indosat Ooredoo Hutchison | PT Indosat Tbk, SK 1813/M.Kominfo/PI.02.03/12/2018 (31 Dec 2018), Aktif             | [detik][ndc-detik], [Fastpay][ndc-fastpay], [Wikipedia][ndc-wikipedia], [libphonenumber][ndc-libphonenumber]                             | -                                                                                                    |
| `0817` | XL        | XLSmart                   | PT XL Axiata Tbk, SK 1814/M.Kominfo/PI.02.03/12/2018 (31 Dec 2018), Aktif           | [detik][ndc-detik], [Fastpay][ndc-fastpay], [Wikipedia][ndc-wikipedia], [libphonenumber][ndc-libphonenumber]                             | -                                                                                                    |
| `0818` | XL        | XLSmart                   | PT XL Axiata Tbk, SK 1814/M.Kominfo/PI.02.03/12/2018 (31 Dec 2018), Aktif           | [detik][ndc-detik], [Fastpay][ndc-fastpay], [Wikipedia][ndc-wikipedia], [libphonenumber][ndc-libphonenumber]                             | -                                                                                                    |
| `0819` | XL        | XLSmart                   | PT XL Axiata Tbk, SK 1814/M.Kominfo/PI.02.03/12/2018 (31 Dec 2018), Aktif           | [detik][ndc-detik], [Fastpay][ndc-fastpay], [Wikipedia][ndc-wikipedia], [libphonenumber][ndc-libphonenumber]                             | -                                                                                                    |
| `0821` | Telkomsel | Telkomsel                 | PT Telekomunikasi Selular, SK 1062/DJPT.3/Kominfo/4/2010 (16 Apr 2010), Aktif       | [Telkomsel][ndc-telkomsel], [detik][ndc-detik], [Fastpay][ndc-fastpay], [Wikipedia][ndc-wikipedia], [libphonenumber][ndc-libphonenumber] | -                                                                                                    |
| `0822` | Telkomsel | Telkomsel                 | PT Telekomunikasi Selular, SK 1062/DJPT.3/Kominfo/4/2010 (16 Apr 2010), Aktif       | [Telkomsel][ndc-telkomsel], [detik][ndc-detik], [Fastpay][ndc-fastpay], [Wikipedia][ndc-wikipedia], [libphonenumber][ndc-libphonenumber] | -                                                                                                    |
| `0823` | Telkomsel | Telkomsel                 | PT Telekomunikasi Selular, SK 1062/DJPT.3/Kominfo/4/2010 (16 Apr 2010), Aktif       | [Telkomsel][ndc-telkomsel], [detik][ndc-detik], [Fastpay][ndc-fastpay], [Wikipedia][ndc-wikipedia], [libphonenumber][ndc-libphonenumber] | -                                                                                                    |
| `0831` | AXIS      | XLSmart                   | PT XL Axiata Tbk, SK 1814/M.Kominfo/PI.02.03/12/2018 (31 Dec 2018), Aktif           | [AXIS][ndc-axis], [Fastpay][ndc-fastpay], [Wikipedia][ndc-wikipedia], [libphonenumber][ndc-libphonenumber]                               | -                                                                                                    |
| `0832` | AXIS      | XLSmart                   | Not listed                                                                          | [Fastpay][ndc-fastpay], [Wikipedia][ndc-wikipedia], [libphonenumber][ndc-libphonenumber]                                                 | Not on AXIS's own page                                                                               |
| `0833` | AXIS      | XLSmart                   | Not listed                                                                          | [Fastpay][ndc-fastpay], [Wikipedia][ndc-wikipedia], [libphonenumber][ndc-libphonenumber]                                                 | Not on AXIS's own page                                                                               |
| `0838` | AXIS      | XLSmart                   | PT XL Axiata Tbk, SK 1814/M.Kominfo/PI.02.03/12/2018 (31 Dec 2018), Aktif           | [AXIS][ndc-axis], [Fastpay][ndc-fastpay], [Wikipedia][ndc-wikipedia], [libphonenumber][ndc-libphonenumber]                               | -                                                                                                    |
| `0851` | Telkomsel | Telkomsel                 | PT Telekomunikasi Selular, SK 694/KOMINFO/DJPPI/PI.02.03/6/2013 (9 Jun 2013), Aktif | [Telkomsel][ndc-telkomsel], [detik][ndc-detik], [Fastpay][ndc-fastpay], [Wikipedia][ndc-wikipedia], [libphonenumber][ndc-libphonenumber] | -                                                                                                    |
| `0852` | Telkomsel | Telkomsel                 | PT Telekomunikasi Selular, SK 494/Dittel/KST/XII/2000 (22 Dec 2000), Aktif          | [Telkomsel][ndc-telkomsel], [detik][ndc-detik], [Fastpay][ndc-fastpay], [Wikipedia][ndc-wikipedia], [libphonenumber][ndc-libphonenumber] | -                                                                                                    |
| `0853` | Telkomsel | Telkomsel                 | PT Telekomunikasi Selular, SK 494/Dittel/KST/XII/2000 (22 Dec 2000), Aktif          | [Telkomsel][ndc-telkomsel], [detik][ndc-detik], [Fastpay][ndc-fastpay], [Wikipedia][ndc-wikipedia], [libphonenumber][ndc-libphonenumber] | -                                                                                                    |
| `0855` | IM3       | Indosat Ooredoo Hutchison | PT Indosat Tbk, no SK on record, Masalah Administrasi                               | [detik][ndc-detik], [Fastpay][ndc-fastpay], [Wikipedia][ndc-wikipedia], [libphonenumber][ndc-libphonenumber]                             | -                                                                                                    |
| `0856` | IM3       | Indosat Ooredoo Hutchison | PT Indosat Tbk, no SK on record, Masalah Administrasi                               | [detik][ndc-detik], [Fastpay][ndc-fastpay], [Wikipedia][ndc-wikipedia], [libphonenumber][ndc-libphonenumber]                             | -                                                                                                    |
| `0857` | IM3       | Indosat Ooredoo Hutchison | PT Indosat Tbk, SK 023/Dittel/Yan/I/2004 (29 Jan 2004), Aktif                       | [detik][ndc-detik], [Fastpay][ndc-fastpay], [Wikipedia][ndc-wikipedia], [libphonenumber][ndc-libphonenumber]                             | -                                                                                                    |
| `0858` | IM3       | Indosat Ooredoo Hutchison | PT Indosat Tbk, SK 023/Dittel/Yan/I/2004 (29 Jan 2004), Aktif                       | [detik][ndc-detik], [Fastpay][ndc-fastpay], [Wikipedia][ndc-wikipedia], [libphonenumber][ndc-libphonenumber]                             | -                                                                                                    |
| `0859` | XL        | XLSmart                   | PT XL Axiata Tbk, SK 223/DJPPI/Kominfo/4/2011 (21 Apr 2011), Aktif                  | [detik][ndc-detik], [Fastpay][ndc-fastpay], [Wikipedia][ndc-wikipedia], [libphonenumber][ndc-libphonenumber]                             | [AXIS][ndc-axis] lists it as an AXIS NDC                                                             |
| `0877` | XL        | XLSmart                   | PT XL Axiata Tbk, SK 1814/M.Kominfo/PI.02.03/12/2018 (31 Dec 2018), Aktif           | [detik][ndc-detik], [Fastpay][ndc-fastpay], [Wikipedia][ndc-wikipedia], [libphonenumber][ndc-libphonenumber]                             | -                                                                                                    |
| `0878` | XL        | XLSmart                   | PT XL Axiata Tbk, SK 1814/M.Kominfo/PI.02.03/12/2018 (31 Dec 2018), Evaluasi        | [detik][ndc-detik], [Fastpay][ndc-fastpay], [Wikipedia][ndc-wikipedia], [libphonenumber][ndc-libphonenumber]                             | -                                                                                                    |
| `0879` | XL        | XLSmart                   | Not listed                                                                          | [Wikipedia ID][ndc-id-wikipedia], [libphonenumber][ndc-libphonenumber], [terai.id][ndc-terai]                                            | Indonesian Wikipedia: XL Prabayar, formerly Jimat. Not listed by detik, Fastpay or English Wikipedia |
| `0881` | Smartfren | XLSmart                   | PT Smart Telecom, SK 1538/DJPT.3/Kominfo/8/2008 (5 Aug 2008), Aktif                 | [detik][ndc-detik], [Fastpay][ndc-fastpay], [Wikipedia][ndc-wikipedia], [libphonenumber][ndc-libphonenumber]                             | -                                                                                                    |
| `0882` | Smartfren | XLSmart                   | PT Smart Telecom, SK 1538/DJPT.3/Kominfo/8/2008 (5 Aug 2008), Aktif                 | [detik][ndc-detik], [Fastpay][ndc-fastpay], [Wikipedia][ndc-wikipedia], [libphonenumber][ndc-libphonenumber]                             | -                                                                                                    |
| `0883` | Smartfren | XLSmart                   | Not listed                                                                          | [detik][ndc-detik], [Fastpay][ndc-fastpay], [Wikipedia][ndc-wikipedia], [libphonenumber][ndc-libphonenumber]                             | -                                                                                                    |
| `0884` | Smartfren | XLSmart                   | Not listed                                                                          | [detik][ndc-detik], [Fastpay][ndc-fastpay], [Wikipedia][ndc-wikipedia]                                                                   | Not in libphonenumber's carrier data                                                                 |
| `0885` | Smartfren | XLSmart                   | Not listed                                                                          | [detik][ndc-detik], [Fastpay][ndc-fastpay], [Wikipedia][ndc-wikipedia]                                                                   | Not in libphonenumber's carrier data                                                                 |
| `0886` | Smartfren | XLSmart                   | Not listed                                                                          | [detik][ndc-detik], [Fastpay][ndc-fastpay], [Wikipedia][ndc-wikipedia]                                                                   | Not in libphonenumber's carrier data                                                                 |
| `0887` | Smartfren | XLSmart                   | PT Smartfren Telecom Tbk, SK 1817/M.Kominfo/PI.02.03/12/2018 (31 Dec 2018), Aktif   | [detik][ndc-detik], [Fastpay][ndc-fastpay], [Wikipedia][ndc-wikipedia], [libphonenumber][ndc-libphonenumber]                             | -                                                                                                    |
| `0888` | Smartfren | XLSmart                   | PT Smartfren Telecom Tbk, SK 1817/M.Kominfo/PI.02.03/12/2018 (31 Dec 2018), Aktif   | [detik][ndc-detik], [Fastpay][ndc-fastpay], [Wikipedia][ndc-wikipedia], [libphonenumber][ndc-libphonenumber]                             | -                                                                                                    |
| `0889` | Smartfren | XLSmart                   | PT Smartfren Telecom Tbk, SK 1817/M.Kominfo/PI.02.03/12/2018 (31 Dec 2018), Aktif   | [detik][ndc-detik], [Fastpay][ndc-fastpay], [Wikipedia][ndc-wikipedia], [libphonenumber][ndc-libphonenumber]                             | -                                                                                                    |
| `0895` | Tri       | Indosat Ooredoo Hutchison | PT Hutchison 3 Indonesia, SK 1809/M.Kominfo/PI.02.03/12/2018 (31 Dec 2018), Aktif   | [detik][ndc-detik], [Fastpay][ndc-fastpay], [Wikipedia][ndc-wikipedia], [libphonenumber][ndc-libphonenumber]                             | -                                                                                                    |
| `0896` | Tri       | Indosat Ooredoo Hutchison | PT Hutchison 3 Indonesia, SK 1809/M.Kominfo/PI.02.03/12/2018 (31 Dec 2018), Aktif   | [detik][ndc-detik], [Fastpay][ndc-fastpay], [Wikipedia][ndc-wikipedia], [libphonenumber][ndc-libphonenumber]                             | -                                                                                                    |
| `0897` | Tri       | Indosat Ooredoo Hutchison | PT Hutchison 3 Indonesia, SK 1809/M.Kominfo/PI.02.03/12/2018 (31 Dec 2018), Aktif   | [detik][ndc-detik], [Fastpay][ndc-fastpay], [Wikipedia][ndc-wikipedia], [libphonenumber][ndc-libphonenumber]                             | -                                                                                                    |
| `0898` | Tri       | Indosat Ooredoo Hutchison | PT Hutchison 3 Indonesia, SK 1809/M.Kominfo/PI.02.03/12/2018 (31 Dec 2018), Aktif   | [detik][ndc-detik], [Fastpay][ndc-fastpay], [Wikipedia][ndc-wikipedia], [libphonenumber][ndc-libphonenumber]                             | -                                                                                                    |
| `0899` | Tri       | Indosat Ooredoo Hutchison | PT Hutchison 3 Indonesia, SK 1809/M.Kominfo/PI.02.03/12/2018 (31 Dec 2018), Aktif   | [detik][ndc-detik], [Fastpay][ndc-fastpay], [Wikipedia][ndc-wikipedia], [libphonenumber][ndc-libphonenumber]                             | -                                                                                                    |

</details>

<details>
<summary>NDCs no longer in service</summary>

| NDC    | Provider                 | Operator                                                           | Status                                                                                                                                                                                                                               | Sources                                                                                                                                                                    |
| ------ | ------------------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `0820` | Analog AMPS              | Not named in source                                                | AMPS code in 2001. Not in the 2021 register.                                                                                                                                                                                         | [ITU-T 2001][ndc-itu]                                                                                                                                                      |
| `0824` | Analog AMPS (Sulawesi)   | Not named in source                                                | AMPS code for Sulawesi in 2001. Not in the 2021 register.                                                                                                                                                                            | [ITU-T 2001][ndc-itu]                                                                                                                                                      |
| `0825` | Bakrie Telecom           | PT Bakrie Telecom Tbk                                              | AMPS code for Kalimantan in 2001. Assigned to Bakrie Telecom by SK 69/DJPPI/Kominfo/02/2012 (6 Feb 2012), `Evaluasi` in 2021. Revoked on 12 Dec 2023 (201/TEL.05.06/2023).                                                           | [ITU-T 2001][ndc-itu], [Komdigi 2021][ndc-komdigi], [Komdigi 2023][ndc-komdigi-revoked], [Wikipedia ID][ndc-id-wikipedia]                                                  |
| `0826` | Analog AMPS (Medan)      | Not named in source                                                | AMPS code for Medan in 2001. Not in the 2021 register.                                                                                                                                                                               | [ITU-T 2001][ndc-itu]                                                                                                                                                      |
| `0827` | Ceria, later Net1        | PT Sampoerna Telekomunikasi Indonesia, later PT Net Satu Indonesia | AMPS code for Medan in 2001. Wikipedia lists it for Sampoerna / Net1, but it is in neither Komdigi document. Net1's 450 MHz frequency licence was revoked on 30 Nov 2021 (KepMen Kominfo 517/2021).                                  | [ITU-T 2001][ndc-itu], [Wikipedia][ndc-wikipedia], [Wikipedia ID][ndc-id-wikipedia], [detik 2021][ndc-net1]                                                                |
| `0828` | Ceria, later Net1        | PT Sampoerna Telekomunikasi Indonesia, later PT Net Satu Indonesia | NMT code in 2001. Assigned to Sampoerna by SK 1818/M.Kominfo/PI.02.03/12/2018 (31 Dec 2018). Net1's 450 MHz frequency licence was revoked on 30 Nov 2021 (KepMen Kominfo 517/2021), and the NDC on 12 Dec 2023 (203/TEL.05.06/2023). | [ITU-T 2001][ndc-itu], [Komdigi 2021][ndc-komdigi], [Komdigi 2023][ndc-komdigi-revoked], [Wikipedia][ndc-wikipedia], [Majalah ICT][ndc-majalahict], [detik 2021][ndc-net1] |
| `0829` | Bakrie Telecom           | PT Bakrie Telecom Tbk                                              | AMPS code for Irian in 2001. Assigned to Bakrie Telecom by SK 850/DJPPI/Kominfo/12/2011 (27 Dec 2011), `Evaluasi` in 2021. Revoked on 12 Dec 2023 (202/TEL.05.06/2023).                                                              | [ITU-T 2001][ndc-itu], [Komdigi 2021][ndc-komdigi], [Komdigi 2023][ndc-komdigi-revoked], [Wikipedia ID][ndc-id-wikipedia]                                                  |
| `0868` | BYRU / PASTI (satellite) | PT Pasifik Satelit Nusantara                                       | Still registered to PSN in 2021, with no SK on record (`Masalah Administrasi`), and not in the 2023 revocation list. BYRU ran on ACeS' Garuda 1 satellite. ACeS ceased operation in 2014, and Garuda 1 was retired in mid-2015.      | [Komdigi 2021][ndc-komdigi], [Wikipedia ID][ndc-id-wikipedia], [Majalah ICT][ndc-majalahict], [RCR Wireless][ndc-byru], [ACeS][ndc-aces], [Garuda 1][ndc-garuda1]          |
| `0870` | Special service          | Indosat                                                            | "Special Service for Indosat" in 2001. Not in the 2021 register.                                                                                                                                                                     | [ITU-T 2001][ndc-itu]                                                                                                                                                      |

</details>

Sources (checked 10 October 2026):

- [Komdigi 2021][ndc-komdigi]: Komdigi, _Data Pengguna Penomoran Telekomunikasi per Desember 2021_ (xlsx), published on Komdigi's Satu Data portal ([dataset page][ndc-komdigi-dataset]). The `NDC` sheet lists 38 NDCs with the company, SK Penetapan, date and status. It is the newest numbering register on the portal.
- [Komdigi 2023][ndc-komdigi-revoked]: Komdigi, _Daftar Pencabutan Penomoran Telekomunikasi_ (PDF, January 2024). Numbering revoked on 12 December 2023, including NDCs `0825`, `0829` (Bakrie Telecom) and `0828` (Sampoerna).
- [ITU-T 2001][ndc-itu]: Postel's national numbering plan as notified to ITU-T on 21 September 2001. Gives the service type and region of each code, but no operator names.
- [Wikipedia ID][ndc-id-wikipedia]: Wikipedia bahasa Indonesia, _Nomor telepon di Indonesia_. Lists `0879` as XL Prabayar (formerly Jimat), and the former holders of `0825`, `0827`-`0829` and `0868`.
- [Telkomsel][ndc-telkomsel]: Telkomsel's own page on its NDCs.
- [AXIS][ndc-axis]: AXIS's own page (7 June 2023). Lists only `0831`, `0838` and `0859`.
- [detik][ndc-detik]: detikInet, 15 April 2025. Does not list AXIS or `0879`.
- [Fastpay][ndc-fastpay]: Fastpay blog, 25 May 2026. Does not list `0879`.
- [Wikipedia][ndc-wikipedia]: Telephone numbers in Indonesia. Does not list `0879`.
- [libphonenumber][ndc-libphonenumber]: Google libphonenumber carrier data (`resources/carrier/en/62.txt`). Has listed `0879` as XL since its first version in 2013. Does not list `0884`-`0886`.
- [terai.id][ndc-terai]: cited for `0879` only. Its AXIS row misprints `0831` as `0813`.
- [Majalah ICT][ndc-majalahict]: lists `0828` (Ceria) and `08681` (BYRU).
- [detik 2021][ndc-net1]: detikInet, 1 December 2021. Kominfo revokes Net1's frequency licence.
- [RCR Wireless][ndc-byru]: 2 October 2000. ACeS launches its satellite service under the BYRU brand.
- [ACeS][ndc-aces], [Garuda 1][ndc-garuda1]: Wikipedia.

[ndc-komdigi-dataset]: https://data.komdigi.go.id/opendata/dataset/data-pengguna-penomoran-telekomunikasi-per-tahun-2021
[ndc-komdigi]: https://data.komdigi.go.id/warehouse/dataset/8d487acf-c22a-4a79-ad49-8cf356e16a37/resource/9c7c3d80-0518-4dc2-9632-d024fbcf8698/download/data-pengguna-penomoran-telekomunikasi-per-desember-2021-1.xlsx
[ndc-komdigi-revoked]: https://web.komdigi.go.id/resource/ZHJ1cGFsL0tvbWluZm8gUFBJIExhbXBpcmFuIFBFTkNBQlVUQU4gUEVOT01PUkFOLnBkZg==
[ndc-itu]: https://www.itu.int/oth/T0202000064/en
[ndc-id-wikipedia]: https://id.wikipedia.org/wiki/Nomor_telepon_di_Indonesia
[ndc-telkomsel]: https://www.telkomsel.com/jelajah/jelajah-lifestyle/ketahui-perbedaan-kode-area-telkomsel-di-nomor-hp-yuk
[ndc-axis]: https://www.axis.co.id/blog/mengenal-kode-prefix-axis-keuntungan-dan-cara-pembeliannya
[ndc-detik]: https://inet.detik.com/telecommunication/d-7869224/daftar-nama-provider-dan-kode-nomornya-di-indonesia
[ndc-fastpay]: https://www.fastpay.co.id/blog/cari-tahu-nama-operator-dari-prefix-nomor-kartu.html
[ndc-wikipedia]: https://en.wikipedia.org/wiki/Telephone_numbers_in_Indonesia
[ndc-libphonenumber]: https://github.com/google/libphonenumber/blob/master/resources/carrier/en/62.txt
[ndc-terai]: https://terai.id/0878-kartu-apa/
[ndc-majalahict]: https://www.majalahict.com/inilah-arti-nomor-telepon-di-indonesia/
[ndc-net1]: https://inet.detik.com/telecommunication/d-5835820/kominfo-resmi-cabut-izin-frekuensi-net1-indonesia
[ndc-byru]: https://rcrwireless.com/?p=41609
[ndc-aces]: https://en.wikipedia.org/wiki/ACeS
[ndc-garuda1]: https://en.wikipedia.org/wiki/Garuda_1

##### Caveat

- New NDCs can be allocated at any time to new or existing operators.
  - An existing operator gets an additional NDC only once at least 33% of the capacity of its allocated NDCs is active (Permen No. 14/2018 Bab II, "Pengalokasian NDC", p.32).
- Allocated NDCs can also be revoked: the Directorate General may revoke numbering that is unused for 6 consecutive months (Permen No. 14/2018 Bab II H, p.66). Komdigi revoked `0825`, `0828` and `0829` on 12 December 2023 ([Komdigi 2023][ndc-komdigi-revoked]).
- Subscriber Numbers no longer used by their owner must be reused for new subscribers, after a gap of at least 60 calendar days.

#### Satellite Number

- Mobile satellite networks use the same numbering structure as [Mobile Number](#mobile-number): NDC + Subscriber Number.
- Only the NDC is allocated by the Directorate General.
- The Subscriber Number is managed by each operator.
- Possible as Company Number?
  - Yes, but rare, e.g. companies in remote areas without cellular coverage (mining sites, plantations, offshore). It is structurally the same as a mobile number, so no special handling is needed.

#### Intelligent Network Service Number

Intelligent Network (IN) Service Number (Nomor Nasional Pelayanan) has a format similar to NSN: 3-digit Service Access Code + 7-digit Subscriber Number. The Subscriber Number can be extended as needed up to the ITU-T E.164 maximum.

![Intelligent Network service number format: ABC-D(E)-X1X2X3…](attachments/in_service_number_format.png)

- ABC = Service Access Code (Kode Akses Pelayanan)
  - Allocated in the number group A = 8, one code per service type, shared by all operators offering that service.
- D (or DE) = Operator Code, identifying the operator, part of the Subscriber Number
  - Allocated by the Directorate General. DE (2 digits) is used when operators exceed the available 1-digit codes.
- X1 X2 X3 … = remaining Subscriber Number digits, managed by each operator

| Service Access Code | Service        | Description                                                                      | Possible as Company Number?                                                                    |
| ------------------- | -------------- | -------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `800`               | Free Call      | Free for the caller; the called number pays                                      | Yes, toll-free customer hotline (e.g. Honda Customer Care `0800-1446632`, AQUA `0800-1588888`) |
| `804`               | Split Charging | Caller pays the local rate; the called number pays any long-distance (SLJJ) rate | Yes, nationwide single number (e.g. Garuda Indonesia call center `0804-1-807-807`)             |
| `806`               | Vote Call      | Paid call for voting/polling, charged per call                                   | No, used for TV/radio voting campaigns                                                         |
| `807`               | Uni Call       | Paid call routed to the receiver's location nearest to the caller                | Yes, multi-branch business routing to the nearest branch                                       |
| `808`               | Calling Card   | Access to calling card services                                                  | No, telecom calling card access                                                                |
| `809`               | Premium Call   | Paid call at a higher-than-normal rate                                           | No, paid content/entertainment lines                                                           |
| `801`-`803`, `805`  | -              | Not yet allocated                                                                | No                                                                                             |

#### Special Number

Special Numbers (Nomor Khusus) are shortened numbers that start with `1` (the reserved D = 1 range), dialed directly like a local call without a prefix. They cannot be dialed through SLJJ.

| Category                                | Format                            | Assigned to                                                | Notes                                                                                                              |
| --------------------------------------- | --------------------------------- | ---------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| Emergency Services (Pelayanan Darurat)  | `110`, `112`, `113`, `115`, `119` | National, same number on all networks                      | `110` Police, `112` National Emergency, `113` Fire Department, `115` Basarnas (Search and Rescue), `119` Ambulance |
| Customer Services (Pelayanan Pelanggan) | `1XY`, `199XY`                    | Fixed-line and mobile operators                            | e.g. Telkomsel customer service `188`                                                                              |
| Public Services (Pelayanan Umum)        | `1XY`, `199XY`                    | Government institutions and state-owned enterprises (BUMN) | e.g. PLN call center `123`                                                                                         |

- `1XY`: X ≠ 1, Y = 1-9 (for X = 9, Y ≠ 9); `199XY`: X, Y = 0-9.
- Possible as Company Number?
  - No. Special Numbers are not subscriber numbers: they have no Area Code/NDC, cannot be written in `+62` international format, and are not reachable from outside the network.

#### Call Center Access Code

Access codes (Kode Akses) for call center services (Jasa Nilai Tambah Teleponi Pusat Layanan Informasi), assigned to call center service providers. Like Special Numbers, they start with `1` and are dialed without a prefix.

| Format    | Notes               | Example                                |
| --------- | ------------------- | -------------------------------------- |
| `140XY`   | X, Y = 0-9          | Mandiri Call `14000`, BRI Call `14017` |
| `150XYZ`  | X = 1-9, Y, Z = 0-9 | -                                      |
| `1500XYZ` | X, Y, Z = 0-9       | Halo BCA `1500888`, BRI Call `1500017` |

- Possible as Company Number?
  - Companies commonly publish these as their hotline (e.g. `1500XYZ`), but they are access codes, not subscriber numbers: no Area Code/NDC and cannot be written in `+62` international format.

#### Calling Card Access Code

Access codes (Kode Akses) for calling card services (Jasa Nilai Tambah Teleponi Kartu Panggil), assigned to calling card service providers. Dialed without a prefix.

| Format  | Notes      | Example |
| ------- | ---------- | ------- |
| `120XY` | X, Y = 0-9 | -       |

- In use: Telkom Wholesale offers the `120XY` range to licensed calling card providers through its [SIP Trunking Calling Card (120XY)](https://mycarrier.telkom.co.id/id/products/sip-trunking-calling-card-120xy) product. No specific provider code is published.
- Possible as Company Number?
  - No. A calling card access code connects the caller to the calling card provider's platform (the caller then enters a card/PIN number and the destination number to make a prepaid call). It is a gateway for making outgoing calls, not a number that reaches a company.

#### SMS Public Service Access Code

Short Message Service (SMS) access codes for public services (Kode Akses Pesan Singkat Layanan Masyarakat), assigned by the Directorate General to government institutions, state-owned enterprises (BUMN), fixed-line operators, and mobile operators.

| Format | Notes                  | Example                                                                                    |
| ------ | ---------------------- | ------------------------------------------------------------------------------------------ |
| `ABCD` | A = 1-9, B, C, D = 0-9 | SP4N-LAPOR! public complaints `1708`, prepaid SIM card registration (all operators) `4444` |

- Possible as Company Number?
  - No. It is an SMS-only access code, not a callable phone number.

#### Premium SMS & Content Provider Access Code

SMS access codes for premium SMS services and content provider services (Kode Akses Pesan Singkat Premium dan Jasa Penyediaan Konten), assigned by the Directorate General to telecommunication service providers.

| Format  | Notes            | Example |
| ------- | ---------------- | ------- |
| `9ABCD` | A, B, C, D = 0-9 | -       |

- `XABCD` (X = 1-8) is reserved for future use (Permen No. 14/2018 Tabel II.10).
- Possible as Company Number?
  - No. It is an SMS-only access code for paid content, not a callable phone number.

#### Packet Data Network Access Code

Access codes to reach packet data networks (Sistem Komunikasi Data Paket/SKDP) from fixed line (PSTN/ISDN) or mobile networks.

| Format    | Notes                                      | Example |
| --------- | ------------------------------------------ | ------- |
| `08611XY` | Asynchronous (PAD, ITU-T X.28), X, Y = 0-9 | -       |
| `08612XY` | Packet mode (ITU-T X.32), X, Y = 0-9       | -       |

- Possible as Company Number?
  - No. It is a dial-up access point to a legacy data network, not a voice number.

#### Reserved Access Codes

Access codes whose usage will be regulated later.

| Format  | Notes                       |
| ------- | --------------------------- |
| `130XY` | Usage to be regulated later |
| `160XY` | Usage to be regulated later |
| `180XY` | Usage to be regulated later |
| `190XY` | Usage to be regulated later |

- Possible as Company Number?
  - No. Not allocated.

#### Network Identity Numbers

Identifiers for network equipment, not dialable phone numbers.

| Format  | Identifier                                   | Notes                                                                                                                          |
| ------- | -------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| `510XY` | Public Land Mobile Network Identity (PLMNID) | Mobile Country Code `510` + Mobile Network Code, X, Y = 0-9 (e.g. Indosat `51001`, Telkomsel `51010`, XL `51011`, Tri `51089`) |
| `502XY` | International Signalling Point Code (ISPC)   | X = 0-5, Y = 0-7                                                                                                               |
| `XY`    | Signalling Point Code (SPC)                  | 5-bit binary, decimal 00-31                                                                                                    |

- Possible as Company Number?
  - No. Not a phone number.
