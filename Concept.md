# Theme

## Research question
**How are Park and Ride parking spaces have been added in the past few years?**

## Sub questions
1. In which regions has the growth of P&R areas increased significantly?
2. Where are the largest P&R areas?
3. Which parking manager built the most and least P&R areas?

**Variables:**
Dataset: [Open Data Parkeren: GEBRUIKSDOEL](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-GEBRUIKSDOEL/qidm-7mkf)<br>
AreaManagerId: Identification code of the area manager or parking operator - `Integer`<br>
UsageId: Identification code of the purpose of use that applies to a parking area or facility - `String`<br>
StartDateUsageId: Date from when a purpose of use is used - `Integer`

Dataset: [GEO PenR](https://opendata.rdw.nl/Parkeren/GEO-PenR/6wzd-evwu)<br>
AreaManagerId: Identification code of the area manager or parking operator - `Integer`<br>
AreaId: Identification code of a parking area or facility - `String`<br>
Location: The coordinates of a P&R - `Location(latitude, longitude)`<br>
StartDataUsageArea: Date from when a purpose of use is used - `Integer (yyyymmdd)`<br>
UsageId: Identification code of the purpose of use that applies to a parking area or facility - `String`

**Assumptions:**
I think there will be a fair amount of Park and Ride places in North-Holland. There will be one year where there are a lot of park and ride spaces have been added.

## Sketches
![Pie Chart sketch](https://i.imgur.com/CNcjAMf.jpg)