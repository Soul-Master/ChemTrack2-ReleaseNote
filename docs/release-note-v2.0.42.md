# ChemTrack & WasteTrack v2.0.42 release notes

## Choose a sign-in type when managing users

In **Add User** and **Edit User**, select **Internal User** for Chula SSO sign-in or **External User** for local sign-in. Internal users require a **Chula SSO ID**. External users require a **Login Name**. When adding an external user, the password fields appear below **Login Name**.

Existing accounts with a Chula SSO ID will become internal accounts when the database update is applied. Users who previously signed in with a Login Name and password on those accounts will need to use Chula SSO.

**Before (v2.0.41)** — Login Name was required for every account. Chula SSO ID was optional, and the password fields appeared at the bottom of the form.

![Previous Add User dialog highlighting both sign-in fields and the password section at the bottom](v2.0.42/user-sign-in-before.png)

**After (v2.0.42), Internal User** — The selected account type shows a required Chula SSO ID.

![Add User dialog highlighting the Internal User choice and the required Chula SSO ID field](v2.0.42/user-sign-in-after-internal.png)

**After (v2.0.42), External User** — The selected account type shows a required Login Name followed by the password fields.

![Add User dialog highlighting the External User choice, the required Login Name, and the password fields immediately below it](v2.0.42/user-sign-in-after-external.png)

[User Management](https://chemsafe.chula.ac.th/CTWT2026/Admin/User)

## Rename the yearly waste count column

In **รายงานของเสียรายปี**, the count column was renamed from **จำนวนครั้งเก็บ** to **จำนวนภาชนะบรรจุ**. The English label is **Number of containers**.

If a single waste entry lists three containers, it still contributes one to the report total. The reported count can therefore be lower than the actual number of containers.

**Before**

![Yearly Waste report header with the previous Thai label จำนวนครั้งเก็บ highlighted](v2.0.42/yearly-waste-count-before.jpg)

**After**

![Yearly Waste report header with the new Thai label จำนวนภาชนะบรรจุ highlighted](v2.0.42/yearly-waste-count-after.jpg)

[Waste per Year Report](https://chemsafe.chula.ac.th/CTWT2026/Report/Waste/WastePerYear)

## Filter reports by Field and Branch

Levels fixed by the account’s access are read-only. For example, a Viewer assigned to one Faculty sees that Faculty already selected and can choose a **Field** in reports that offer it. If the account also has a fixed Field, that Field is already selected. In reports that offer **Branch**, such as **Store Room Report**, Branch appears once a Field is set.

**Before**

In **Store Usage Report**, a Viewer with a fixed Faculty had no Field filter.

![Store Usage Report showing the fixed Faculty with no Field filter](v2.0.42/report-field-filter-before.jpg)

**After**

The Faculty remains fixed, and the Viewer can use Field to narrow the results, totals, and Excel download.

![Store Usage Report highlighting the fixed Faculty and the selectable Field](v2.0.42/report-field-filter-after.jpg)

[Store Usage Report](https://chemsafe.chula.ac.th/CTWT2026/Report/Admin/StoreUsage)

## Exclude inactive stores from reports

The reports below use each store’s current status. When a store is disabled, its records and activity are excluded from results, including earlier reporting periods, summaries, and Excel exports where available. This can change totals for periods you have already reviewed.

**Bottle Report**

- [Current Bottle](https://chemsafe.chula.ac.th/CTWT2026/Report/Bottle/CurrentBottle)

**Hazard Report**

- [GHS State Hazard](https://chemsafe.chula.ac.th/CTWT2026/Report/Hazard/GhsState)
- [GHS Store Hazard](https://chemsafe.chula.ac.th/CTWT2026/Report/Hazard/GhsStore)
- [UN Class Store Hazard](https://chemsafe.chula.ac.th/CTWT2026/Report/Hazard/UnClassStore)
- [UN Class Floor Hazard](https://chemsafe.chula.ac.th/CTWT2026/Report/Hazard/UnClassFloor)
- [UN Class Room Hazard](https://chemsafe.chula.ac.th/CTWT2026/Report/Hazard/UnClassRoom)
- [UN Class Building Hazard](https://chemsafe.chula.ac.th/CTWT2026/Report/Hazard/UnClassBuilding)
- [UN Class Faculty Hazard](https://chemsafe.chula.ac.th/CTWT2026/Report/Hazard/UnClassFaculty)

**Usage Report**

- [Current Chemical Usage](https://chemsafe.chula.ac.th/CTWT2026/Report/Usage/CurrentChemical)
- [Chemical Usage by Matter State](https://chemsafe.chula.ac.th/CTWT2026/Report/Usage/StoreChemical)
- [Store Operation](https://chemsafe.chula.ac.th/CTWT2026/Report/Usage/StoreOperation)
- [Store Staff](https://chemsafe.chula.ac.th/CTWT2026/Report/Usage/StoreStaff)

**Admin Report**

- [Store Usage](https://chemsafe.chula.ac.th/CTWT2026/Report/Admin/StoreUsage)
- [Faculty Usage](https://chemsafe.chula.ac.th/CTWT2026/Report/Admin/FacultyUsage)
- [User](https://chemsafe.chula.ac.th/CTWT2026/Report/Admin/User)
- [Chemical Donation](https://chemsafe.chula.ac.th/CTWT2026/Report/Admin/ChemicalDonation)
- [Store Room Report](https://chemsafe.chula.ac.th/CTWT2026/Report/Admin/StoreRoom)
