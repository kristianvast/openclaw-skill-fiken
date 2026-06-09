# Norwegian Accounting Context

Reference material for Norwegian accounting standards used with the Fiken API.

## Norsk Standard Kontoplan (Account Codes)

Common account codes used in Norwegian bookkeeping. Fiken uses 4-digit codes. Reskontro (subledger) accounts use format `1500:10001`.

### Assets (1xxx)

| Code | Name                   | Description                      |
| ---- | ---------------------- | -------------------------------- |
| 1070 | Utsatt skattefordel    | Deferred tax asset (konsernbidrag tax leg, loss receiver) |
| 1301 | Aksjer i datterselskap | Investment in subsidiary         |
| 1500 | Kundefordringer        | Accounts receivable              |
| 1560 | Konsernfordring        | Intercompany receivable          |
| 1920 | Bank (driftskonto)     | Main operating bank account      |
| 1921 | Bank (folio)           | Secondary bank / savings account |

### Liabilities (2xxx)

| Code | Name              | Description                                  |
| ---- | ----------------- | -------------------------------------------- |
| 2030 | Annen innskutt EK | Other paid-in equity — a DOWNSTREAM receiver books konsernbidrag (net) here |
| 2400 | Leverandørgjeld   | Accounts payable                             |
| 2500 | Betalbar skatt    | Tax payable                                  |
| 2700 | Utgående MVA      | Output VAT (what you owe)                    |
| 2710 | Inngående MVA     | Input VAT (what you can deduct)              |
| 2740 | Oppgjørskonto MVA | VAT settlement account                       |
| 2920 | Gjeld konsern     | Intercompany payable                         |

### Revenue (3xxx)

| Code | Name                | Description             |
| ---- | ------------------- | ----------------------- |
| 3000 | Salgsinntekt        | Sales revenue           |
| 3440 | Offentlige tilskudd | Public grants/subsidies |

### Cost of Goods (4xxx)

| Code | Name        | Description   |
| ---- | ----------- | ------------- |
| 4000 | Varekostnad | Cost of goods |

### Payroll (5xxx)

| Code | Name | Description |
| ---- | ---- | ----------- |
| 5000 | Lønn | Payroll     |

### Operating Expenses (6xxx–7xxx)

| Code | Name              | Description     |
| ---- | ----------------- | --------------- |
| 6300 | Kontorrekvisita   | Office supplies |
| 6900 | Telefon/internett | Phone/internet  |
| 7700 | Avskrivninger     | Depreciation    |

### Financial Items & Tax (8xxx)

| Code | Name                  | Description                                     |
| ---- | --------------------- | ----------------------------------------------- |
| 8301 | Betalbar skatt        | Tax expense (giver — zero if giving all profit) |
| 8320 | Endring utsatt skatt  | Deferred tax change (NOT for konsernbidrag)     |
| 8931 | Mottatt konsernbidrag | Group contribution received (income)            |
| 8935 | Avsatt konsernbidrag  | Group contribution given (expense)              |

---

## VAT/MVA Codes

⚠️ **The API has TWO separate VAT-code systems. Pick by endpoint — they are not interchangeable:**

1. **String `vatType`** — used on invoice / sales / purchase / offer / order-confirmation / credit-note / product / draft **lines**.
2. **Integer `debitVatCode` / `creditVatCode`** — used **only** on general **journal-entry** lines (`generalJournalEntries`).

Line amounts are **net** (before VAT) unless a schema documents otherwise (e.g. journal-entry credit lines carry gross).

### String `vatType` — Standard Types (most common)

| Code     | Rate | Description                                        |
| -------- | ---- | -------------------------------------------------- |
| `HIGH`   | 25%  | Standard rate — most goods and services            |
| `MEDIUM` | 15%  | Food and drink (næringsmidler)                     |
| `LOW`    | 12%  | Passenger transport, cinema, accommodation         |
| `NONE`   | 0%   | No VAT / inside system but zero-rated              |

### String `vatType` — Extended Types (sales)

Authoritative sales list from the spec (`invoiceishDraftLine` / `orderLine`): `NONE, HIGH, MEDIUM, RAW_FISH, LOW, EXEMPT_IMPORT_EXPORT, EXEMPT, OUTSIDE, EXEMPT_REVERSE`.

| Code                   | Rate   | Description                                          |
| ---------------------- | ------ | --------------------------------------------------- |
| `RAW_FISH`             | 11.11% | Raw fish (special Norwegian rate)                   |
| `EXEMPT`               | 0%     | Avgiftsfritt (zero-rated, inside the VAT system)    |
| `EXEMPT_IMPORT_EXPORT` | 0%     | Exempt import/export of goods                       |
| `OUTSIDE`              | 0%     | Outside the scope of VAT (utenfor avgiftsområdet)   |
| `EXEMPT_REVERSE`       | 0%     | Reverse-charge / omvendt avgiftsplikt               |

> ⚠️ There is **no `EXEMPT_IMPORT`** type — use `EXEMPT_IMPORT_EXPORT`. There is no `HIGH_DIRECT` for **sales**; it exists only for purchases (below).

### String `vatType` — Purchase-only types

Purchases (`orderLine` for purchases, `draftLineRequest`) accept extra values not valid for sales — use these for reverse charge, imported services, and basis-only postings:

`HIGH_DIRECT`, `HIGH_BASIS`, `MEDIUM_DIRECT`, `MEDIUM_BASIS`, `NONE_IMPORT_BASIS`, `HIGH_FOREIGN_SERVICE_DEDUCTIBLE`, `HIGH_FOREIGN_SERVICE_NONDEDUCTIBLE`, `LOW_FOREIGN_SERVICE_DEDUCTIBLE`, `LOW_FOREIGN_SERVICE_NONDEDUCTIBLE`, `HIGH_PURCHASE_OF_EMISSIONSTRADING_OR_GOLD_DEDUCTIBLE`, `HIGH_PURCHASE_OF_EMISSIONSTRADING_OR_GOLD_NONDEDUCTIBLE`.

### Integer VAT codes — journal entries only

`generalJournalEntries` lines use **integer** `debitVatCode` / `creditVatCode` (Sticos mva-koder convention), **not** the string types. For API postings the common case is **`0` (no VAT)** — konsernbidrag and most year-end adjustments are no-VAT. The 1-series are output/utgående codes, the 3-series are input/inngående:

| Numeric | ≈ Rate | Description               |
| ------- | ------ | ------------------------- |
| `0`     | —      | No VAT (most common here) |
| `1`     | 25%    | Output VAT (utgående)     |
| `3`     | 25%    | Input VAT (inngående)     |
| `11`    | 15%    | Output VAT, food          |
| `31`    | 15%    | Input VAT, food           |

The spec states Fiken's codes are based on Sticos mva-koder. For any code beyond `0`, confirm the exact number in Fiken's **"Mva kode"** selector while creating a *Fri postering* in the web UI before posting — wrong codes corrupt the MVA-melding.

---

## Norwegian Accounting Terms (Glossary)

| Norwegian            | English                    | Notes                               |
| -------------------- | -------------------------- | ----------------------------------- |
| Bilag                | Voucher / document         | Supporting document for a posting   |
| Bokføring            | Bookkeeping                | Recording transactions              |
| Driftsregnskap       | Operating accounts         |                                     |
| Fri postering        | Free/general journal entry | Manual posting via API              |
| Hovedbok             | General ledger             |                                     |
| Konsernbidrag        | Group contribution         | Tax-motivated intercompany transfer |
| Kontoplan            | Chart of accounts          |                                     |
| Kundefordringer      | Accounts receivable        | Account 1500                        |
| Leverandørgjeld      | Accounts payable           | Account 2400                        |
| MVA / Merverdiavgift | VAT / Value Added Tax      |                                     |
| MVA-melding          | VAT return                 | Filed via Altinn                    |
| Resultatregnskap     | Income statement / P&L     |                                     |
| Reskontro            | Subledger                  | Format: 1500:10001                  |
| Saldobalanse         | Trial balance              |                                     |
| Skattemelding        | Tax return                 | Filed via Altinn                    |
| Årsregnskap          | Annual accounts            | Must be filed with Brønnøysund      |
| Øre                  | Cent (1/100 of NOK)        | All API amounts in øre              |

---

## Fiscal Year Conventions

- Norwegian fiscal year = calendar year (1 Jan – 31 Dec) for most companies
- Konsernbidrag and year-end entries are dated **31.12** of the fiscal year
- Annual accounts must be filed with Brønnøysundregistrene
- Skattemelding (tax return) deadline: typically 31 May
- Konsernbidrag must be decided by the board BEFORE annual accounts are filed (before 30 June)
