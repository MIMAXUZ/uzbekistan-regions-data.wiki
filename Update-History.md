# 📝 Update History

- [14th December 2026](#updated-on-14th-december-2026)
- [9th April 2025](#updated-on-9th-april-2025)
- [5th June 2022](#updated-on-5th-june-2022)
- [13th March 2021](#updated-on-13th-march-2021)
- [24th February 2021](#updated-on-24th-february-2021)

---

## Updated on 14th December 2026

### Synchronized with the latest SOATO classifier

Districts and villages in JSON, CSV, XML and MySQL formats were compared with the latest SOATO classifier and updated. Totals: 14 regions, 209 districts/cities, 2,645 towns and villages.

### Moved to another district (19)

The `id` is unchanged; `soato_id` and `district_id` are new.

| From | To | Records |
| :--- | :--- | :--- |
| Chiroqchi tumani | Ko'kdala tumani | 11 records |
| Kegeyli tumani | Bo'zatov tumani | Bo'zatov (formerly Kazanketken), Aspantay, Yerkindarya, Kusxanatau |
| Chimboy tumani | Bo'zatov tumani | Kuksu |
| Qiziriq tumani | Bandixon tumani | Bandixon |
| Xazorasp tumani | Tuproqqal'a tumani | Pitnak |
| G'ijduvon tumani (Buxoro) | Konimex tumani (Navoiy) | Zafarobod |

### Added (5)

| ID | Name | District |
| ---: | :--- | :--- |
| 6768 | Bobur | Andijon tumani |
| 6769 | Yettitom | Ko'kdala tumani |
| 6770 | Ko'k O'zek | Kegeyli tumani |
| 6771 | Iyshan qala | Kegeyli tumani |
| 6772 | Qizil jar | Mo'ynoq tumani |

### Removed (2)

- **districts** ID = 8574, Baxt: it is a town of Sirdaryo tumani and is kept in the **villages** table
- **villages** ID = 1079, G'ozg'on: it is a separate city and is kept in the **districts** table (ID = 8584)

### Renamed and corrected

- Bo'z tumani => Bo'ston tumani (Andijon viloyati)
- Sh.Rashidov tumani => Sharof Rashidov tumani (Jizzax viloyati)
- Marxamat tumani => Marhamat tumani (Andijon viloyati)
- G'ozg'on tumani => G'ozg'on (Navoiy viloyati)
- SOATO code of "Toshkent shahrining tumanlari" (ID = 2993): 1726260260 => 1726260
- Fixed mixed Latin/Cyrillic letters, misspelled names and extra spaces
- Apostrophes in `name_uz` are now always `'`

### Known issues

- The MSSQL backup (UzbekistanDB.bak) is **not** updated in this version.
- 22 Russian names intentionally differ from the classifier, because the classifier itself contains typos.

> ⚠️ Two records were removed and 19 were linked to another district. Please check your foreign keys before updating!

---

## Updated on 9th April 2025

### Added SOATO (System of Designation of Administrative-Territorial Entities)

- Added SOATO data based on nrm.uz
- Added `soato_id` to regions, districts and villages table 

### Removed Duplicate & Unknown Data

- All data has been re-compared and updated.
- Removed Duplicate data

### Deprecated:

The quarters table's data has now been removed in all formats as the data is outdated and no new data has been collected. However, it was saved in MSSQL backup (will be removed in the next update).

> ⚠️ We have also updated the primary keys and links. Please be careful when comparing data!

---

## Updated on 5th June 2022

### Added Village table:

- **villages** table added. Villages and towns belonging to each district and city are now included in this table (previously it was part of the **quarters** table and was outdated).
- Ko‘kdala tumani = (Qashqadaryo viloyati)

### Removed Duplicate & Unknown Data:
 - Andijon shahri (ID = 38) => (Andijon viloyati),
 - Bandixon tumani (ID = 223) => (Surxandaryo viloyati)

### Fixed known bugs:

- Karman => Karmana tumani (Navoiy viloyati),
- Shahrisabz shahar => Shahrisabz shahri ( Qashqadaryo viloyati),
- Sariosiy tumani => Sariosiyo tumani (Surxandaryo Viloyati)

### Deprecated:
 - The **quarters** table has now been removed in XML, JSON and CSV formats as the data is outdated and no new data has been collected. However, it was saved in MySQL and MSSQL backups (will be removed in the next update).

### Known issues:

There may be mistakes in the Russian version of the data. If you find mistakes in the information in Russian, please let us know!

> ℹ️ SQL Server version migrated from MySQL using MICROSOFT SQL SERVER MIGRATION ASSISTANT FOR MYSQL, V8.16

---

## Updated on 13th March 2021

### Fixed known bugs

- G‘ozg‘on shahar => G‘ozg‘on shahar (Navoiy viloyati)
- Ғозғон Ғозғон => Город Гозган (Navoiy viloyati)
- Shahrisabz shahar => Shahrisabz shahri ( Qashqadaryo viloyati )

### Duplicate data has been deleted

- Хива шаҳри

XML version completed. Now you can use XML version.

> ℹ️ SQL Server version migrated from MySQL using MICROSOFT SQL SERVER MIGRATION ASSISTANT FOR MYSQL, V8.16

---

## Updated on 24th February 2021

### Added new districts

- Davlatobod tumani (Namangan viloyati)
- G‘ozg‘on shahar Navoiy viloyati
- Bo‘zatov tumani (Qoraqalpog‘iston Respublikasi)
- Bandixon tumani (Surxandaryo viloyati)
- Shahrisabz shahar (Qashqadaryo viloyati )

### Fixed

- Янгихаёт => Янгиҳаёт (Toshkent shahri)

XML version completed. Now you can use XML version.

> ℹ️ SQL Server version migrated from MySQL using MICROSOFT SQL SERVER MIGRATION ASSISTANT FOR MYSQL, V8.16
