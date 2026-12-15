# ILS Mock Service: Design Pack

Everything needed to design and build a fake ILS (ILSmart) SOAP service for a demo app
(a Gradio app in a separate repo). The fake service answers four read-only ILS part
operations from a small fake parts database, so the app can be built
and shown without real ILS calls, credentials or real supplier data.

This folder is a spec, not code. Copy it into the other repo and build from it.

## Why

- Real ILS calls need a paid account and credentials, and they return real supplier
  names and contacts that must not appear in a class demo.
- A fake service with the same request and response shape lets the app use a real SOAP
  client. Pointing the client at the real ILS URL later is a config change.
- Fixed fake data makes every demo run the same, and the data is designed to show the
  quirks real ILS data has (quantities like `RQST`, duplicate vendors, free text in
  part-number fields).

## Goals

- Answer `GetPartsAvailability`, `GetPartInventorySummary`, `GetPartListing` and
  `IsPartAvailable` over SOAP 1.1, with responses shaped like real ILS responses.
- Serve 25 part numbers and 10 vendors (plus our own fake company) from the CSV files in
  `data/`.
- Derive all four operations from one listings table, so their answers always agree.
- Check a fake login and per-account permissions, and answer with ILS-style faults.

## Non-goals

- The other 64 ILS operations (RFQs, quotes, pricing, statistics).
- Being a faithful copy of ILS behavior that was never observed. Where real behavior is
  unknown, the spec says so and makes a simple choice.
- Writing data: the fake database is read-only.

## Must not happen

- Real ILS data in the repo: no real company names, contacts, CAGE codes, customer part
  numbers or captured ILS responses. Everything in this folder is invented.
- Real credentials anywhere in the repo. Passwords come from environment variables.
- Presenting the mock as an official ILS product. Call it an "ILS-style mock service".

## Files

| File | What it holds |
| --- | --- |
| `SERVICE_CONTRACT.md` | Endpoint, SOAP envelope, login, faults, HTTP behavior, XML conventions |
| `OPERATIONS.md` | The four operations: request fields, response fields, how each is built from the data |
| `DATA_MODEL.md` | The fake database: tables, columns, the cast of vendors and part numbers, rules for adding data |
| `data/companies.csv` | 12 company rows: our own company, 10 vendors, and one vendor's second contact |
| `data/listings.csv` | 96 listings: one row per vendor offer of a part |
| `data/part_numbers.csv` | The 25 part numbers and what each one demonstrates |
| `data/accounts.csv` | 2 fake logins and the operations each may call |
| `samples/requests/` | Example SOAP requests, one per operation |
| `samples/responses/` | Expected responses built from the CSVs, including faults and empty results |

## How the samples relate to the data

Every file in `samples/responses/` was built from the CSVs with the rules in
`OPERATIONS.md`. They are the expected output, so they work as acceptance tests: the mock
is right when it returns the same XML (ignoring whitespace) for the same request. If you
change the data, regenerate or hand-edit the affected samples.

| Sample | Request |
| --- | --- |
| `GetPartsAvailability_MS21042L3.xml` | Availability, no condition filter (10 listings) |
| `GetPartsAvailability_MS21042L3_NE.xml` | Same with `ConditionCodes` NE: the NS listing drops out (9 listings). Request: `requests/GetPartsAvailability_conditions.xml` |
| `GetPartsAvailability_DM1001-01.xml` | Includes a listing found through its alternate PN |
| `GetPartsAvailability_MS9068-012.xml` | Part with no listings: empty result |
| `GetPartInventorySummary_MS21042L3.xml` | Grouping: 10 listings become 4 summary rows |
| `GetPartInventorySummary_DM3300-12.xml` | A description variant splits the summary; 99999 is summed as a number |
| `GetPartListing_MS21042L3.xml` | Our own listing for a part we stock |
| `GetPartListing_AN960C10L.xml` | Our own listing for a part we don't stock: empty result |
| `IsPartAvailable_MS21042L3.xml` / `_MS9068-012.xml` | `true` / `false` |
| `Fault_AuthorizationFailure.xml` | `DEMO02` calling `GetPartsAvailability` |
| `Fault_AuthenticationFailure_INVENTED.xml` | Wrong password. Invented: real ILS behavior unknown |

## Where this came from

The request and response shapes were copied from real ILS responses captured in 2026-09
and 2026-10, with every value replaced. Statements marked
"Observed" in these docs come from those captures. The public service description
(WSDL, 68 operations) is
at `https://secure.ilsmart.com/services/v1/soap11?wsdl`; it is ILS's document, so link to
it rather than copying it into the repo.

## Watch out for Excel

Part numbers like `MS24665-132` or `AN3-5A` can turn into dates or numbers if a CSV is
opened and saved in Excel. Edit the CSVs in a text editor, and read every column as text
(for pandas: `dtype=str, keep_default_na=False`).
