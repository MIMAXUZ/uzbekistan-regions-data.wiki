# 🚀 Usage

## Download

| Table | JSON | CSV | XML |
| :--- | :---: | :---: | :---: |
| `regions` | [JSON](https://raw.githubusercontent.com/MIMAXUZ/uzbekistan-regions-data/master/JSON/regions.json) | [CSV](https://raw.githubusercontent.com/MIMAXUZ/uzbekistan-regions-data/master/CSV/regions.csv) | [XML](https://raw.githubusercontent.com/MIMAXUZ/uzbekistan-regions-data/master/XML/regions.xml) |
| `districts` | [JSON](https://raw.githubusercontent.com/MIMAXUZ/uzbekistan-regions-data/master/JSON/districts.json) | [CSV](https://raw.githubusercontent.com/MIMAXUZ/uzbekistan-regions-data/master/CSV/districts.csv) | [XML](https://raw.githubusercontent.com/MIMAXUZ/uzbekistan-regions-data/master/XML/districts.xml) |
| `villages` | [JSON](https://raw.githubusercontent.com/MIMAXUZ/uzbekistan-regions-data/master/JSON/villages.json) | [CSV](https://raw.githubusercontent.com/MIMAXUZ/uzbekistan-regions-data/master/CSV/villages.csv) | [XML](https://raw.githubusercontent.com/MIMAXUZ/uzbekistan-regions-data/master/XML/villages.xml) |

All tables for MySQL: [regions_mysql.sql](https://raw.githubusercontent.com/MIMAXUZ/uzbekistan-regions-data/master/MySQL/regions_mysql.sql)

> ℹ️ The files are UTF-8 **with BOM**. Some parsers, such as `JSON.parse`, need it removed first, as shown below.

## JavaScript (Node.js)

```js
const fs = require('fs');

const load = (name) =>
  JSON.parse(fs.readFileSync(`JSON/${name}.json`, 'utf8').replace(/^\uFEFF/, ''));

const districts = load('districts');

// All districts of Andijon viloyati (id = 2)
console.log(districts.filter((d) => d.region_id === 2).map((d) => d.name_uz));
```

## Python

```python
import json

with open("JSON/districts.json", encoding="utf-8-sig") as f:
    districts = json.load(f)

# Find a district by its SOATO code
print(next(d for d in districts if d["soato_id"] == 1703202)["name_uz"])
```

## MySQL

The script works in the `uzbekistandb` database, so create it first.

> ⚠️ The script **drops and recreates** the `regions`, `districts`, `villages` and `quarters` tables.

```bash
mysql -u root -p -e "CREATE DATABASE IF NOT EXISTS uzbekistandb CHARACTER SET utf8mb4"
mysql -u root -p uzbekistandb < MySQL/regions_mysql.sql
```

```sql
SELECT r.name_uz AS region, d.name_uz AS district, v.name_uz AS village
FROM villages v
JOIN districts d ON d.id = v.district_id
JOIN regions r ON r.id = d.region_id
WHERE v.soato_id = 1703202552;
```

## Updating from an older version

1. Read the [Update History](https://github.com/MIMAXUZ/uzbekistan-regions-data/wiki/Update-History) for removed and moved records.
2. Check your own tables that reference `districts.id` or `villages.id`.
3. Back up your database, then import the new files.
