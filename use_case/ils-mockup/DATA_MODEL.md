# Data Model

The fake ILS database: four CSV files in `data/`. All names, codes, addresses, emails
and phone numbers are invented.

## Tables

```
accounts.csv ──company_id──> companies.csv <──company_id── listings.csv
                                                                 │
part_numbers.csv  (catalog of the 25 PNs and what each shows; not used to answer requests)
```

Read every column as text. Blank means "no value" and becomes nil or an empty element in
the XML as `OPERATIONS.md` describes.

### companies.csv

One row per ILS company record. Real ILS can return the same company more than once with
a different `Id` and contact (one record per branch or desk), so a vendor can have more
than one row: `F001` and `F011` are both "Alpha Demo Aerospace", same CAGE, different
contacts.

| Column | Example | Notes |
| --- | --- | --- |
| `company_id` | `F001` | ILS company `Id`. Alphanumeric in real ILS too |
| `name` | `Alpha Demo Aerospace` | |
| `cage` | `FK001` | Blank for 4 of 12 rows (real ILS: about 45%). Fake codes start with `FK`, a pattern no real US CAGE code has (those start and end with a digit) |
| `accredited_vendor_level` | `AVP` | `AVP`, `AVG` or blank |
| `additional_info` | `24/7 AOG desk` | Free text. One row holds a phone and email on purpose: real vendors do this, and clients must not parse contacts from it |
| `address1`, `city`, `state_province`, `postal_code`, `country` | | `state_province` blank outside US and Canada |
| `phone_country_code` | `1` | Used for every phone and fax of the row |
| `rfq_contact_id`, `_name`, `_title`, `_email`, `_phone`, `_fax` | | Always filled (fax optional). Becomes `PartsRfqContact` |
| `sales_contact_id`, `_name`, `_title`, `_email`, `_phone` | | Optional. Becomes `SalesContact`, nil when `sales_contact_id` is blank |
| `is_own_company` | `true` | Exactly one row: `F000` Demo Air Parts, the company the demo user works for |

Emails use `example.com` domains; phone numbers use the 555-01xx range reserved for
fiction.

### listings.csv

One row per vendor offer of a part: the base table for every operation.

| Column | Example | Notes |
| --- | --- | --- |
| `listing_id` | `L001` | Sort key for results |
| `company_id` | `F001` | Must exist in `companies.csv` |
| `part_number` | `MS21042L3` | As the vendor typed it: dash variants (`MS21042-L3`, `AN35A`) are separate rows on purpose |
| `alternate_part_number` | `DM1001-01` | Optional. Either an alternate PN (searchable) or vendor free text (`B737`, `STOCK W/OEM 8130`, `PARTS UNIT`, `SHELF LIFE 2031`) |
| `description` | `NUT, SELF-LOCKING` | As the vendor typed it. Spelling and spacing vary on purpose |
| `condition_code` | `NE` | `NE` new, `NS` new surplus, `OH` overhauled, `SV` serviceable, `AR` as removed |
| `quantity` | `250` | Text: a whole number, `RQST`, `M-REP`, `MFG`, or the `99999` placeholder |
| `is_m_listing` | `false` | `true` only on the two `MFG` rows. ILS doesn't document the flag; tying it to `MFG` is a guess |

### accounts.csv

Fake logins.

| Column | Example | Notes |
| --- | --- | --- |
| `user_id` | `DEMO01` | Sent as `UserId` |
| `password_env_var` | `ILS_MOCK_PASSWORD_DEMO01` | Name of the environment variable holding the password. No password is stored in the repo |
| `company_id` | `F000` | Whose listings `GetPartListing` returns |
| `allowed_operations` | `GetPartsAvailability;IsPartAvailable` | Separated by `;`. Anything else gets `AuthorizationFailure` |

`DEMO01` may call all four operations. `DEMO02` may call only `GetPartInventorySummary`
and `IsPartAvailable`, to show the permission fault (real ILS accounts differ in the same
way).

### part_numbers.csv

The catalog: each PN, its description, whether it is a real standard-hardware number or
a fictional one, and what it demonstrates. Use it for the demo script and the app's PN
picker. The service doesn't need it to answer requests; a PN with no listings
(`MS9068-012`) is simply a PN with no rows in `listings.csv`.

## The cast

### Companies

| Id | Name | CAGE | Role in the demo |
| --- | --- | --- | --- |
| F000 | Demo Air Parts | FK000 | **Our own company.** Appears in results like any vendor |
| F001 | Alpha Demo Aerospace | FK001 | Big distributor, AVP |
| F011 | Alpha Demo Aerospace | FK001 | Same company, second contact (hardware desk) |
| F002 | Bravo Demo Aviation | none | UK. Free text in alternate PNs, contact details in `additional_info`, some RQST |
| F003 | Charlie Demo Supply | FK003 | AVG level. Uses its own description spellings |
| F004 | Delta Demo Components | none | Canada, no accreditation, no sales contact |
| F005 | Echo Demo Aero | FK005 | Netherlands. Lists one part three times with different alternates |
| F006 | Foxtrot Demo Parts | FK006 | Broker: mostly `M-REP` |
| F007 | Golf Demo Hardware | FK007 | Bulk hardware: very large quantities, a `99999` placeholder, a dash-variant PN |
| F008 | Hotel Demo Rotables | none | Singapore. Overhauled / serviceable / as-removed units |
| F009 | India Demo Manufacturing Rep | FK009 | Only `MFG` listings |
| F010 | Juliet Demo Aerospace | none | UK. Lists `DM1001-02` with `DM1001-01` as its alternate |

That is 10 vendors plus our own company, in 12 rows.

### Part numbers

15 standard-hardware PNs (public MS / NAS / AN numbers) and 10 fictional `DM…` PNs for
rotable-style parts. Descriptions are illustrative, not engineering data. The
`demonstrates` column of `part_numbers.csv` says what each one is for. Highlights:

| PN | Use it to show |
| --- | --- |
| `MS21042L3` | The busy part: 10 listings, every quirk at once |
| `MS9068-012` | No results at all |
| `NAS1611-012` | Listed, but nobody has stock |
| `MS35206-245` | Only our own stock |
| `AN3-5A` | Search with or without dashes |
| `DM1001-01` | A listing found through its alternate PN |
| `DM9015-4` | One vendor, three listings |
| `DM3300-12` | Summary rows that don't match vendor count |

## Data rules

When adding or changing rows:

- Keep everything invented. Never paste rows from a real ILS response.
- Every `listings.company_id` must exist in `companies.csv`; every `accounts.company_id`
  too.
- `condition_code` is one of `NE`, `NS`, `OH`, `SV`, `AR`.
- `quantity` is a whole number or one of `RQST`, `M-REP`, `MFG`.
- Exactly one company has `is_own_company` = `true`, and the accounts point at it.
- Fake CAGE codes start with `FK`; emails end in `example.com`; phones are 555-01xx.
- After a change, check the samples in `samples/responses/` that use the changed PN.

## Sizes

12 company rows, 96 listings, 25 PNs (24 with listings), 2 accounts. Easily small
enough to load into memory at startup; a database is optional.
