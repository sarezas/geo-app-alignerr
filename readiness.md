## Pagrindiniai ataskaitos kriterijai (skiltys)

### 1. Sklypo identifikacija
- Unikalus Nr., **kadastro Nr.**, adresas, kadastro vietovė
- Plotas (ha/m²), ribų geometrija, koordinatės
- Žemėlapio ištrauka su pažymėtu sklypu

### 2. Teisinė informacija
- Savininkas/valdytojas, nuosavybės dalys *(asmens duomenys — žr. GDPR žemiau)*
- Juridiniai faktai: hipotekos, areštai, **servitutai**, nuoma
- **Specialiosios žemės naudojimo sąlygos (SŽNS)** ir apsaugos zonos

### 3. Naudojimas ir paskirtis
- Pagrindinė naudojimo paskirtis ir naudojimo būdas
- Žemės ūkio naudmenos, **dirvožemio našumo balas**
- Teritorijų planavimo dokumentai (bendrasis/detalusis planas, zonavimas)

### 4. Melioracija / hidrotechninė būklė
- Melioracinė būklė (nusausinta – gera/bloga; nemelioruota)
- Drenažo sistemos, grioviai, statiniai sklype (Mel_DR10LT / Mel_DR2LT)
- Drenuoto ploto dalis, valstybinė vs. privati infrastruktūra

### 5. Aplinkos / rizikos veiksniai
- Saugomos teritorijos, NATURA 2000, vandens telkinių apsaugos juostos
- Potvynių rizika, šlaitai/reljefas, miškai
- Užstatymo ribojimai

### 6. Vertė ir mokesčiai
- Vidutinė rinkos vertė, mokestinė (masinio vertinimo) vertė
- Žemės mokesčio bazė

### 7. Infrastruktūra / prieinamumas
- Keliai, privažiavimas, inžineriniai tinklai (elektra, vanduo, dujos)

---

## Duomenų šaltiniai (Lietuva)

| Sritis | Šaltinis | Prieiga |
|---|---|---|
| Sklypo ribos, paskirtis, savininkai | **Registrų centras (NTR/kadastras)** | Komercinė API/sutartis |
| Erdvinis pagrindas (GRPK), adresai | **geoportal.lt** | WMS/WFS/ArcGIS REST |
| Melioracija | **Mel_DR10LT / Mel_DR2LT** (SSVA / data.gov.lt) | Atsisiuntimas (Esri FGDB) + WFS |
| SŽNS, apsaugos zonos | RC SŽNS sluoksnis, geoportal.lt | WMS/REST |
| Saugomos teritorijos | VSTT | WMS |
| Dirvožemis/našumas | Žemės informacinė sistema (ZISIS) | Paslauga |
| Teritorijų planavimas | **TPDR** (tpdr.lt) | Portalas/API |

> Svarbu: **Registrų centro duomenys (ypač savininkų)** yra mokami ir riboti sutartimi. Atviri tik erdviniai/melioracijos/SŽNS sluoksniai.

---

## Architektūra (SaaS)
1. **Įvestis**: klientas pateikia kadastro Nr. arba adresą (arba pažymi tašką žemėlapyje).
2. **Geokodavimas**: adresas → sklypo geometrija (geoportal.lt adresų sluoksnis / RC).
3. **Erdvinis sujungimas (spatial intersect)**: sklypo geometriją sukertate su melioracijos, SŽNS, saugomų teritorijų sluoksniais (PostGIS).
4. **Agregavimas**: surenkate atributus iš RC + atvirų sluoksnių.
5. **Ataskaitos generavimas**: PDF/interaktyvus žemėlapis (pvz., Mapbox/Leaflet + WeasyPrint/Puppeteer PDF).
6. **Talpinimas/cache**: rezultatus kešuojate, nes RC užklausos apmokestinamos.

Technologijų pasiūlymas: **PostGIS** (erdviniai sujungimai), **GeoServer/QGIS Server** arba tiesioginis WFS naudojimas, **Python (GeoPandas/Shapely)** ETL, **FastAPI/Django** backend.

> **Duomenų saugojimo principas:** Pirmenybė teikiama visiems atvirų duomenų šaltiniams atsisiųsti ir saugoti savo PostGIS duomenų bazėje, o ne kviesti išorinius WFS/REST servisus kiekvienos užklausos metu. Išoriniai API naudojami tik ten, kur duomenys dažnai keičiasi (pvz., realaus laiko orai) arba reikia vartotojo specifinio konteksto. Tai užtikrina: žemą užklausų latenciją, nepriklausomybę nuo išorinių servisų prieinamumo, galimybę atlikti sudėtingus PostGIS erdvinius sujungimus lokaliai.

---

## Teisiniai / atitikties aspektai (kritiška)
- **GDPR**: savininkų vardai/pavardės = asmens duomenys. Reikia teisėto pagrindo, RC sutarties sąlygų laikymosi, prieigos kontrolės, audito log.
- **RC licencijavimas**: pakartotinis duomenų platinimas klientams reikalauja atitinkamos sutarties/licencijos.
- **Atvirų duomenų licencijos**: geoportal.lt / data.gov.lt sluoksniai paprastai CC-BY tipo — nurodykite šaltinį ataskaitoje.
- **Duomenų aktualumas**: melioracijos sluoksniai atnaujinami kasmet — ataskaitoje nurodykite duomenų datą ir „as-of" laiką.


---

## Dabartinė būklė (2026-06-23)

### Įgyvendinta

**1. Sklypo identifikacija — beveik pilna**
- ✅ Kadastro nr., unikalus nr., plotas (ha/ares), paskirtis, formavimo data, RC atnaujinta
- ✅ Koordinatės, sklypo poligonas žemėlapyje (Leaflet + PostGIS geometrija)
- ✅ Ortofotonuotrauka PDF ataskaitoje (geoportal.lt ORT10LT 2021)
- ⚠️ Adresas iš Nominatim atvirkštinio geokodavimo — ne visada tikslus (nėra tiesioginio RC adresų sluoksnio)
- ⚠️ Perimetras ir kompaktiškumo rodiklis skaičiuojami iš PostGIS geometrijos — nėra oficialaus RC šaltinio

**2. Teisinė informacija — daugiausia neįgyvendinta**
- ❌ Savininkai/valdytojai — reikia RC komercinės sutarties + GDPR pagrindo; sąmoningai praleista
- ❌ Hipotekos, areštai — RC komerciniai duomenys
- ⚠️ Servitutai / apribojimai — tik Vilniaus m. (gis.vplanas.lt); kitur rodoma 0, kas klaidina
- ❌ **SŽNS** — neįgyvendinta; tai kritinė spraga (žr. prioritetų sąrašą)

**3. Naudojimas ir paskirtis — dalinai**
- ✅ Pagrindinė paskirtis (RC pask_tipas kodas + tekstinis aprašas)
- ❌ Naudojimo būdas (sub-kategorija) — nėra
- ❌ **Dirvožemio našumo balas** — neįgyvendinta; turime SoilGrids globalius duomenis, bet ne oficialų LT žemės ūkio produktyvumo balą (ZISIS/NŽT)
- ❌ Teritorijų planavimo dokumentai (TPDR) — nėra

**4. Melioracija — neįgyvendinta**
- ❌ Visiškai nėra. Kritinis trūkumas žemės ūkio paskirties sklypams — ~3 mln. ha drenatų, pirkėjai privalo žinoti būklę

**5. Aplinkos / rizikos veiksniai — gerai padengta, viršija specifikaciją**
- ✅ Saugomos teritorijos, NATURA 2000 tipo zonos, kultūros paveldas (OSP ArcGIS)
- ✅ Potvynių rizika (Overpass `is_in`)
- ✅ Reljefas: aukštis virš jūros lygio, nuolydis (Open-Meteo/SRTM)
- ✅ Vandens telkiniai 5 km spinduliu (Overpass)
- ✅ Grunto sudėtis ir dirvožemio profilis pagal gylį (SoilGrids v2.0) — nėra readiness.md, bet vertinga
- ✅ Dirvožemio drėgmė / pelkėtumo indikatorius (ERA5-Land)
- ✅ Geologija (Macrostrat)
- ❌ Vandens telkinių apsaugos juostos (konkrečių buferinių zonų plotis) — nėra
- ❌ Miškų inventorizacijos duomenys — nėra

**6. Vertė ir mokesčiai — dalinai**
- ⚠️ Rinkos vertė — tik Vilniaus m. (gis.vplanas.lt Vilniaus GIS)
- ❌ Mokestinė (masinio vertinimo) vertė visoje Lietuvoje — nėra
- ⚠️ Žemės mokesčio skaičiuoklė — vertimai parašyti, puslapis nesuruoštas

**7. Infrastruktūra / prieinamumas — dalinai**
- ✅ Plačiajuostis internetas: fiksuotas ir mobilusis (RRT duomenys)
- ✅ Artimiausi objektai 10 km spinduliu: mokyklos, darželiai, ligoninės, vaistinės, bankai, degalinės, parduotuvės (Overpass/OSM) — nėra readiness.md, bet vertinga
- ❌ Keliai / privažiavimas — nėra
- ❌ Inžineriniai tinklai (elektra, vanduo, dujos) — nėra

**Papildoma vertė (readiness.md nenumatyta)**
- ✅ InfoStatyba statybos leidimai ir SSA (savavališka statyba) įspėjimai
- ✅ PDF ataskaita (react-pdf)
- ✅ Kreditų sistema, Stripe mokėjimai
- ✅ API raktas / developer prieiga
- ✅ Žemėlapis su kadastrinio sluoksnio peržiūra ir hover tooltipais

---

### Techninė architektūra vs. specifikacija

| Aspektas | Specifikacija | Realybė |
|---|---|---|
| Erdviniai sujungimai | PostGIS | ✅ PostGIS (AWS RDS / local) |
| Backend | Python FastAPI/Django | Node.js + TypeScript + Express |
| ETL | GeoPandas/Shapely | Tiesioginis WFS/ArcGIS REST iš backend |
| Kešavimas | RC užklausoms | ✅ `app_cache` lentelė, 7–30 d. TTL |
| PDF | WeasyPrint/Puppeteer | ✅ react-pdf (geriau TypeScript ekosistemoje) |
| Žemėlapis | Mapbox/Leaflet | ✅ Leaflet + geoportal.lt WMS |

Node.js stack dirba lygiaverčiai su Python pasiūlymu visoms reikiamoms operacijoms.

---

### Prioritetų sąrašas tobulėjimui

| # | Funkcija | Duomenų šaltinis | Sutartis? | Pastangos |
|---|---|---|---|---|
| 1 | **SŽNS zonos** | RC WFS (atviras) | Ne | Vidutinės |
| 2 | **Melioracija** | SSVA / data.gov.lt WFS (atviras) | Ne | Vidutinės |
| 3 | **Servitutai/apribojimai fix** | Rodyti „duomenys nepasiekiami" ne Vilniuje | Ne | Mažos |
| 4 | **Žemės mokesčio puslapio sukūrimas** | Vertimai jau parašyti | Ne | Mažos |
| 5 | **TPDR zonavimas** | tpdr.lt WMS (atviras) | Ne | Didelės |
| 6 | **Dirvožemio našumo balas** | ZISIS / NŽT | Sutartis | Didelės |
| 7 | **Mokestinė vertė (masinio vertinimo)** | RC komerciniai duomenys | Sutartis | Didelės |
| 8 | **Rinkos vertė (ne tik Vilnius)** | RC komerciniai duomenys | Sutartis | Didelės |

---

## Įgyvendinimo planas

Visi žemiau aprašyti šaltiniai laikomi lokaliai PostGIS duomenų bazėje pagal aukščiau įtvirtintą principą. Išoriniai servisai nenaudojami užklausų metu.

---

### 1. SŽNS — Specialiosios žemės naudojimo sąlygos

**Kodėl svarbu:** SŽNS zonose (aukštos įtampos linijų koridoriai, dujotiekiai, vandens apsaugos juostos, archeologiniai buferiai ir kt.) statybos gali būti visiškai negalimos arba labai apribotos. Pirkėjai PRIVALO tai žinoti.

**Duomenų šaltinis (patvirtinta 2026-06-25):**
- Teikėjas: VĮ Registrų centras (RC)
- data.gov.lt įrašas: https://data.gov.lt/datasets/3776/ — ArcGIS peržiūros paslauga (ne atsisiuntimas)
- ArcGIS MapServer (tik peržiūra, be užklausų): `https://www.geoportal.lt/mapproxy/rest/services/rc_szns/MapServer`
- 76 sluoksniai pagal zonos tipą (elektros linijų, dujotiekių, vandens apsaugos, gamtinių rezervatų, kariniai ir kt. AZ)
- Laukų schema: `UNIK_NR` (unikalus numeris), `PAVADINIM` (pavadinimas), `NUORODA` (teisės nuoroda)
- **Viešo failo atsisiuntimo (GeoPackage/Shapefile/FGDB) NĖRA** — visi URL variantai grąžina 404

**Specifikacijos analizė (2026-06-25, ŽŪM 2022-04-14 įsakymas Nr. 3D-259):**
- Koordinačių sistema: **LKS-94 (EPSG:3346)** — importuojant reikia konvertuoti į WGS84
- Specifikacija įpareigoja RC tik **peržiūros paslaugos** (MapServer) teikimui — atsisiunčiamo failo skelbti NEREIKALAUJAMA. Todėl viešo failo NĖRA (tai dizaino sprendimas, ne techninė klaida).
- **Publikuojami laukai** (spec. IV skyrius, 21 p.): `UNIK_NR`, `PLOTAS`, `TER_KODAS`, `GKODAS`, `DOKUMENT`, `DOK_NR`, `DOK_DATA`, `INST_PAV`, `INST_KODAS`, `SUK_DATA`, `TIKSL_DATA`, `OB_GLOBID`, `PAVADINIM`, `TIKSL`
- **71 zonos tipas** su trijų skaitmenų `TER_KODAS` (102–171): elektros linijų, dujotiekių, kelių, geležinkelio, vandens apsaugos, saugomų teritorijų, kultūros paveldo, sanitarinių zonų ir kt.
- `GKODAS` — konkretus objekto potipis (pvz., `az591` = elektros oro linija, `st07` = kultūrinis draustinis)
- `PAVADINIM` — tik kai zona turi pavadinimą (aerodromai, parkai, rezervatai ir kt.); eilinėms techninėms zonoms laukas tuščias
- Spec. versija 1.0 (2022); 2024-01-19 pakeista nauja (struktūra iš esmės ta pati, galbūt papildomi zonų tipai)

**Duomenų gavimo keliai:**

A. **Geoportal.lt autentifikuota prieiga:** prisijungti prie https://www.geoportal.lt/geoportal/duomenu-paieska#queryText=S%C5%BDNS (šis URL veikė autentifikuotam naudotojui) — ieškoti atsisiunčiamo failo. Jei nėra, kreiptis...

B. **RC tiesioginis kreipimasis:** info@registrucentras.lt — prašyti SŽNS erdvinių duomenų rinkinio eksporto (SHP arba GeoJSON formatu pagal spec.). Remtis spec. numeriu 3D-259 / 3D-700.

C. **Skrapinimas iš MapServer** — nors query operacijos nepalaikomos, galima naudoti `ogrinfo` / GDAL WMS driver arba prašyti RC suaktyvinti FeatureServer (šiuo metu grąžina HTTP 200 bet 0 sluoksnių).

**DB schema (jau sukurta migrate.ts, suderinta su spec.):**
```sql
CREATE TABLE szns_zones (
  id          BIGSERIAL   PRIMARY KEY,
  geom        GEOMETRY(MultiPolygon, 4326),  -- konvertuota iš LKS-94
  unik_nr     BIGINT,       -- UNIK_NR: unikalus NTR numeris
  ter_kodas   SMALLINT,     -- TER_KODAS: zonos tipo kodas (102–171)
  gkodas      TEXT,         -- GKODAS: erdvinio objekto potipis (az591, st07, ...)
  pavadinim   TEXT,         -- PAVADINIM: pavadinimas (kai yra)
  dokument    TEXT,         -- DOKUMENT: teisinio dokumento pavadinimas
  dok_nr      TEXT,         -- DOK_NR: dokumento numeris
  dok_data    DATE,         -- DOK_DATA: dokumento patvirtinimo data
  inst_pav    TEXT,         -- INST_PAV: institucijos pavadinimas
  suk_data    DATE,         -- SUK_DATA: NTR įrašo sukūrimo data
  tiksl_data  DATE          -- TIKSL_DATA: paskutinio atnaujinimo data
);
CREATE INDEX szns_zones_geom_idx ON szns_zones USING GIST(geom);
```

**ogr2ogr importo komanda** (kai gausite SHP/GeoJSON iš RC):
```bash
# Iš SHP (tikėtina LKS-94 / EPSG:3346):
ogr2ogr -f PostgreSQL \
  "PG:host=localhost dbname=geo user=geo password=SLAPTAZODIS" \
  szns_zones.shp \
  -nln szns_zones \
  -t_srs EPSG:4326 \
  -lco GEOMETRY_NAME=geom \
  -lco FID=id \
  -fieldmap "UNIK_NR=unik_nr,TER_KODAS=ter_kodas,GKODAS=gkodas,PAVADINIM=pavadinim,DOKUMENT=dokument,DOK_NR=dok_nr,DOK_DATA=dok_data,INST_PAV=inst_pav,SUK_DATA=suk_data,TIKSL_DATA=tiksl_data" \
  -overwrite
```

**Backend (jau įgyvendinta):** `querySznsZones(pool, lat, lon)` funkcija [parcel.ts](services/api/src/routes/parcel.ts) grąžina `null` kai lentelė tuščia, `[]` kai zonų nėra, arba zonų sąrašą. `TER_KODAS_NAMES` lookup lentelė su visais 71 zonos tipų lietuviškais pavadinimais jau parašyta.

**Rezultatas:** `szns: SznsZone[] | null` — `null` = duomenys dar neimportuoti

---

**⚠️ Laikinas sprendimas (kol nėra lokalių duomenų): MapServer identify tiesiogiai**

Kol `szns_zones` lentelė tuščia, `querySznsZones` automatiškai iškviečia RC MapServer identify endpoint tiesioginę užklausą (per `querySznsZonesLive`). Tai veikia visoje Lietuvoje ir grąžina tinkamus zonų pavadinimus bei specifikacijos nuorodas. Tačiau yra **žinomi susilpnėjimai (degradacijos)** lyginant su lokaliu PostGIS:

| Laukas | Lokalus PostGIS | Tiesioginis identify |
|---|---|---|
| `areaSqm` | Tikslus sankirtos plotas (m²) | **Visada 0** — identify negrąžina geometrijos |
| `validFrom` | `DOK_DATA` iš duomenų bazės | **Visada tuščia** — `DOK_DATA` nėra identify atsake |
| `sectionRef` | `GKODAS` potipis (pvz. `az591`) | Spec. skyriaus nuoroda iš `PAVADINIM` (pvz. `III skyrius, ketvirtasis skirsnis`) |
| Kraštinės zonos | Aptinkamos (poligonų sankirta) | **Praleistinos** — jei zona kerta sklypo kraštą bet nedengia centro taško, nebus aptikta |
| Dublikatai | Vienos zonos atskiri poligonai | Deduplikuojama pagal `TER_KODAS` — rodoma po vieną įrašą kiekvienam zonos tipui |
| Patikimumas | Iš RC per ogr2ogr importą | Priklauso nuo geoportal.lt prieinamumo; klaidos atveju grąžinama `null` |

**Kritinė spraga:** kraštinės zonos (kai zona kerta sklypo ribą bet ne jo centrą) nebus aptiktos tiesioginio identify atveju. Realūs pavyzdžiai: elektros linija ties sklypo tvora, drenažo griovys sklypo pakraštyje. Toks sklypo kraštinių apribojimų praleidimas yra nepriimtinas ilgam laikui.

**Pataisymas:** importuoti lokalius duomenis iš RC (žr. gavimo kelius A/B/C aukščiau). Po importo `querySznsZones` automatiškai persijungs į localų PostGIS — kodo keitimo nereikės.

---

### 2. Melioracija / hidrotechninė būklė

**Kodėl svarbu:** ~3 mln. ha Lietuvos žemės yra drenatai. Žemės ūkio paskirties sklypų pirkėjai ir nuomotojai privalo žinoti drenavimo būklę, nes tai tiesiogiai veikia derlingumą ir pažemės vandenis.

**Duomenų šaltinis (patvirtinta 2026-06-25):**
- Teikėjas: VĮ Statybos sektoriaus vystymo agentūra (SSVA)
- data.gov.lt įrašas: https://data.gov.lt/datasets/2976/ — **tiesioginis atsisiuntimas**
- **Atsisiuntimo URL: `https://www.geoportal.lt/download/opendata/Mel_DR10LT/MEL_DR10LT.zip`** (HTTP 200 patvirtinta, application/zip)
- ArcGIS MapServer (su užklausų palaikymu): `https://www.geoportal.lt/mapproxy/rest/services/nzt_mel_dr10lt/MapServer`
- ArcGIS paslaugos sluoksniai:
  - Layer 0: Hidrotechniniai statiniai (HDRSR_T) — taškai
  - Layer 1: Tvenkiniai (TVENKINIAI_T) — poligonai
  - Layer 2: Naujai įgyvendinti projektai (ISPILD_T)
  - Layer 3: Blogos būklės melioruoti plotai (BUKLE_P) — **poligonai**
  - Layer 4: Iš apskaitos išimti plotai (NURAS_P)
  - Layer 5: Melioracijos projektų ribos (MELPROJ_P)
  - **Layer 6: Melioruoti žemės plotai (MELPLOT_P) — **pagrindinis poligonų sluoksnis****
- Layer 6 laukų schema: `OBJECTID`, `GKODAS` (ploto kodas), `SAV_PAV` (savivaldybė), `KADAST_PAV` (kadastrinė vietovė), `OBJ_ID`, `PLOTAS` (ha), `PASTABOS`

**Įgyvendinimo žingsniai:**
```bash
# 1. Atsisiųsti (patvirtinta veikianti nuoroda)
wget https://www.geoportal.lt/download/opendata/Mel_DR10LT/MEL_DR10LT.zip
unzip MEL_DR10LT.zip
# ZIP išpakuoja į MEL_DR10LT.gdb (Esri File Geodatabase)

# 2. Peržiūrėti sluoksnius
ogrinfo -al -so MEL_DR10LT.gdb

# 3. Importuoti pagrindinį melioruotų plotų sluoksnį
# (Koordinatės tikriausiai LKS94 / EPSG:3346 — -t_srs konvertuoja į WGS84)
ogr2ogr -f PostgreSQL \
  "PG:host=localhost dbname=geo user=geo password=SLAPTAZODIS" \
  MEL_DR10LT.gdb MELPLOT_P \
  -nln mel_reclaimed_land \
  -t_srs EPSG:4326 \
  -lco GEOMETRY_NAME=geom \
  -lco FID=id \
  -overwrite

# 4. Importuoti blogos būklės plotus (papildomas sluoksnis)
ogr2ogr -f PostgreSQL \
  "PG:host=localhost dbname=geo user=geo password=SLAPTAZODIS" \
  MEL_DR10LT.gdb BUKLE_P \
  -nln mel_bad_condition \
  -t_srs EPSG:4326 \
  -lco GEOMETRY_NAME=geom \
  -lco FID=id \
  -overwrite

# 5. Sukurti GIST indeksus
psql -c "CREATE INDEX IF NOT EXISTS mel_reclaimed_geom_idx ON mel_reclaimed_land USING GIST(geom);"
psql -c "CREATE INDEX IF NOT EXISTS mel_bad_cond_geom_idx ON mel_bad_condition USING GIST(geom);"
```

**DB schema:**
- `mel_reclaimed_land(id, geom, "GKODAS", "SAV_PAV", "KADAST_PAV", "OBJ_ID", "PLOTAS", "PASTABOS")` — visi melioruoti plotai
- `mel_bad_condition(id, geom, ...)` — blogos būklės plotai (papildomas sluoksnis)

**Ataskaitos logika:**
```sql
-- Ar sklypas melioruotas ir kokia dalis?
SELECT ROUND(ST_Area(ST_Transform(ST_Intersection(m.geom, p.geom), 3346))
       / ST_Area(ST_Transform(p.geom, 3346)) * 100, 1) AS drained_pct,
       m."GKODAS", m."SAV_PAV"
FROM mel_reclaimed_land m
JOIN parcels p ON ST_Intersects(m.geom, p.geom)
WHERE ST_Contains(p.geom, ST_SetSRID(ST_MakePoint($lon, $lat), 4326));
```

**Duomenų atnaujinimas:** kasmet (SSVA atnaujina per geoportal.lt)

**Rezultatas:** `melioracija: { drainedPct, isBadCondition, gkodas }`

---

### 3. OSP saugomų teritorijų perkėlimas į lokalų PostGIS

**Kodėl svarbu:** Šiuo metu kiekvienai ataskaitai kreipiamasi į OSP ArcGIS REST API (~2–4 s). Nestabilu, lėta, priklausoma nuo išorinio serviso.

**Duomenų šaltinis:** OSP / VSTT — saugomų teritorijų ir kultūros paveldo sluoksniai, WFS arba GeoJSON eksportas.

**Įgyvendinimo žingsniai:**
1. Atsisiųsti saugomų teritorijų sluoksnį (nacionaliniai parkai, draustiniai, rezervatai, buferinės zonos, paukščių teritorijos)
2. Atsisiųsti kultūros paveldo sluoksnį (paveldo teritorijos, apsaugos zonos, objektai)
3. Importuoti į PostGIS: `osp_protected(geom, tipas, pavadinimas)`, `osp_heritage(geom, tipas, pavadinimas)`
4. Pakeisti `applyEnrichment` OSP dalį: vietoj ArcGIS REST → lokalus `ST_Intersection`
5. Greičio pokytis: ~2 s → ~20 ms

---

### 4. Žemės mokesčio skaičiuoklės puslapis

**Kodėl svarbu:** Vertimai jau parašyti (EN + LT), logika paprasta. Greitas laimėjimas SEO ir naudingumas.

**Įgyvendinimo žingsniai:**
1. Sukurti `apps/web/src/pages/LandTaxPage/index.tsx`
2. Įvesties laukai: kadastrinė vertė (€), savivaldybė (dropdown), paskirtis
3. Skaičiavimo logika: `mokestis = kadastrė_vertė × tarifas` (tarifai hardcoded pagal savivaldybę ir paskirtį iš VMI viešų duomenų)
4. Pridėti į naršymo juostą (`/land-tax`) ir Router
5. Integruoti su ataskaitomis: kai žinoma sklype mokestinė vertė, automatiškai apskaičiuoti

---

### 5. Servitutai / apribojimai — tikslus statusas

**Įgyvendinimo žingsniai:**
1. Visur ne Vilniuje vietoj `0` rodyti: „Duomenys pasiekiami tik Vilniaus m. Dėl visos Lietuvos — kreipkitės į RC"
2. Ilgalaikis sprendimas: RC komercinė API sutartis

---

### Duomenų atnaujinimo grafikas

| Duomenų rinkinys | Atnaujinimo dažnis | Metodas |
|---|---|---|
| SŽNS zonos | Kas ketvirtį | Rankinis atsisiuntimas + ogr2ogr |
| Melioracija (Mel_DR10LT) | Kasmet | Rankinis atsisiuntimas + ogr2ogr |
| OSP saugomos teritorijos | Kas pusmetį | WFS/GeoJSON + ogr2ogr |
| OSP kultūros paveldas | Kasmet | WFS/GeoJSON + ogr2ogr |
| Kadastrų ribos (parcels) | Pagal poreikį | Jau PostGIS |
