# Operations

The four operations, how each request is read, and how each response is built from the
fake database (`DATA_MODEL.md`). Marks as in `SERVICE_CONTRACT.md`: **Observed** = seen
in real ILS responses; **Mock choice** = decided for the mock.

## One table, four views

Everything is derived from `listings.csv` (joined to `companies.csv`):

```
listings ──┬─ GetPartsAvailability    the matching listings, one block per listing, with the company
           ├─ GetPartInventorySummary the matching listings grouped by (PN, alternate PN, description), qty per condition, no company
           ├─ GetPartListing          the account's own company's listings for the PN
           └─ IsPartAvailable         true if any listing matches
```

Nothing is stored twice, so the four answers can never disagree.

## Part-number matching

Used by every operation.

1. **Normalize** both the searched PN and the stored PN: upper case, then remove every
   character that is not a letter or digit. `ms21042-l3`, `MS21042L3` and `MS 21042 L3`
   all become `MS21042L3`. (Mock choice. Real ILS clearly matches across dashes: a search
   for a dashed PN returned listings typed with fewer dashes and with none. Its exact rule
   is unknown.)
2. A listing **matches** when the normalized search equals its normalized
   `part_number` **or** its normalized `alternate_part_number`. (Mock choice, based on
   real results that included listings under other part numbers.) Free text in the
   alternate field (`B737`, `PARTS UNIT`) simply never matches a search.
3. Results come back in `listing_id` order. (Mock choice. Real ILS ordering is unknown.)

`GetPartListing` is the exception: it matches on `part_number` only.

## Validation (all four operations)

| Input | Result |
| --- | --- |
| `PartNumber` missing, empty or only spaces | Fault `InvalidFieldValue`, `SubType` `Required`, message `PartNumber cannot be empty. Value provided: ''` (Mock choice; message format follows observed faults) |
| `PartNumber` that matches nothing | Not an error: empty result, `IsAvailable` false |

---

## GetPartsAvailability

The supplier grid: who offers the part, in what condition and quantity, and who to
contact.

### Request

| Field | Type | Mock behavior |
| --- | --- | --- |
| `ConditionCodes` | list of `<arr:string>` | If it has values, keep only listings with one of those condition codes. Empty or missing: all conditions. (Mock choice. We don't know whether real ILS filters on this.) |
| `Location` | string | Ignored |
| `PartNumber` | string | Searched as above |
| `Password` | string | Login |
| `Quantity` | int | Ignored (clients send `0`) |
| `UseMcrlXref` | boolean | Ignored |
| `UsePmaXref` | boolean | Ignored |
| `UserId` | string | Login |

### Response

`Body` → `Faults`, `PartListings` → one `PartListings` element **per matching listing**,
each holding one `Company` and a `Parts` list with exactly one `PartSearchResult`.
(Observed: always one part per block, and a company with two listings appears in two
blocks.)

`Company` fields, in this order:

| Element | Source | When blank |
| --- | --- | --- |
| `AccreditedVendorLevel` | `companies.accredited_vendor_level` (`AVP`, `AVG` or blank) | empty element |
| `AdditionalInfo` | `companies.additional_info` | empty element |
| `CompanyAddress` | `Address1`, `Address2`, `City`, `Country`, `PostalCode`, `StateProvince` | `Address2` is always nil; `StateProvince` nil when blank |
| `Id` | `companies.company_id` | never blank |
| `MrosRfqContact` | none | always nil (Observed: nil on every real row) |
| `Name` | `companies.name` | never blank |
| `PartsRfqContact` | `rfq_contact_*` columns | always present (Observed) |
| `SalesContact` | `sales_contact_*` columns | nil when `sales_contact_id` is blank (Observed: often nil) |
| `SupplierCAGE` | `companies.cage` | nil (Observed: often nil) |

Contact (`PartsRfqContact`, `SalesContact`) fields, in this order: `CompanyId`,
`ContactId`, `Email`, `Fax` (`CountryCallingCode`, `PhoneNumber`; the whole `Fax` is nil
when there is no fax number), `Name`, `Phone` (`CountryCallingCode`, `Extension` always
nil, `PhoneNumber`), `Title`. The sales contact has no fax column, so its `Fax` is
always nil.

`PartSearchResult` fields, in this order:

| Element | Source | Notes |
| --- | --- | --- |
| `AlternatePartNumber` | `listings.alternate_part_number` | nil when blank |
| `ConditionCode` | `listings.condition_code` | `NE`, `NS`, `OH`, `SV`, `AR` |
| `Description` | `listings.description` | as stored, spacing included |
| `IsGListing` | none | always nil (Observed) |
| `IsMListing` | `listings.is_m_listing` | `true` / `false`. Meaning not documented by ILS |
| `IsPreferredVendor` | none | always `false` (Observed) |
| `Maker` | none | always an empty element (Observed) |
| `Model` | none | always an empty element (Observed) |
| `PartEntered` | the request's `PartNumber`, exactly as sent | Observed |
| `PartNumber` | `listings.part_number` | can differ from the search (dash variant, alternate match) |
| `Quantity` | `listings.quantity` | **a string**: a number, or `RQST`, `M-REP`, `MFG` |
| `SearchPartId` | none | always `01` (Observed for single-PN searches) |

Our own company's listings are included, like in real ILS. Clients that measure
competing supply should drop them by CAGE (`FK000`).

Samples: `GetPartsAvailability_MS21042L3.xml`, `_MS21042L3_NE.xml` (filtered),
`_DM1001-01.xml` (alternate match), `_MS9068-012.xml` (empty).

---

## GetPartInventorySummary

A small, cheap snapshot: total market quantity per condition, without companies.

### Request

`PartNumber`, `Password`, `UserId`.

### Response

`Body` → `Faults`, `PartInventorySummaryResults` → `PartInventorySummaryResult` rows.

**How rows are built** (Observed):

1. Take the matching listings (same matching as availability, no condition filter).
2. Group them by (`part_number`, `alternate_part_number`, description with runs of spaces
   collapsed to one). Companies are dropped. Listings from different vendors with the
   same description merge into one row.
3. In each group, add up `quantity` per condition. A quantity that is not a whole number
   (`RQST`, `M-REP`, `MFG`) counts as 0, so a group can be all zeros. `99999` is a number
   and is added as is (mock choice; real ILS most likely does the same, so `99999` inflates
   totals there too).
4. Rows come out in order of each group's first listing.

Fields, in this order (alphabetical, so `ARQuantity` comes before `AltPartNumber`):

| Element | Value |
| --- | --- |
| `ARQuantity` | total AR, as a string |
| `AltPartNumber` | the group's alternate PN; an **empty element** (not nil) when blank (Observed) |
| `Description` | the group's description, spaces collapsed |
| `NEQuantity` | total NE |
| `NSQuantity` | total NS |
| `OHQuantity` | total OH |
| `PartNumber` | the group's part number |
| `SVQuantity` | total SV |

**The row count is not the number of sources.** Count sources from
`GetPartsAvailability`.

Samples: `GetPartInventorySummary_MS21042L3.xml` (10 listings → 4 rows; the
double-space description merges into the main row), `_DM3300-12.xml` (a different
description makes its own row; `99999` summed; `RQST` counted as 0).

---

## GetPartListing

What **our own company** publishes on ILS for a part. Not the market.

### Request

`PartNumber`, `Password`, `UserId`.

### Response

`Body` → `Faults`, `InventoryResults` → one `AviationPart` per listing of the account's
company (`accounts.company_id`) whose `part_number` matches (normalized; the alternate
PN is not searched). Empty `InventoryResults` when we don't list the part.

Fields, in this order. Real ILS puts the part number in `AltPartNumber` and leaves
`PartNumber` nil; copy that (Observed, and a good quirk for the class to handle).

| Element | Value |
| --- | --- |
| `AltPartNumber` | `listings.part_number` |
| `AviationPartDetails` | empty element |
| `Cage` | nil |
| `Category` | nil |
| `Condition` | `listings.condition_code` |
| `ControlCode` | nil |
| `Description` | `listings.description` |
| `ListCode` | `Y` |
| `PartNumber` | nil |
| `Price` | nil |
| `Quantity` | `listings.quantity` |
| `Unit` | `EA` |
| `Value` | `00000.0000` |

The constant values follow observed ILS responses. Making them columns
is a reasonable extension; not needed for the demo.

Samples: `GetPartListing_MS21042L3.xml`, `GetPartListing_AN960C10L.xml` (empty).

---

## IsPartAvailable

### Request

`PartNumber`, `Password`, `UserId`.

### Response

`Body` → `Faults`, `IsAvailable`: `true` when at least one listing matches, otherwise
`false`.

A part whose only listings are `RQST`, `M-REP` or `MFG` (`NAS1611-012`) returns `true`
(mock choice: "listed", not "in stock"; real ILS behavior for that case is unknown).

Samples: `IsPartAvailable_MS21042L3.xml`, `IsPartAvailable_MS9068-012.xml`.

## Quantity values clients must handle

| Value | Meaning | Count as stock? |
| --- | --- | --- |
| A whole number | Quantity on hand | Yes |
| `RQST` | Quantity on request | No, count separately |
| `M-REP` | Vendor represents the manufacturer, holds no stock | No |
| `MFG` | Manufacturer listing, holds no stock | No |
| `99999` | Placeholder, vendor holds no stock | No (even though it parses as a number) |

All observed in real ILS data.
