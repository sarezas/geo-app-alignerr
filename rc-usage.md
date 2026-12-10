**RC contract**
- Contract: https://www.registrucentras.lt/p/duomenu-teikimas
- Data overview: https://ws.registrucentras.lt/broker/info.php
- Žemės sklypų erdviniai duomenys: https://www.registrucentras.lt/paslauga/9adda908-74b4-4c30-9a65-19553f292041
- Nekilnojamojo turto registro išrašas: https://www.registrucentras.lt/paslauga/nekilnojamojo-turto-registro-israsas
- Nekilnojamojo turto sandorių kainos: https://www.registrucentras.lt/paslauga/db88b814-55e1-40e5-bea8-6c41e6864f6d
- Nekilnojamojo turto objektų paieška pagal identifikatorius: https://www.registrucentras.lt/paslauga/1f450d83-2705-432b-b77c-357f5a2aab0f


**RC Broker — Usage Notes**

**Overview:**
- **Summary:** RC_BROKER provides SOAP (WSDL) and a REST wrapper (/index.rest.php) for many Registrų centras services. Calls require signed requests and return `ResponseCode` plus `ResponseData` (often BASE64-encoded PDF or XML).
- **WSDL / endpoints:** Test: `https://wstest.registrucentras.lt/broker`; Prod: `https://ws.registrucentras.lt/broker`. WSDL: `/index.php?wsdl`.

**Prerequisites:**
- **Contract & provisioning:** sign a data-supply contract with RC; RC registers your `CallerCode` and your public certificate before production access.
- **Network:** calls must originate from fixed external IP(s) registered with RC.
- **Certificates & signing:** generate an RSA keypair (2048+). Provide your certificate (PEM) to RC. Keep private key secure.

**Request fields (input params):**
- `ActionType` — numeric service code (see info.php mapping).
- `CallerCode` — system user name RC issues for your system.
- `Parameters` — XML (root `args`) or JSON (when using REST + JSON). Contains service-specific query fields per the XSD.
- `EndUserInfo` — (mode 2/3) root `user` element describing the end user and contract (e.g., `<asm_kodas>` or `<vv>` plus `<vaidmuo>` and `<id>`).
- `Time` — request timestamp `yyyy-mm-dd HH:ii:ss` (RC requires small clock skew; not older than ~1 minute behind).
- `Signature` — base64 RSA signature of the concatenated parameter values (see Signing below).

**Signing rules:**
- **Algorithm:** RSASSA-PKCS1-v1_5 with SHA-256 (RSA-SHA256).
- **Concatenation order:** form a single text string by concatenating parameter values in alphabetical order of parameter names used by RC: ActionType + CallerCode + EndUserInfo + Parameters + Time. If using `Options`, include it in the concatenation as specified in the docs.
- **Steps (OpenSSL):**

```sh
openssl genrsa -out raktas_priv.pem 2048
openssl req -new -x509 -days 1000 -nodes -sha256 -key raktas_priv.pem > sertifikatas_cert.pem
# sign string (example PHP/OpenSSL flow shown in RC doc):
# openssl_sign($str_4sign, $sign, $privateKey); $sig = base64_encode($sign); strip CR/LF
```

**SOAP example (minimal):**

```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:reg="urn:http://www.registrucentras.lt">
  <soapenv:Header/>
  <soapenv:Body>
    <reg:GetData soapenv:encodingStyle="http://schemas.xmlsoap.org/soap/encoding/">
      <input xsi:type="reg:InputParams" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
        <ActionType xsi:type="xsd:string">95</ActionType>
        <Parameters xsi:type="xsd:string"><![CDATA[<?xml version="1.0"?><args><kad_nr>124110246</kad_nr></args>]]></Parameters>
        <EndUserInfo xsi:type="xsd:string"><![CDATA[<?xml version="1.0"?><user><asm_kodas>37101010101</asm_kodas><vaidmuo>vasu</vaidmuo><id>154684</id></user>]]></EndUserInfo>
        <CallerCode xsi:type="xsd:string">YOUR_CALLER_CODE</CallerCode>
        <Time xsi:type="xsd:string">2026-06-19 12:00:00</Time>
        <Signature xsi:type="xsd:string">BASE64_SIGNATURE_HERE</Signature>
      </input>
    </reg:GetData>
  </soapenv:Body>
</soapenv:Envelope>
```

**REST usage notes:**
- Endpoint: `[URL]/index.rest.php` (same host). You can send `Parameters` and `EndUserInfo` as JSON by setting `Content-Type: application/json` or by including an `Options` parameter with `ParametersFormat=json`. If using `Options`, include `Options` in the signed string.
- REST responses still use `ResponseCode` and `ResponseData` (which may not be JSON even if you posted JSON).

**Service catalogue & ActionTypes (land-relevant):**

Full schema source: `https://ws.registrucentras.lt/broker/info.php` (input/output XSD per ActionType).

---

### ActionType 90 — `ntr/p.xsd` — Property search
**Official name:** "NT objektų paieška pagal identifikatorius"

**Purpose:** Lookup step — given a `unikalus_nr` (or cadastral number / address), returns the NTR registry number required to call ActionType 95.

**Output fields:**
- Object ID, `UNIKALUS_NR`, object code
- Registry ID, registration office number, registry number in office
- Object type name (LT + EN), address (text)
- Pagination metadata (total found, page number, has-more flag)
- RC audit action ID, response timestamp

**Usage:** Feed `unikalus_nr` (fetched from geoportal.lt open data) → get NTR registry number → pass to ActionType 95.

---

### ActionType 95 — `ntr/i.xsd` — Full NTR extract
**Official name:** "išrašas (ieškoma pagal nekilnojamojo turto registro numerį)"

**Purpose:** The full legal real estate certificate ("išrašas"). The crown jewel — ownership, mortgages, encumbrances.

**Output fields:**
- Registry number, registration date, version number and date
- Registry address and territory (text)
- Registry type (land / building / apartment / etc.)
- **Status** — active / cancelled, with effective date
- **Managing office** — registration authority name, address, phone
- **Owners** — names (or personal codes if permitted), ownership share, acquisition basis
- **Encumbrances / mortgages** — mortgages, liens, easements with creditor info
- Area components — municipality ID, settlement ID
- Cancellation flag and type
- Privacy mode flag (whether personal codes are included or anonymised)

**Usage:** Core "legal status" section of a paid report. Owners, mortgages, encumbrances — everything a buyer needs before signing a contract.

---

### ActionType 137 — `ntr/edoc.xsd` — NTR e-archive document list
**Official name:** "NTR e-archyvo dokumentų sąrašo pateikimas"

**Purpose:** Returns the list of historical legal documents attached to a registry entry (deeds, court orders, boundary acts, permits).

**Output fields (per document):**
- Document ID, type ID and name, type category and subtype code
- Document number, date, indexing date
- Page count, page size (e.g. A4)
- Archive identifier, file format (PDF)

**Usage:** Surface the list of all documents stored in the RC e-archive for a parcel. Individual PDFs can then be fetched by document ID.

---

### ActionType 52 — `gis-img.xsd` — GIS map image
**Official name:** "žemėlapio pateikimas"

**Purpose:** Returns a PNG/JPEG cadastral map tile from RC's authoritative GIS — the same data that backs geoportal.lt but from the source system.

**Output:** Image file (format/resolution determined by input parameters). Schema is auth-gated (returns HTTP 428 without a signed request).

**Usage:** Alternative or supplement to the INSPIRE WMS orthophoto already used in the PDF. RC's own cadastral boundary rendering is the most legally authoritative visual.

---

### ActionType 153 — `gis-atr.xsd` — GIS attributes
**Official name:** "atributų pateikimas"

**Purpose:** Returns detailed GIS attribute data and vector geometry for parcels — the authoritative cadastral source.

**Expected output:** Full parcel polygon geometry, all cadastral attributes (area, purpose, restrictions, boundary coordinates) from the RC GIS. More detailed and authoritative than the open-data endpoint at geoportal.lt used now. Schema is auth-gated.

**Usage:** Could replace or supplement `queryArcGIS(RC_URL, ...)` with the authoritative source. Also the only path to geometry for non-public parcels.

---

### ActionType 765 — `gis/sklypu_pokyciai.xsd` — Parcel changes
**Official name:** "sklypų pokyčiai"

**Output fields (per changed parcel):**
- `UNIKALUS_NR` — unique number of the changed parcel
- `POKYTIS` — change indicator (boundary / split / merge / purpose change / cancelled)

**Usage:** Change detection and cache invalidation. Poll with a date range to discover which parcels changed since a user last generated a report — enables a "your parcel has changed, consider regenerating" notification. Also keeps the local parcel cache fresh.

---

### ActionType 197 — `ntr-ntsandoriai-paieska.xsd` — Transaction search
**Official name:** "[NTR] NT SANDORIAI paieška"

**Purpose:** Search for comparable recent real estate transactions by area / municipality / purpose type / date range. Step 1 of a comparable-sales feature.

**Output fields (per transaction):**
- Transaction ID, object ID, `UNIKALUS_NR`
- Transaction date (YYYY-MM)
- Zone ID and number, municipality, address
- Object area (`obj_plotas`), acquired area (`isig_plotas`)
- Construction start / end year
- Mass valuation group code (`vobt_tipas`)
- Purpose type code and name
- Object name, object type name

**Usage:** Find matching sales of similar parcels in the same municipality — input for the "comparable sales" feature.

---

### ActionType 198 — `ntr-ntsandoriai-duomenys.xsd` — Transaction detail
**Official name:** "[NTR] NT SANDORIAI duomenys"

**Purpose:** Full transaction detail record — everything in ActionType 197 plus price data and physical attributes.

**Additional output fields (on top of 197):**
- **Transaction price in EUR** (`sak_suma`)
- **Price per area unit** (€/m² or €/ha)
- Transaction type (sale / exchange / inheritance / gift / other)
- Price type (market / forced / non-market)
- Number of objects in contract, buildings sold, parcels sold
- Completion % (for unfinished buildings)
- Wall material, water supply, sewage

**Usage:** Step 2 after ActionType 197 — fetch the actual price. Combined with 197, enables a "Recent sales in this area" section: e.g. "3 agricultural parcels sold in Kaišiadorys r. in the last 12 months at €1,200–€1,800/ha".

---

### Priority for sklypoataskaita.lt

| ActionType | Priority | Feature unlocked |
|---|---|---|
| 90 → 95 | **High** | Full ownership / encumbrance extract — key differentiator vs. sklypoinfo.lt |
| 197 + 198 | **High** | Comparable sales / price per ha — high value for buyers |
| 765 | **Medium** | Report freshness notifications, cache invalidation |
| 137 | **Low** | Historical document archive list |
| 52 + 153 | **Low** | RC-authoritative GIS (INSPIRE WMS already covers this adequately) |

**The 90→95 chain and 197/198** are the two feature groups to prioritise once the contract is signed.

**Response handling:**
- `ResponseCode`: `1` success, `0` not found, `-1` error.
- `ResponseData`: often XML per output XSD or BASE64-encoded PDF. Decode BASE64 when PDF expected; validate XML against the output XSD listed in `info.php`.

**Integration checklist / best practices:**
- **Register with RC (test first):** get `CallerCode`, register public cert, and use `wstest` until production is approved.
- **Server clock:** keep NTP/chrony in sync; RC tolerates small skew only.
- **Static outbound IPs:** ensure your server IP(s) are fixed and registered.
- **Key management:** rotate keys per your policy; keep private key off shared systems.
- **Client choice:** use WSDL-based SOAP client for strict XSD compliance (`zeep`/Python, `soap`/Node, JAX-WS/Java), OR use REST wrapper when easier (JSON support).
- **Logging:** log raw ResponseData for debugging; redact PII in logs.

**Next steps (suggested):**
- I can fetch specific input/output XSDs for ActionTypes you want (e.g., `95`, `90`, `52`, `153`) and produce concrete sample code (Node/Python) that builds, signs and sends REST and/or SOAP calls to `wstest`.
- If you provide a test private key/cert pair (or allow me to generate a sample), I can produce runnable snippets and test them against `wstest` (note: do not share real private keys here).

---
Generated from `RC_Broker_conditions.docx` and https://ws.registrucentras.lt/broker/info.php on 2026-06-19.

