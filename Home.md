# 🌍 Uzbekistan Regions Data

Open database of the regions, districts, towns and villages of Uzbekistan with **SOATO codes** and names in **Uzbek (Latin)**, **Uzbek (Cyrillic)** and **Russian**.

> 🆕 **Last updated: 14th December 2026.** Synchronized with the latest SOATO classifier. See [Update History](https://github.com/MIMAXUZ/uzbekistan-regions-data/wiki/Update-History).

## Documentation

| Page | What is inside |
| :--- | :--- |
| [Data Structure](https://github.com/MIMAXUZ/uzbekistan-regions-data/wiki/Data-Structure) | Tables, columns, relations and how SOATO codes work |
| [Usage](https://github.com/MIMAXUZ/uzbekistan-regions-data/wiki/Usage) | Download links and examples for JavaScript, Python and MySQL |
| [Update History](https://github.com/MIMAXUZ/uzbekistan-regions-data/wiki/Update-History) | What changed in each version |

## At a glance

| Table | Records | Content |
| :--- | ---: | :--- |
| `regions` | 14 | Regions, Tashkent city and the Republic of Karakalpakstan |
| `districts` | 209 | Districts and cities of regional subordination |
| `villages` | 2,645 | Towns, settlements and rural citizens' assemblies |
| `quarters` | 0 | Deprecated, kept empty for compatibility |

## Files

| Table | JSON | CSV | XML | MySQL | MSSQL |
| :--- | :---: | :---: | :---: | :---: | :---: |
| `regions` | ✅ | ✅ | ✅ | ✅ | ⚠️ |
| `districts` | ✅ | ✅ | ✅ | ✅ | ⚠️ |
| `villages` | ✅ | ✅ | ✅ | ✅ | ⚠️ |

⚠️ The MSSQL backup (`UzbekistanDB.bak`) contains **older data** and was not updated in this version. PLIST and YAML are planned.

## Regions

| ID | SOATO | Uzbek | Russian | Districts / cities | Towns / villages |
| ---: | ---: | :--- | :--- | ---: | ---: |
| 2 | 1703 | Andijon viloyati | Андижанская область | 16 | 184 |
| 3 | 1706 | Buxoro viloyati | Бухарская область | 13 | 198 |
| 4 | 1708 | Jizzax viloyati | Джизакская область | 13 | 147 |
| 5 | 1710 | Qashqadaryo viloyati | Кашкадарьинская область | 16 | 277 |
| 6 | 1712 | Navoiy viloyati | Навоийская область | 11 | 109 |
| 7 | 1714 | Namangan viloyati | Наманганская область | 14 | 219 |
| 8 | 1718 | Samarqand viloyati | Самаркандская область | 16 | 224 |
| 5723 | 1722 | Surxondaryo viloyati | Сурхандарьинская область | 15 | 235 |
| 10 | 1724 | Sirdaryo viloyati | Сырдарьинская область | 11 | 96 |
| 11 | 1726 | Toshkent shahri | город Ташкент | 13 | 2 |
| 12 | 1727 | Toshkent viloyati | Ташкентская область | 22 | 251 |
| 13 | 1730 | Farg'ona viloyati | Ферганская область | 19 | 366 |
| 14 | 1733 | Xorazm viloyati | Хорезмская область | 13 | 155 |
| 15 | 1735 | Qoraqalpog'iston Respublikasi | Республика Каракалпакстан | 17 | 182 |

## Found a mistake?

There may be gaps in the data. Please [open an issue](https://github.com/MIMAXUZ/uzbekistan-regions-data/issues) with the record ID and the correct name.

## Contributors

Thanks goes to these wonderful people ([emoji key](https://allcontributors.org/docs/en/emoji-key)):

<table>
  <tr>
    <td align="center">
		<a href="https://github.com/kenjebaev">
			<img src="https://avatars.githubusercontent.com/u/20373911?s=400&u=f63aa7e2ee85e7a0880d9fa96340495ce5242497&v=4" width="80px;" alt="Taiizor"/>
			<br/>
			<sub>
				<b>Kenjebaev</b>
			</sub>
		</a>
		<br/>
		<a href="https://github.com/MIMAXUZ/uzbekistan-regions-data/commits?author=kenjebaev" title="Code">💻</a>
		<a href="http://www.kenjebaev.uz" title="Ideas & Planning, Feedback">👀</a>
	</td>
    <td align="center">
		<a href="https://github.com/mimaxuz">
			<img src="https://avatars.githubusercontent.com/u/16282754?s=400&u=b985ed5ee400fbf070cd7d6e112d420fec29e3c7&v=4" width="80px;" alt="JTOne123"/>
			<br/>
			<sub>
				<b>MIMAXUZ</b>
			</sub>
		</a>
		<br/>
      <a href="https://github.com/MIMAXUZ/uzbekistan-regions-data/commits?author=kenjebaev" title="Code">💻</a>
		<a href="http://www.kenjebaev.uz" title="Ideas & Planning, Feedback">😊</a>
	</td>
  </tr>
</table>

Contributions of any kind welcome! We look forward to all the helpers...


## Follow me at
<a href="https://github.com/mimaxuz/"><img alt="Github @mimaxuz" src="https://img.shields.io/static/v1?logo=github&message=Github&color=black&style=flat-square&label=" /></a> 
<a href="https://www.linkedin.com/in/mimaxuz/"><img alt="LinkedIn @mimaxuz" src="https://img.shields.io/static/v1?logo=linkedin&message=LinkedIn&color=black&style=flat-square&label=&link=https://twitter.com/mimaxuz" /></a>

## Suggestions / Feedbacks
```
Suggestions & Feedbacks are Most Welcome
oktam[at]yaqubov[dot]info
```
