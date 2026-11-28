# ChemTrack & WasteTrack v2.0.42 release notes

## Choose a sign-in type when managing users

In **Add User** and **Edit User**, select **Internal User** for Chula SSO sign-in or **External User** for local sign-in. Internal users require a **Chula SSO ID**. External users require a **Login Name**. When adding an external user, the password fields appear below **Login Name**.

Existing accounts with a Chula SSO ID will become internal accounts when the database update is applied. Users who previously signed in with a Login Name and password on those accounts will need to use Chula SSO.

[User Management](https://chemsafe.chula.ac.th/CTWT2026/Admin/User)

## Rename the yearly waste count column

In **รายงานของเสียรายปี**, the count column was renamed from **จำนวนครั้งเก็บ** to **จำนวนภาชนะบรรจุ**. The English label is **Number of containers**.

If a single waste entry lists three containers, it still contributes one to the report total. The reported count can therefore be lower than the actual number of containers.

**Before**

![Yearly Waste report header with the previous Thai label จำนวนครั้งเก็บ highlighted](v2.0.42/yearly-waste-count-before.jpg)

**After**

![Yearly Waste report header with the new Thai label จำนวนภาชนะบรรจุ highlighted](v2.0.42/yearly-waste-count-after.jpg)

[Waste per Year Report](https://chemsafe.chula.ac.th/CTWT2026/Report/Waste/WastePerYear)
