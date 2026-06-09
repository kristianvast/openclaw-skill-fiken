# Fiken Workflows Reference

Detailed workflow patterns for complex accounting operations via the Fiken API v2.

## 1. Konsernbidrag (Group Contributions)

Konsernbidrag is a tax-motivated transfer between Norwegian AS companies in a group (>90% ownership). The parent gives profit to the subsidiary (or vice versa) to equalize taxable results across the group.

**⚠️ Decide these THREE things before booking — the accounts depend on all three:**

1. **Direction** (who owns whom?) picks the net 78% leg: upstream (subsidiary → parent) giver → **8935**, receiver → **8931** (income); downstream (parent → subsidiary) giver → **1301** (investment), receiver → **2030** (equity).
2. **Each party's tax position** picks the 22% leg: owes current tax → **2500**; uses tax losses (deferred tax asset) → **1070**.
3. **The gross amount** — a board decision on distributable equity. The API does NOT compute it; the agent must be given the figure.

The intercompany accounts (giver **2920** / receiver **1560**) always carry the **gross**, and the **skattemelding always reports gross**. This is direction-sensitive and high-stakes — confirm the treatment with your revisor.

### Account Mapping

| Account | Name                   | Role                                                                     |
| ------- | ---------------------- | ------------------------------------------------------------------------ |
| 8935    | Avsatt konsernbidrag   | Giver — etter-skatt expense (gross × 78%); standard / upstream case      |
| 8931    | Mottatt konsernbidrag  | Receiver, **upstream** — income (gross × 78%)                            |
| 2030    | Annen innskutt EK      | Receiver, **downstream** — equity contribution (gross × 78%)            |
| 2500    | Betalbar skatt         | Tax leg (gross × 22%) — party that owes/saves current tax                |
| 1070    | Utsatt skattefordel    | Tax leg (gross × 22%) — party that uses tax losses (deferred tax asset)  |
| 1560    | Konsernfordring        | Intercompany receivable (receiver) — **gross**                          |
| 2920    | Gjeld konsern          | Intercompany payable (giver) — **gross**                                |
| 1301    | Aksjer i datterselskap | Investment — usually unchanged, but a **downstream giver** may capitalise here (cost method) |
| 8301    | Betalbar skatt         | Tax expense line (giver — zero if giving away all profit)                |

### Tax Effect (etter-skatt method per official Fiken hjelp)

Per [official Fiken documentation](https://hjelp.fiken.no/konsernbidrag): "Legg inn totalbeløpet som er avgitt på konto 2920, og fordel beløpet for skatt og resten av beløpet på konto 8935 og 2500."

Konsernbidrag is posted using the **etter-skatt method with explicit 78/22 split** in the journal entry. Account names 8931/8935 are literally "etter skatt" — the amount on these accounts is the after-tax amount, NOT the gross. The 22% tax effect is booked explicitly in the same bilag.

For konsernbidrag amount G (gross):
- Etter-skatt amount = G × 78% = G × (1 - 0.22)
- Tax effect amount = G × 22%

### Journal Entry Patterns

**Giver — avgiver (parent company posting konsernbidrag expense):**

```bash
# Example: G = 263,400 NOK
# Etter-skatt = 263,400 × 0.78 = 205,452 → 20,545,200 øre
# Tax effect = 263,400 × 0.22 = 57,948 → 5,794,800 øre
# Gross = 263,400 → 26,340,000 øre
curl -s -X POST "https://api.fiken.no/api/v2/companies/$FIKEN_COMPANY/generalJournalEntries" \
  -H "Authorization: Bearer $FIKEN_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "description": "Konsernbidrag 2025 — avgitt til [datterselskap] (etter skatt-metode)",
    "journalEntries": [
      {
        "description": "Konsernbidrag 2025 — avgitt til [datterselskap] (etter skatt-metode)",
        "date": "2025-12-31",
        "lines": [
          {"debitAccount": "8935", "debitVatCode": 0, "amount": 20545200},
          {"debitAccount": "2500", "debitVatCode": 0, "amount": 5794800},
          {"creditAccount": "2920", "creditVatCode": 0, "amount": 26340000}
        ]
      }
    ]
  }'
```

The 8935 line records the etter-skatt expense (reducing equity). The 2500 line reduces tax payable by 22% of gross (reflecting the tax saving from konsernbidrag deductibility). The 2920 line records the gross intercompany obligation. **This 8935 pattern is the UPSTREAM giver** (a subsidiary giving up to its parent).

**Giver — downstream (parent → subsidiary): increase investment, NOT expense:**

A parent giving konsernbidrag DOWN to a subsidiary does not expense it — per NRS 17 it **increases the investment cost (1301) at the net (78%) amount**, with no P&L hit. (For this group, a Vastveit Holdings → Agrointel contribution would be downstream.)

```bash
# Parent → subsidiary: debit 1301 (net 78%), debit 2500 (tax 22%), credit 2920 (gross)
curl -s -X POST "https://api.fiken.no/api/v2/companies/$FIKEN_COMPANY/generalJournalEntries" \
  -H "Authorization: Bearer $FIKEN_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "description": "Konsernbidrag 2025 — avgitt til [datterselskap], økt anskaffelseskost",
    "journalEntries": [
      {
        "description": "Konsernbidrag 2025 — avgitt til [datterselskap], økt anskaffelseskost",
        "date": "2025-12-31",
        "lines": [
          {"debitAccount": "1301", "debitVatCode": 0, "amount": 20545200},
          {"debitAccount": "2500", "debitVatCode": 0, "amount": 5794800},
          {"creditAccount": "2920", "creditVatCode": 0, "amount": 26340000}
        ]
      }
    ]
  }'
```

⚠️ If the subsidiary is loss-making and the contribution merely covers losses (recoverable value does not rise), the parent may have to **impair (nedskrive)** the investment instead of capitalising it — confirm with revisor.

**Receiver — mottaker med overskudd (subsidiary with profit):**

```bash
# Upstream (subsidiary → parent): parent receives as INCOME.
# 1560 debit (gross), 8931 credit (etter-skatt 78%), 2500 credit (tax 22%, more tax owed).
curl -s -X POST "https://api.fiken.no/api/v2/companies/$FIKEN_COMPANY/generalJournalEntries" \
  -H "Authorization: Bearer $FIKEN_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "description": "Konsernbidrag 2025 — mottatt fra [datterselskap] (etter skatt-metode)",
    "journalEntries": [
      {
        "description": "Konsernbidrag 2025 — mottatt fra [datterselskap] (etter skatt-metode)",
        "date": "2025-12-31",
        "lines": [
          {"debitAccount": "1560", "debitVatCode": 0, "amount": 26340000},
          {"creditAccount": "8931", "creditVatCode": 0, "amount": 20545200},
          {"creditAccount": "2500", "creditVatCode": 0, "amount": 5794800}
        ]
      }
    ]
  }'
```

**Receiver — mottaker med underskudd, small foretak (subsidiary with loss, no utsatt skattefordel booked):**

If the receiver is loss-making and does not book utsatt skattefordel (typical for small foretak), the tax effect is implicit in the loss carry-forward reduction. Post only the gross:

```bash
curl -s -X POST "https://api.fiken.no/api/v2/companies/$FIKEN_COMPANY/generalJournalEntries" \
  -H "Authorization: Bearer $FIKEN_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "description": "Konsernbidrag 2025 — mottatt fra [morselskap]",
    "journalEntries": [
      {
        "description": "Konsernbidrag 2025 — mottatt fra [morselskap]",
        "date": "2025-12-31",
        "lines": [
          {"debitAccount": "1560", "debitVatCode": 0, "amount": 26340000},
          {"creditAccount": "8931", "creditVatCode": 0, "amount": 26340000}
        ]
      }
    ]
  }'
```

**Receiver — mottaker med underskudd, utsatt skattefordel booked (medium/large foretak):**

If utsatt skattefordel (account 1070) is booked, reduce it by the tax effect:

```bash
curl -s -X POST "https://api.fiken.no/api/v2/companies/$FIKEN_COMPANY/generalJournalEntries" \
  -H "Authorization: Bearer $FIKEN_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "description": "Konsernbidrag 2025 — mottatt fra [morselskap], underskudd (etter skatt-metode)",
    "journalEntries": [
      {
        "description": "Konsernbidrag 2025 — mottatt fra [morselskap], underskudd (etter skatt-metode)",
        "date": "2025-12-31",
        "lines": [
          {"debitAccount": "1560", "debitVatCode": 0, "amount": 26340000},
          {"creditAccount": "8931", "creditVatCode": 0, "amount": 20545200},
          {"creditAccount": "1070", "creditVatCode": 0, "amount": 5794800}
        ]
      }
    ]
  }'
```

**Receiver — downstream (parent → subsidiary): equity, NOT income:**

When a subsidiary receives konsernbidrag from its parent, it is a capital contribution from the owner — book the etter-skatt amount to **equity (2030)**, not income (8931). The 22% tax leg still follows the subsidiary's own tax position (2500 if it owes tax, 1070 if it covers it with losses). Example (profitable subsidiary, so the tax leg is 2500):

```bash
curl -s -X POST "https://api.fiken.no/api/v2/companies/$FIKEN_COMPANY/generalJournalEntries" \
  -H "Authorization: Bearer $FIKEN_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "description": "Konsernbidrag 2025 — mottatt fra [morselskap], ført mot egenkapital",
    "journalEntries": [
      {
        "description": "Konsernbidrag 2025 — mottatt fra [morselskap], ført mot egenkapital",
        "date": "2025-12-31",
        "lines": [
          {"debitAccount": "1560", "debitVatCode": 0, "amount": 26340000},
          {"creditAccount": "2030", "creditVatCode": 0, "amount": 20545200},
          {"creditAccount": "2500", "creditVatCode": 0, "amount": 5794800}
        ]
      }
    ]
  }'
```

### Critical: Interaction with Fiken Auto-Årsavslutning

Fiken's auto-årsavslutning (Annet → Årsavslutning) does NOT automatically deduct konsernbidrag from taxable income — per Fiken hjelp:
> "Årsavslutningen i Fiken tar ikke hensyn til konsernbidraget, da dette må legges inn manuelt i skattemeldingen."

If auto-årsavslutning has already been run BEFORE posting the konsernbidrag bilag, it will have computed tax on the gross profit (or partial konsernbidrag deduction if user had entered something in Skattemelding-UI). The 78/22 split bilag then adjusts 2500 manually. To avoid double-counting:

1. Reverse the auto-årsavslutning bilag (typically called "Årsavslutning - bokføring av beregnet skatt")
2. Post the 78/22 konsernbidrag bilag (which manually handles tax effect)
3. Skattemelding-UI: declare gross konsernbidrag (always brutto per Skatteetaten)
4. Re-run auto-årsavslutning AFTER Skattemelding update — it will now reflect post-konsernbidrag tax correctly

ALWAYS verify final 2500/8301 balances match the expected post-konsernbidrag tax: `(profit - konsernbidrag) × 22%`.

Note: The intercompany receivable (1560) and payable (2920) are settled when the actual bank transfer happens — that's a separate payment posting, not part of the konsernbidrag journal entry. If cash was paid in advance (during the year), use 1560/2920 directly for konsernbidrag-related lines (reducing existing balances rather than creating new ones).

### Verification Checklist

```bash
# Verify konsernbidrag balances for both companies
# ⚠️ Use individual account lookups — page=0&pageSize=100 will MISS 89xx accounts
for ACCT in 8935 8931 2500 8301 1560 2920 1301 1070; do
  curl -s "https://api.fiken.no/api/v2/companies/$FIKEN_COMPANY/accountBalances/$ACCT?date=2025-12-31" \
    -H "Authorization: Bearer $FIKEN_API_TOKEN" \
    | jq '{code, name, balance}'
  sleep 0.3
done
```

Run for EACH company, then verify:

- ✅ Giver's net leg = gross × 78%: **upstream** giver → on **8935** (etter-skatt expense); **downstream** giver → on **1301** (increased investment). Receiver's net leg = gross × 78%: **upstream** receiver → **8931** income (or = gross for a loss receiver without 1070); **downstream** receiver → **2030** equity.
- ✅ Tax leg = gross × 22% on 2500 (party that owes/saves current tax) OR 1070 (party that consumes a deferred tax asset).
- ✅ Intercompany 1560 (receiver) = 2920 (giver) — nets to zero after settlement. If cash was paid in advance, residual reflects net intercompany position.
- ✅ 1301: unchanged for an **upstream-receiver** parent; but for a **downstream giver** it should have INCREASED by the net (78%) amount — don't flag that as an error.
- ✅ Final 2500 = `(profit - konsernbidrag) × 22%` for giver. If not, auto-årsavslutning may have double-counted.
- ⚠️ Check if giver has negative EK after konsernbidrag — legal but board must be aware
- ⚠️ Reconcile mor/datter: giver's 8935 absolute amount should match receiver's 8931 + receiver's tax line (1070 or 2500) — both sides should sum to the same gross amount.

### Common Mistakes

- Do NOT post gross amount to 8935/8931 — they are named "etter skatt" and per Fiken hjelp must contain the etter-skatt amount (gross × 78%). Use 2920/1560 for the gross intercompany balance.
- Account 2030 (Annen innskutt EK) IS used — by a **downstream** receiver (a subsidiary receiving from its parent books the net amount as a capital contribution to 2030, not as income). Only an **upstream** receiver (a parent receiving from its subsidiary) books income to 8931. Don't blanket-forbid 2030.
- Don't conflate the two receiver axes: **direction** picks the 78% leg (upstream → 8931 income / downstream → 2030 equity); the receiver's **own tax position** picks the 22% leg (owes current tax → 2500 / covers it with losses → 1070). A profitable downstream subsidiary still uses 2500, not 1070.
- Do NOT post to 8320 (Endring utsatt skatt) — konsernbidrag affects betalbar skatt (2500) or utsatt skattefordel (1070), not utsatt skatt cost
- For an **upstream** contribution the giver uses 8935 and 1301 stays at investment value — but a **downstream** giver (parent→subsidiary) may instead capitalise the contribution into the investment account (13xx) under the cost method, so "never touch 1301" is not absolute. Confirm with revisor.
- Do NOT use 80/20 split — the correct Norwegian tax rate is 22%, giving a 78/22 split
- Do NOT both use 78/22 split AND let Fiken auto-årsavslutning calc full pre-konsernbidrag tax — that double-counts. Reverse auto-årsavslutning first, post 78/22 split, then re-run auto-årsavslutning AFTER Skattemelding-UI update.
- Always date the journal entry 31.12 of the fiscal year, even if the bank transfer happens in January
- Do NOT query accountBalances with `page=0&pageSize=100` for verification — use the single-account endpoint
- Always also update Skattemelding-UI with the gross konsernbidrag — Fiken årsavslutning does NOT pick up the bilag automatically per Fiken hjelp.

### Timing

Konsernbidrag must be decided by the board BEFORE annual accounts are filed (typically before 30 June for calendar-year companies). The journal entry date is always 31.12 of the fiscal year.

---

## 2. Skattemelding Prep (Tax Filing Readiness)

Step-by-step checklist to verify accounts are ready for skattemelding (tax return).

1. **Verify konsernbidrag** (if multi-company) — run the verification checklist from section 1 above
2. **Check all account balances** — use non-zero balance query:
   ```bash
   curl -s "https://api.fiken.no/api/v2/companies/$FIKEN_COMPANY/accountBalances?date=2025-12-31&page=0&pageSize=100" \
     -H "Authorization: Bearer $FIKEN_API_TOKEN" | jq '[.[] | select(.balance != 0) | {code, name, balance}]'
   ```
   ⚠️ Check `Fiken-Api-Page-Count` header — if >1, use `fromAccount`/`toAccount` ranges to get all data.
3. **Reconcile bank** — ⚠️ `bankAccounts` returns NO live balance field (only `reconciledBalance`/`reconciledDate`). Get the Fiken **ledger** balance from `accountBalances` using each bank account's `accountCode`:
   ```bash
   # 1) List bank accounts to get their accountCode (e.g. 1920:10001)
   curl -s "https://api.fiken.no/api/v2/companies/$FIKEN_COMPANY/bankAccounts?page=0&pageSize=100" \
     -H "Authorization: Bearer $FIKEN_API_TOKEN" | jq '.[] | {name, accountCode, reconciledBalance, reconciledDate}'
   # 2) Ledger balance per bank account (use the accountCode from step 1):
   curl -s "https://api.fiken.no/api/v2/companies/$FIKEN_COMPANY/accountBalances/1920:10001?date=2025-12-31" \
     -H "Authorization: Bearer $FIKEN_API_TOKEN" | jq '{code, name, balance}'
   ```
   (Fiken's own bank-fed balances are exposed separately at `/bankBalances` → `amount`.) Ask the user to confirm each balance matches their bank statement.
4. **Check MVA status** — see MVA Status Check section below
5. **Verify no stale intercompany balances** — 1560/2920 should be zero if all payments settled
6. **Check for negative EK** — if total equity < 0, flag for board awareness
7. **Confirm all invoices accounted for** — check for unpaid invoices that should be written off or followed up

After running through this checklist, tell the user: "Regnskapet er klart for skattemeldingen" or flag any issues found.

---

## 3. Multi-company Reconciliation

```bash
# Run for EACH company, compare results:
FIKEN_COMPANY="company-a-slug"
for ACCT in 1560 2920 1301 2500; do
  curl -s "https://api.fiken.no/api/v2/companies/$FIKEN_COMPANY/accountBalances/$ACCT?date=2025-12-31" \
    -H "Authorization: Bearer $FIKEN_API_TOKEN" \
    | jq '{code, name, balance}'
  sleep 0.3
done
```

Verification rules:

- Company A's 1560 (receivable) should equal Company B's 2920 (payable) in absolute value
- 1301 should equal original share capital investment (e.g. 30,000 NOK = 3000000 øre)
- If balances don't match, check for unposted payments or timing differences

Note: Always check BOTH driftskonto AND folio accounts — companies may have multiple bank accounts.

---

## 4. MVA Status Check

```bash
# Check MVA-related account balances (2700-2799)
curl -s "https://api.fiken.no/api/v2/companies/$FIKEN_COMPANY/accountBalances?date=$(date +%Y-%m-%d)&fromAccount=2700&toAccount=2799&pageSize=100" \
  -H "Authorization: Bearer $FIKEN_API_TOKEN" \
  | jq '[.[] | select(.balance != 0) | {code, name, balance}]'
```

Key accounts:

- 2700 = Utgående MVA (output VAT — what you owe)
- 2710 = Inngående MVA (input VAT — what you can deduct)
- 2740 = Oppgjørskonto MVA (settlement account)

Netto MVA å betale = 2700 + 2710 (2710 is typically negative/debit). Report this to the user.

Note: MVA-melding (VAT return) must be filed via Fiken UI or Altinn — the API cannot submit VAT returns. But you CAN verify the numbers are correct before the user files.
