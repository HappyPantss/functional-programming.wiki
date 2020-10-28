# Research Volkskrant data 'De auto in de stad [NL]' / 'The car in the city [EN]'.
All the research about parking cars in the city.

## Datasets
### Open Data Parkeren: TIJDVAK [Dataset]<br>
**Variables w/ data-type:**<br>
AreaManagerId - Integer<br>
RegulationId - String<br>
StartDateTimeFram - String<br>
DayTimeFrame - String<br>
StartTimeTimeFrame - Integer<br>
EndTimeTimeFrame - Integer<br>
ClaimRightPossible - String<br>
FareCalculationCode - String<br>
MaxDurationRight - Integer<br>
EndDateTimeFram - String<br>
MinParkingIntererruption - Integer<br>

### Open Data Parkeren: KAART VERKOOPPUNTEN [Kaart]
**Variables w/ data-type:**<br>
AreaManagerId - Integer<br>
SellingPointId - Integer<br>
StartDateSellingPoint - String<br>
EndDateSellingPoint - String<br>
SellingPointDesc - String<br>
Location - Location

![Special Day Pie Chart](https://i.imgur.com/XEeveg9.png)

It's interesting to see that the most parking lots are in the big cities like Amsterdam, Rotterdam and Den Haag (The Hague)

### Open Data Parkeren: SPECIALE DAG [NL]/ SPECIAL DAY [EN]
**Variables w/ data-type:**<br>
AreaManagerId - Integer<br>
DateSpecialDay - Integer<br>
NameSpecialDay - String

![Special Day Pie Chart](https://i.imgur.com/NWmFwFG.png)

This pie chart shows that people use parking lots the most on holidays (57%) . After that comes Koopzondag (Sunday shopping, 26%).

## Interesting findings

## Sources:<br>
RDW. (z.d.). Open Data Parkeren. Geraadpleegd 19 oktober 2020, van https://opendata.rdw.nl/browse?category=Parkeren&provenance=official

## Research questions

### 1. How many park and ride parking spaces have been added in the past few years?
**Variables:**
[Open Data Parkeren: GEBRUIKSDOEL](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-GEBRUIKSDOEL/qidm-7mkf)<br>
UsageId<br>
AreaManagerId<br>
AreaId<br>
Location

[GEO PenR](https://opendata.rdw.nl/Parkeren/GEO-PenR/6wzd-evwu)<br>
UsageId<br>
AreaManagerId<br>
AreaId<br>
Location

**Assumptions:**
I think there will be a fair amount of Park and Ride places in North-Holland. There will be one year where there are a lot of park and ride spaces have been added.

### 2. Which parking is most used?
**Variables:**

**Assumptions:**