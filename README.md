<p align="center"><img src="assets/banner.svg" width="100%" alt="Cities and towns: 87,270 API endpoints for AI agents. agentpopulation.com."></p>

# Cities and towns API endpoints

**87,270 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 9,416 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Cities_and_towns_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 87,270.

Selection rule: rows whose title contains one of these words: `city, cities, town, towns, municipal, municipality, municipalities`; rows of organisations tagged `coursework-org` and rows with test, draft or copy titles are left out.

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Cities_and_towns_API_Endpoints_AgentPopulation_part01.csv.gz` | 87,270 |
| `data/Cities_and_towns_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Cities_and_towns_API_Services_AgentPopulation.csv` | 9,416 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| ArcGIS organization YiULsZbgRKmBtdZN | services1.arcgis.com | 1,331 |
| malegislature.gov | malegislature.gov | 1,030 |
| ArcGIS organization HmwnYiJTBZ4UkySc | services1.arcgis.com | 926 |
| data.ssb.no | data.ssb.no | 894 |
| BrisMAP Public (ArcGIS Online) | services2.arcgis.com | 841 |
| statfin.stat.fi | statfin.stat.fi | 681 |
| data.cityofnewyork.us | data.cityofnewyork.us | 583 |
| data.ct.gov | data.ct.gov | 484 |
| UR SBS (ArcGIS Online) | services5.arcgis.com | 454 |
| geospatial.alberta.ca | geospatial.alberta.ca | 441 |

## Examples

- [Data on the location of public transport of the city of Dnipro in real time](https://api-t900.icity.com.ua/api/gps_data/) · api-t900.icity.com.ua · 2026-12-16
- [Municipalities](https://services2.arcgis.com/avPnMsVZCi41V9RF/arcgis/rest/services/Luna_Hinte_WFL1/FeatureServer/8/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS organization avPnMsVZCi41V9RF · 2026-12-17
- [Municipal Boundary](https://services6.arcgis.com/hM5ymMLbxIyWTjn2/arcgis/rest/services/School_Outreach_Web_Map_WFL1/FeatureServer/10/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · City of Mississauga (ArcGIS Online) · 2026-12-19
- [City Square](https://services3.arcgis.com/p0R4G7LGOO116HSt/arcgis/rest/services/Pelan_Penyuraian_Trafik_Pusat_Bandar_Johor_Bahru__Update_3__WFL1/FeatureServer/109/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Perbadanan Pengangkutan Awam Johor (ArcGIS Online) · 2026-12-20
- [GISDay/GIS\_Day\_Intro\_Class / CITIES (CHATHAM COUNTY)](https://pub.sagis.org/arcgis/rest/services/GISDay/GIS_Day_Intro_Class/MapServer/4/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · pub.sagis.org · 2026-12-25

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 83,899, xml 1,388, csv 1,023, geojson 957, gtfs 2, gbfs 1.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
