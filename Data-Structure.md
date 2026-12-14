# 🗂 Data Structure

```
regions (14)
  └── districts (209)     districts.region_id  → regions.id
        └── villages (2,645)   villages.district_id → districts.id
```

![Database scheme](https://raw.githubusercontent.com/MIMAXUZ/uzbekistan-regions-data/master/database_scheme.png)

## Columns

| Column | Tables | Description |
| :--- | :--- | :--- |
| `id` | all | Internal ID of this project. IDs are not sequential |
| `soato_id` | all | Official SOATO code |
| `region_id` | `districts` | Parent region |
| `district_id` | `villages` | Parent district or city |
| `name_uz` | all | Uzbek name, Latin script |
| `name_oz` | all | Uzbek name, **Cyrillic** script |
| `name_ru` | all | Russian name |

## SOATO codes

A code contains the code of its parent:

| Level | Digits | Example | Name |
| :--- | :---: | :--- | :--- |
| Region | 4 | `1703` | Andijon viloyati |
| District / city | 7 | `1703202` | Oltinko'l tumani |
| Town / village | 10 | `1703202552` | Bo'ston |

In the `villages` table the 8th digit shows the type:

| 8th digit | Type |
| :---: | :--- |
| `5` | Towns and urban settlements |
| `8` | Rural citizens' assemblies |

## Good to know

- **Namangan city districts** (Davlatobod, Yangi Namangan) are in `districts` with 10-digit codes.
- **Grouping rows** exist too: `districts` ID 2993 (Toshkent shahrining tumanlari) and `villages` codes ending in `550`. Skip them if you only need real places.
- **Some districts have no child records**, for example the districts of Tashkent city. SOATO does not list towns or villages inside them.
- **Apostrophes** in `name_uz` are always the plain `'` character: `Farg'ona`, `Qo'qon`.
- A few Russian names differ from the classifier because the classifier itself contains typos.
