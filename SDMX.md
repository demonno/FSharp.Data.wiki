This page aims to collect references and notes related to [SDMX](sdmx.org) standard 

The main focus is on SDMX RESTful API, data formats, example implementations, recommended usage examples. 

## SDMX Official Resource

* [SDMX Technical Specifications](https://sdmx.org/?page_id=5008)
* [Section 7 – Web Services Guidelines](http://sdmx.org/wp-content/uploads/SDMX_2-1-1-SECTION_07_WebServicesGuidelines_2013-04.pdf) version `2.1`
 *  `SDMX RESTful API`
* ISO Standard name: IS 17369
* `2.1` supports both [JSON](https://github.com/sdmx-twg/sdmx-json/tree/master) and XML
  * JSON data format is under 2nd public review [Pull Request](https://github.com/sdmx-twg/sdmx-json/pull/58)
* Technical work related to SDMX RESTful API is going here https://github.com/sdmx-twg/sdmx-rest
  * A [cheat sheet](https://github.com/sdmx-twg/sdmx-rest/blob/master/v2_1/ws/rest/docs/rest_cheat_sheet.pdf?raw=true) for the SDMX Restful API.
  * A [tutorial](https://github.com/sdmx-twg/sdmx-rest/wiki) including a collection of tips and tricks for data providers and consumers.
* [SDMX-ML](https://sdmx.org/wp-content/uploads/ecb-tutorial.html#id257864)
* [SDMX 2.1 User Guide](https://sdmx.org/wp-content/uploads/SDMX_2-1_User_Guide_draft_0-1.pdf)
  * 6. Data and Structure Query
* [SDMX Global Registry](https://registry.sdmx.org/FusionRegistry/rest-get.html)
* [SDMX Roadmap and goals](https://sdmx.org/wp-content/uploads/SDMX_roadmap2020_FINAL.pdf)
* [SDMX Eurostat explanation](https://ec.europa.eu/eurostat/web/sdmx-web-services/sdmx)


## SDMX JSON Specs

* [sdmx-twd/sdmx-json](https://github.com/sdmx-twg/sdmx-json)
* [sdmxjson-intro-slides](http://airosa.github.io/sdmx-prototype-json/sdmxjson-intro-slides/)

## SDMX - Other resources 

### General 
* [Metadatatechnology - What is SDMX ?](https://metadatatechnology.com/about-sdmx.php)
* [SDMX Data Queries: How To](https://github.com/amattioc/SDMX/wiki/SDMX-Data-Queries:-HowTo)

### Spesific Implementations

* [ecb](https://www.ecb.europa.eu/)
  * [ECB SDMX 2.1 RESTful web service](https://sdw-wsrest.ecb.europa.eu/help/)
  * [SDMX – statistical data exchange model](https://www.ecb.europa.eu/stats/ecb_statistics/co-operation_and_standards/sdmx/html/index.en.html)
* [oecd.org](oecd.org) !!NOTE!! not 100% standart comllinant 
  * [API](https://data.oecd.org/api/)
  * [API documentation](https://data.oecd.org/api/sdmx-ml-documentation/)
  * [SDMX Json Docs](https://data.oecd.org/api/sdmx-json-documentation/)
  * [The use of SDMX-based web services at the ECB](http://www.oecd.org/sdd/47610026.pdf)
* [eurostat](https://ec.europa.eu/eurostat/) 
  * [About SDMX](https://ec.europa.eu/eurostat/web/sdmx-web-services/sdmx)
  * [DATASET DEFINITION](https://ec.europa.eu/eurostat/web/sdmx-web-services/data-struct-def)
* [worldbank](worldbank.org)
  * [Databank](http://databank.worldbank.org)
  * [World Development Indicators](http://databank.worldbank.org/data/reports.aspx?source=world-development-indicators)
  * No official documentations found from worldbank just this [Sdmx api question](https://datahelpdesk.worldbank.org/forums/170263-website-improvements/suggestions/15945685-please-provide-your-data-through-an-sdmx-web-servi)
  * [Just issue onamattioc related to worldbank and sdmx](https://github.com/amattioc/SDMX/issues/141)
  * [third-party-apps](https://data.worldbank.org/products/third-party-apps)
http://www.imf.org/external/index.htm
* [stat.ee](stat.ee)
  * [statistical database](http://andmebaas.stat.ee) 
  * [Database user guide](http://andmebaas.stat.ee/Content/themes/SE/static/help/WBOS%20User%20Guide%20(EN).PDF)
  * [Database API user guide](https://www.stat.ee/public/andmebaas/API-instructions.pdf)
* [IMF](www.imf.org)
  * http://www.imf.org/external/index.htm
* [unesco.org](unesco.org)
  * [Data API developer portal](https://apiportal.uis.unesco.org/getting-started)


## SDMX - Databases - API entrypoints

* ecb - 
* unesco - 
* stat.ee - http://andmebaas.stat.ee/
* oecd.org - https://stats.oecd.org/
* eurostat - 

## Tools

* [sdmx-rest4js](https://github.com/sosna/sdmx-rest4js)
* [sdmxjsonlib](https://github.com/airosa/sdmxjsonlib)
* SMDX client (Java) - https://github.com/amattioc/SDMX/wiki/SDMX-Connector-library-for-JAVA
* Xml 
  * as table - https://www.luxonsoftware.com/xmlviewer
  * as tree  - http://countwordsfree.com/xmlviewer
* Query builder tool - Helps understanding how query is constructed - https://apiportal.uis.unesco.org/query-builder


## Other

* https://webgate.ec.europa.eu/fpfis/mwikis/sdmx/index.php/SDMX_DSD_availability
