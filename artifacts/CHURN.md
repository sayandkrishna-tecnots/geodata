# Churn report: 2026.09 -> v6.6.0-export.2

Generated 2026-12-28. Review this before releasing (Decision 6).

- **from:** data/snapshots/2026.09
- **to:** data/canonical

## Threshold breaches -- sign-off required

These exceed the churn budget (2.0% net removal per entity, 10.0% per country). Releasing anyway requires `--accept-churn` with a written justification recorded in the CHANGELOG.

- **cities**: 7,276 rows disappeared entirely (4.8% of 152,970, limit 2.0%)
- **cities/RO**: 2,886 rows disappeared entirely (47% of the rows that moved for this country)
- **cities/JP**: 769 rows disappeared entirely (42% of the rows that moved for this country)
- **cities/UA**: 418 rows disappeared entirely (50% of the rows that moved for this country)
- **cities/RU**: 329 rows disappeared entirely (69% of the rows that moved for this country)
- **cities/ID**: 318 rows disappeared entirely (57% of the rows that moved for this country)
- **cities/TH**: 278 rows disappeared entirely (84% of the rows that moved for this country)
- **cities/VN**: 243 rows disappeared entirely (51% of the rows that moved for this country)
- **cities/AR**: 231 rows disappeared entirely (64% of the rows that moved for this country)
- **cities/ES**: 202 rows disappeared entirely (17% of the rows that moved for this country)
- **cities/HU**: 165 rows disappeared entirely (100% of the rows that moved for this country)
- **cities/GB**: 140 rows disappeared entirely (29% of the rows that moved for this country)
- **cities/FR**: 132 rows disappeared entirely (32% of the rows that moved for this country)
- **cities/CH**: 122 rows disappeared entirely (100% of the rows that moved for this country)

## Summary

| entity | before | after | net | matched | added | gone | unmatched | renamed | id changed | re-parented |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| countries | 250 | 250 | +0 | 250 | 0 | 0 | 0 | 1 | 0 | 0 |
| states | 5,308 | 5,327 | +19 | 5,298 | 29 | 10 | 0 | 33 | 13 | 0 |
| cities | 152,970 | 178,543 | +25,573 | 144,499 | 34,044 | 7,276 | 1,195 | 108 | 2,134 | 8,505 |

**gone** = the name no longer appears anywhere in that country: real data leaving. **unmatched** = the name is still present but could not be paired one-to-one, which usually means upstream deduplicated or re-parented it. Only *gone* counts against the churn budget.

## countries

Match quality: `iso2` 250.

Field-level changes on matched rows: `capital` 8, `currency` 5.

### Renamed (1)

| id | before | after | country |
|---|---|---|---|
| 169 | Palestinian Territory Occupied | Palestine | PS |

## states

Match quality: `iso3166_2` 5,280, `state_code` 15, `name` 3.

**13 rows kept their identity but changed id.** This is the churn that silently corrupts foreign keys in already-seeded apps -- see the remap table and `geodata_migrate`.

### Added (29)

| country | count |
|---|---:|
| MT | 6 |
| TN | 5 |
| IT | 4 |
| SH | 3 |
| AO | 2 |
| ET | 2 |
| PH | 2 |
| FI | 1 |
| GR | 1 |
| HR | 1 |
| IQ | 1 |
| KR | 1 |

<details><summary>first 25 rows</summary>

- `5856` Cubango (AO)
- `5857` Cuando (AO)
- `5827` Central Ethiopia (ET)
- `5828` South Ethiopia (ET)
- `1509` Åland Islands (FI)
- `5840` Mount Athos (GR)
- `5834` City of Zagreb (HR)
- `5841` Halabja (IQ)
- `5830` Gallura Nord-Est Sardegna (IT)
- `5831` Ogliastra (IT)
- `5832` Medio Campidano (IT)
- `5833` Sulcis Iglesiente (IT)
- `5854` Jeonnam-Gwangju Integrated Special City (KR)
- `5842` Northern Region (MT)
- `5843` Eastern Region (MT)
- `5844` Western Region (MT)
- `5845` Port Region (MT)
- `5846` Southern Region (MT)
- `5847` Gozo Region (MT)
- `5829` Special Geographic Area (PH)
- `5853` Negros Island Region (PH)
- `5837` Ascension (SH)
- `5838` Saint Helena (SH)
- `5839` Tristan da Cunha (SH)
- `5848` District 1 (TN)

</details>

### Gone (name absent from the country) (10)

| country | count |
|---|---:|
| KR | 2 |
| TT | 2 |
| AO | 1 |
| EE | 1 |
| ET | 1 |
| GR | 1 |
| IT | 1 |
| LV | 1 |

<details><summary>first 25 rows</summary>

- `226` Cuando Cubango (AO)
- `5788` Toila (EE)
- `1` Southern Nations, Nationalities, and Peoples (ET)
- `2116` Achaea (GR)
- `1730` South Sardinia (IT)
- `3856` South Jeolla (KR)
- `3858` Gwangju (KR)
- `4431` Varakļāni (LV)
- `3353` Western Tobago (TT)
- `3355` Eastern Tobago (TT)

</details>

### Renamed (33)

| id | before | after | country |
|---|---|---|---|
| 216 | Cuanza | Cuanza Sul | AO |
| 2828 | Aisén del General Carlos Ibañez del Campo | Aysén | CL |
| 1530 | Denmark | Capital Region of Denmark | DK |
| 1135 | Tamanghasset | Tamanrasset | DZ |
| 4910 | El M'ghair | Timimoun | DZ |
| 4908 | El Menia | Bordj Badji Mokhtar | DZ |
| 4909 | Bordj Baji Mokhtar | Béni Abbès | DZ |
| 4913 | Béni Abbès | In Salah | DZ |
| 4914 | Timimoun | In Guezzam | DZ |
| 4905 | In Salah | El M'ghair | DZ |
| 4906 | In Guezzam | El Menia | DZ |
| 5759 | Lääne-Harju | Lääneranna | EE |
| 5758 | Lääneranna | Lääne-Harju | EE |
| 5773 | Põhja-Pärnu | Põhja-Pärnumaa | EE |
| 5333 | Estremadura | Extremadura | ES |
| 3867 | Carriacou | Carriacou and Petite Martinique | GD |
| 1031 | Csongrád County | Csongrád-Csanád County | HU |
| 5575 | Hörðarsveit | Hörgársveit | IS |
| 5581 | Ísafjörður | Ísafjarðarbær | IS |
| 5595 | Svalbardsstrandarhreppur | Svalbarðsstrandarhreppur | IS |
| 669 | Mavrovo and Rostuša | Mavrovo i Rostuše | MK |
| 1388 | Guna | Guna Yala | PA |
| 5115 | Western Samar | Samar | PH |
| 1622 | Upper Silesia | Opole | PL |
| 3180 | Madinat ash Shamal | Al Shamal | QA |
| 1835 | Jewish | Jewish Autonomous Oblast | RU |
| 1869 | Karachay-Cherkess | Karachay-Cherkessia | RU |
| 1892 | Kabardino-Balkar | Kabardino-Balkaria | RU |
| 1893 | Chechen | Chechnya | RU |
| 1913 | Udmurt | Udmurtia | RU |

_...and 3 more._

## cities

Match quality: `state+name` 126,549, `state+name+coords` 9,351, `country+name+coords` 8,357, `country+name` 106, `name_tokens+coords` 104, `id+name` 28, `name_tokens` 4.

**2,134 rows kept their identity but changed id.** This is the churn that silently corrupts foreign keys in already-seeded apps -- see the remap table and `geodata_migrate`.

### Added (34,044)

| country | count |
|---|---:|
| US | 15,020 |
| RO | 3,190 |
| MX | 2,499 |
| PL | 2,258 |
| IN | 2,178 |
| JP | 1,084 |
| ES | 964 |
| NG | 624 |
| CN | 539 |
| DE | 504 |
| IT | 452 |
| UA | 418 |
| PH | 389 |
| TW | 343 |
| GB | 342 |
| NP | 292 |
| FR | 283 |
| BR | 265 |
| VN | 238 |
| ID | 236 |
| _121 more_ | 1,926 |

<details><summary>first 25 rows</summary>

- `163965` Al Barsha (AE)
- `163966` Naif (AE)
- `163967` Al Awir (AE)
- `163968` Dubai Marina (AE)
- `163969` Jebel Ali (AE)
- `163970` Deira (AE)
- `163971` Bur Dubai (AE)
- `163972` Business Bay (AE)
- `163973` Jumeirah (AE)
- `164336` Hatta (AE)
- `163974` Yas Island (AE)
- `163975` Saadiyat Island (AE)
- `163976` Al Reem Island (AE)
- `163977` Al Raha (AE)
- `164357` Mīray (AF)
- `164361` Qarah Bāgh (AF)
- `164363` Rāmak (AF)
- `164371` ‘Alāqahdārī Gēlān (AF)
- `164349` Jawand (AF)
- `164362` Qādis (AF)
- `165918` Bala Murghab (AF)
- `164344` Bulōlah (AF)
- `164339` Khān Neshīn (AF)
- `164358` Mūsá Qal‘ah (AF)
- `164343` Banū (AF)

</details>

### Gone (name absent from the country) (7,276)

| country | count |
|---|---:|
| RO | 2,886 |
| JP | 769 |
| UA | 418 |
| RU | 329 |
| ID | 318 |
| TH | 278 |
| VN | 243 |
| AR | 231 |
| ES | 202 |
| IN | 188 |
| HU | 165 |
| GB | 140 |
| FR | 132 |
| CH | 122 |
| PH | 94 |
| CZ | 79 |
| SK | 79 |
| PE | 60 |
| CN | 59 |
| MX | 57 |
| _74 more_ | 427 |

<details><summary>first 25 rows</summary>

- `58` Bāsawul (AF)
- `136` Āqchah (AF)
- `505` Rrind (AM)
- `477` Musalerr (AM)
- `387` Gavarr (AM)
- `386` Garrni (AM)
- `442` Lerrnanist (AM)
- `500` Prroshyan (AM)
- `583` Zarr (AM)
- `633` Soio (AO)
- `844` Departamento de Calingasta (AR)
- `851` Departamento de Capital (AR)
- `856` Departamento de Caucete (AR)
- `859` Departamento de Chimbas (AR)
- `907` Departamento de Iglesia (AR)
- `915` Departamento de Jáchal (AR)
- `952` Departamento de Nueve de Julio (AR)
- `964` Departamento de Rawson (AR)
- `966` Departamento de Rivadavia (AR)
- `998` Departamento de San Martín (AR)
- `1005` Departamento de Santa Lucía (AR)
- `1013` Departamento de Sarmiento (AR)
- `1028` Departamento de Ullúm (AR)
- `1036` Departamento de Zonda (AR)
- `1339` Pocito (AR)

</details>

### Unmatched (name still present) (1,195)

| country | count |
|---|---:|
| PH | 931 |
| ES | 49 |
| UA | 29 |
| CN | 23 |
| PT | 23 |
| RU | 23 |
| TR | 18 |
| MX | 16 |
| JP | 15 |
| AR | 11 |
| DZ | 9 |
| US | 7 |
| GR | 6 |
| IN | 5 |
| GB | 3 |
| KE | 3 |
| RO | 3 |
| TH | 3 |
| VN | 3 |
| ID | 2 |
| _10 more_ | 13 |

<details><summary>first 25 rows</summary>

- `926` Departamento de Lavalle (AR)
- `983` Departamento de San Carlos (AR)
- `1440` San Martín (AR)
- `1102` General Enrique Mosconi (AR)
- `910` Departamento de Independencia (AR)
- `154334` Castelli (AR)
- `154389` Malvinas Argentinas (AR)
- `154400` Nueve de Julio (AR)
- `154415` Rivadavia (AR)
- `154292` Saavedra (AR)
- `154294` San Nicolás (AR)
- `8150` Qobustan (AZ)
- `142980` São Luís (BR)
- `19784` Kunshan (CN)
- `19941` Nanjing (CN)
- `19949` Nantong (CN)
- `20163` Taizhou (CN)
- `20239` Wuxi (CN)
- `20349` Yangzhou (CN)
- `159996` Yilan (CN)
- `160007` Kinmen (CN)
- `160010` Taoyuan (CN)
- `158503` Ji'an (CN)
- `158060` Yancheng (CN)
- `20484` Ürümqi (CN)

</details>

### Renamed (108)

| id | before | after | country |
|---|---|---|---|
| 203158 | Altos Los | Los Altos | ES |
| 152294 | Ausines Los | Los Ausines | ES |
| 152295 | Balbases Los | Los Balbases | ES |
| 152296 | Barrios de Bureba Los | Los Barrios de Bureba | ES |
| 152546 | Santos Los | Los Santos | ES |
| 151145 | Cañiza A | A Caniza | ES |
| 151149 | Estrada A | A Estrada | ES |
| 151153 | Guarda A | A Guarda | ES |
| 151154 | Lama A | A Lama | ES |
| 151155 | Neves As | As Neves | ES |
| 151157 | Porriño O | O Porriño | ES |
| 151166 | Illa de Arousa A | A Illa de Arousa | ES |
| 152880 | Tojos Los | Los Tojos | ES |
| 152913 | Mercadal Es | Es Mercadal | ES |
| 152914 | Pobla Sa | Sa Pobla | ES |
| 152917 | Salines Ses | Ses Salines | ES |
| 152919 | Migjorn Gran Es | Es Migjorn Gran | ES |
| 152922 | Alcúdia de Crespins l | L'Alcúdia de Crespins | ES |
| 152933 | Ènova l | L'Énova | ES |
| 152728 | Llanos de Tormes Los | Los Llanos de Tormes | ES |
| 152767 | Huertos Los | Los Huertos | ES |
| 151457 | Corrales Los | Los Corrales | ES |
| 151463 | Molares Los | Los Molares | ES |
| 151465 | Palacios y Villafranca Los | Los Palacios y Villafranca | ES |
| 152980 | Barrios de Luna Los | Los Barrios de Luna | ES |
| 152010 | Aldea L | L'Aldea | ES |
| 152011 | Ampolla L | L'Ampolla | ES |
| 152118 | Cerralbos Los | Los Cerralbos | ES |
| 152129 | Navalmorales Los | Los Navalmorales | ES |
| 152130 | Navalucillos Los | Los Navalucillos | ES |

_...and 78 more._

### Re-parented (8,505)

| country | count |
|---|---:|
| PH | 2,666 |
| GB | 1,399 |
| CZ | 1,213 |
| BE | 537 |
| IE | 341 |
| IT | 290 |
| PT | 192 |
| MX | 186 |
| MA | 170 |
| EE | 139 |
| GR | 133 |
| UA | 130 |
| LT | 97 |
| FR | 85 |
| UG | 78 |

A re-parented city keeps its identity but answers a different `state_id`. Queries that filter by the old state return nothing -- this is the France/INSEE breaking change.

