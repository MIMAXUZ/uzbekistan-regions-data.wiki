## Updated on 14th December 2026
Change logs for this version

### Synchronized with the latest SOATO classifier
Districts and villages in JSON, CSV, XML and MySQL formats were compared with the latest SOATO classifier and updated. Totals: 14 regions, 209 districts/cities, 2,645 towns and villages.

### Moved to another district (19)
The `id` is unchanged; `soato_id` and `district_id` are new.
- Chiroqchi tumani => Ko'kdala tumani: 11 records (Qashqadaryo viloyati)
- Kegeyli tumani => Bo'zatov tumani: Bo'zatov (formerly Kazanketken), Aspantay, Yerkindarya, Kusxanatau (Qoraqalpog'iston Respublikasi)
- Chimboy tumani => Bo'zatov tumani: Kuksu (Qoraqalpog'iston Respublikasi)
- Qiziriq tumani => Bandixon tumani: Bandixon (Surxondaryo viloyati)
- Xazorasp tumani => Tuproqqal'a tumani: Pitnak (Xorazm viloyati)
- G'ijduvon tumani (Buxoro viloyati) => Konimex tumani (Navoiy viloyati): Zafarobod

### Added (5)
- Bobur (Andijon tumani), ID = 6768
- Yettitom (Ko'kdala tumani), ID = 6769
- Ko'k O'zek (Kegeyli tumani), ID = 6770
- Iyshan qala (Kegeyli tumani), ID = 6771
- Qizil jar (Mo'ynoq tumani), ID = 6772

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

### Note
```Two records were removed and 19 were linked to another district. Please check your foreign keys before updating!```

## Updated on 9th April 2025
Change logs for this version

### Added SOATO (System of Designation of Administrative-Territorial Entities)
- Added SOATO data based nrm.uz
- Added soat_id to regions, districts and villages table 

### Removed Duplicate & Uknown Data
- All data has been re-compared and updated.
- Removed Duplicate data

### Deprecated:
The quarters table's data has now been removed in all formats as the data is outdated and no new data has been collected. However, it was saved in MSSQL backup (will be removed in the next update).

### Note
```We have also updated the primary keys and links. Please be careful when comparing data!```

Enjoy! :)

## Updated on 5th June 2022
Change logs for this version

### Added Village table:
- **villages** table added. Villages and towns belonging to each district and city are now included in this table (previously it was part of the **quarters** table and was outdated).
- Ko‘kdala tumani = (Qashqadaryo viloyati)

### Removed Duplicate & Uknown Data:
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

```
Note! SQL Server version migrated from MySQL using MICROSOFT SQL SERVER MIGRATION ASSISTANT FOR MYSQL, V8.16
```

## Updated on 13th March 2021
Change logs for this version

```
Fixed known bugs:
 — G‘ozg‘on shahar => G‘ozg‘on shahar  	(Navoiy viloyati)
 — Ғозғон Ғозғон => Город Гозган  (Navoiy viloyati)
 — Shahrisabz shahar => Shahrisabz shahri ( Qashqadaryo viloyati )

Duplicate data has been deleted
 — Хива шаҳри

XML version completed. Now you can use XML version.
Note! SQL Server version migrated from MySQL using MICROSOFT SQL SERVER MIGRATION ASSISTANT FOR MYSQL, V8.16
```

## Updated on 24th February 2021
Change logs for this version

```
Added new districts:
 — Davlatobod tumani (Namangan viloyati)
 — G‘ozg‘on shahar	Navoiy viloyati
 — Bo‘zatov tumani	 (Qoraqalpog‘iston Respublikasi)
 — Bandixon tumani	(Surxandaryo viloyati)
 — Shahrisabz shahar	(Qashqadaryo viloyati )

Fixed
— Янгихаёт =>  Янгиҳаёт	(Toshkent shahri)

XML version completed. Now you can use XML version.
Note! SQL Server version migrated from MySQL using MICROSOFT SQL SERVER MIGRATION ASSISTANT FOR MYSQL, V8.16
```