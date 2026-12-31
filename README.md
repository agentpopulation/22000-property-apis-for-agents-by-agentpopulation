<p align="center"><img src="assets/banner.svg" width="100%" alt="Property and assessment: 22,845 API endpoints for AI agents. agentpopulation.com."></p>

# Property and assessment API endpoints

**22,845 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 4,340 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Property_and_assessment_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 22,845.

Selection rule: rows whose title contains one of these words: `property, properties, assessment, assessor`; rows of organisations tagged `coursework-org` and rows with test, draft or copy titles are left out.

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Property_and_assessment_API_Endpoints_AgentPopulation_part01.csv.gz` | 22,845 |
| `data/Property_and_assessment_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Property_and_assessment_API_Services_AgentPopulation.csv` | 4,340 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| data.ssb.no | data.ssb.no | 379 |
| maps2.dcgis.dc.gov | maps2.dcgis.dc.gov | 376 |
| ags.civilsolutions.biz | ags.civilsolutions.biz | 336 |
| mapviewer.lynchburgva.gov | mapviewer.lynchburgva.gov | 300 |
| a2maps.a2gov.org | a2maps.a2gov.org | 253 |
| malegislature.gov | malegislature.gov | 174 |
| maps.gdc.govt.nz | maps.gdc.govt.nz | 157 |
| gis.chesapeakebay.net | gis.chesapeakebay.net | 156 |
| ArcGIS organization UIDEa9S9iqq5orpE | services3.arcgis.com | 147 |
| gis.johnsoncountyiowa.gov | gis.johnsoncountyiowa.gov | 146 |

## Examples

- [Neighborhood Services - Violations Property Exterior SQL](https://dashboard.plano.gov/resource/5e5j-txgt.json?$limit=5) · dashboard.plano.gov · 2026-12-16
- [Princeton Property Data Block Level (1)](https://services.arcgis.com/4Ko8f1mCWFLyY4NV/arcgis/rest/services/Princeton_Property_Data_Block_Level_%281%29/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS organization 4Ko8f1mCWFLyY4NV · 2026-12-17
- [Property Name](https://services2.arcgis.com/PovBcp8J7VQYyDEI/arcgis/rest/services/Salesforce_CRM_SHARED_DEV/FeatureServer/12/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS organization PovBcp8J7VQYyDEI · 2026-12-19
- [Utility/Utilities\_Assessor\_Access / Water Mains](https://gismaps.everettwa.gov/manarcgis/rest/services/Utility/Utilities_Assessor_Access/MapServer/4/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · gismaps.everettwa.gov · 2026-12-24
- [SoundTransit/SoundTransit\_Phase2 / Phase 2 ESA Property (New List)](https://gisweb.geoengineers.com/obsidian/rest/services/SoundTransit/SoundTransit_Phase2/FeatureServer/3/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · gisweb.geoengineers.com · 2026-12-25

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 22,001, xml 386, csv 298, geojson 160.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
