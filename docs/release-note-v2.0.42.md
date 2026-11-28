# ChemTrack & WasteTrack v2.0.42 release notes

This note covers the Yearly Waste report label change in commit `17e8a50b`. The highlighted column headers come from local builds immediately before and after the change.

## Yearly Waste report

In **รายงานของเสียรายปี**, the count column was renamed from **จำนวนครั้งเก็บ** to **จำนวนภาชนะบรรจุ**. The English label is **Number of containers**.

Each waste detail row contributes one to the reported count, even when the row records multiple containers. The figure can therefore be lower than the physical container count.

**Before · `1b4355eb`**

![Yearly Waste report header with the previous Thai label จำนวนครั้งเก็บ highlighted](v2.0.42/yearly-waste-count-before.jpg)

**After · `17e8a50b`**

![Yearly Waste report header with the new Thai label จำนวนภาชนะบรรจุ highlighted](v2.0.42/yearly-waste-count-after.jpg)
