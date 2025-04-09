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