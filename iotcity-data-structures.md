![](https://raw.githubusercontent.com/wiki/IoTitude/IOTCity/images/logo/IoTitude_logo_subtitle.png "Logo of the IoTitude")


## Data Structures in iotCity-solutions



## Measurement sample from sewer meter

This is data structure of one measurement sample from one selected meter point.


Remember to check

* Time (GMT ?)
* Location (GPS or pixels?)
* State of Meter unit (1= Perfect condition, 50 = breaking, 100 = Totally broken)
* State of meter 

|  Attribute | Value | Size | ? | ? |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|  - | - | - | - | - | - |

## Measurement time seri from sewer meter

This is data structure of one measurement sample from one selected meter point.


* Time
* Location
* Condition (1= Very good, 50 = breaking, 100 = Totally broken)


|  Attribute | Value | Size | ? | ? |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|  - | - | - | - | - | - |
|  - | - | - | - | - | - |
|  - | - | - | - | - | - |
|  - | - | - | - | - | - |
|  - | - | - | - | - | - |
|  - | - | - | - | - | - |
|  - | - | - | - | - | - |
|  - | - | - | - | - | - |

## Datastructure
###information and er-model
[lucidchart](https://www.lucidchart.com/invitations/accept/75b24cc3-74a1-470f-a0b2-0efbe278b4fe)

![Database](https://raw.githubusercontent.com/JAMK-IT/iot-city/master/PipelineDatabase.PNG)

[Database](https://raw.githubusercontent.com/JAMK-IT/iot-city/master/PipelineDatabase.PNG)

status

|id|status|
|---|---|
|1|on|
|0|off|
|2|unknown|

durability: stiffness classification

|id|explanation|
|---|---|
|SN4|Lightly burdened area, example park, private area and field.|
|SN8|Heavily burdened area, example traffic area and street construction.|
|SN16|Heaviest burdened area, rare used.|

durability: pressure classification

|id|explanation|
|---|---|
|PN6|example gravity sewers|
|PN10|example pressurized sewers|

Example picture by FCG, Hämeenkyrö

![Map](https://github.com/JAMK-IT/iot-city/blob/master/Mallikartta.PNG)

Reading information from map: Jv PVC 200 SN8

Jv = what for the pipe is. In this case pipe is for sevage.

PVC = what material the pipe is. In this case pipe's material is polyvinyl chloride.

200 = Pipes diameter in millimeters.

SN8 = how durable the pipe is. In this case the pipe is suitable for heavily burdened area.


Another example: VJ PE 100 90x5,4 MM PN10

VJ = what for the pipe is.

PE 100 = what material the pipe is.

90x5,4 MM = Pipes diameter (green color) and thickness (red color) in millimeters.

![Diameter and thickness](https://github.com/IoTitude/IOTCity/blob/master/Diameter.png)

PN10 = how durable the pipe is.


gravity sewers

In gravity sewers flowrate is around 0,4-0,8 m/s. Best possible flowrate is 0,6 m/s. Danger zone around 0,8-1,2 m/s Should not be over 1,2 m/s.

|diameter|angle(%)|normal volume flow|maximal volume flow|flowrate|
|---|---|---|---|---|
|225 mm|4,5 %|3,5 l/s|15,9 l/s|0,4 m/s|
|300 mm|3 %|6 l/s|28,3 l/s|0,4 m/s|
|400 mm|2,5 %|9 l/s|50,3 l/s|0,4 m/s|
|500 mm|2 %|14 l/s|78,5 l/s|0,4 m/s|
|600 mm|1,6 %|25 l/s|113,1 l/s|0,4 m/s|
|800 mm|1 %|60 l/s|201,1 l/s|0,4 m/s|
|<800 mm|1 %|---|---|---|

|diameter|angle(%)|normal volume flow|maximal volume flow|flowrate|
|---|---|---|---|---|
|225 mm|280 %|200 l/s|31,8 l/s|0,8 m/s|
|300 mm|160 %|420 l/s|56,5 l/s|0,8 m/s|
|400 mm|120 %|700 l/s|100,5 l/s|0,8 m/s|
|500 mm|70 %|1200 l/s|157,1 l/s|0,8 m/s|
|600 mm|50 %|1750 l/s|226,2 l/s|0,8 m/s|
|800 mm|50 %|2250 l/s|402,1 l/s|0,8 m/s|
|<800 mm|50 %|---|---|---|

pressurized sewers

In pressurized sewers flowrate is around 0,7-1,3 m/s. Best possible flowrate is 1,0 m/s. Lowest possible is 0,3-0,4 m/s, but there is change to sludge block the pipe.

aptitude

|id|aptitude|
|---|---|---|
|w|water|
|h|heating|
|c|cooling|
|ca|compressed air|
|sg|sewage|
|r|rainwater|
|st|steam|

material

|id|material|aptitude_id|
|---|---|---|
|Cu|copper|w, h, c, ca|
|rst|stainless steel|w, sg, r, h, c, ca, st|
|mp|black steel pipe|w, sg, r, h, c, ca, st|
|mkmp|composite|w, h, c|
|PEH|high-density polyethylene|w, sg, r|
|PEM|low density polyethylene|w, sg, r|
|PEX|cross-linked polyethylene|w, h, c|
|PP|polypropylene|w, c, r|
|PVC|polyvinyl chloride|sg, r|
|vr|cast iron|sg, r|

Location

For location is used ETRS-TM35FIN cordinating system.

![area](https://github.com/JAMK-IT/iot-city/blob/master/ETRS-TM35FIN_alue.PNG)

![error](https://github.com/JAMK-IT/iot-city/blob/master/SuomenMitta.PNG)

Example:

Distance from equator to North

N 7317652 = 7317 km 652 m

Distance from from 19° meridian to West

E 599457 = 599 km 457 m

![example](https://github.com/JAMK-IT/iot-city/blob/master/ETRS-TM35FIN_alue_esim.png)


### Attribuuttimäärittely
Apache Cassandra does not perform any checks on writes, so constraints are not possible right away with Cassandra.

dbo.pipe

|name|type|long|size|adjunct|mandatory|remark|
|---|---|---|---|---|---|---|
|id|uuid|---|---|PK, UQ, Auto|1|Surregaatti|
|country_id|uuid|5|---|FK|1|---|
|city_id|uuid|5|---|FK|1|---|
|postalcode|text|10|---|---|1|---|
|location|text|50|---|UQ|1|---|
|elevation_sea|text|10|---|---|1|---|
|diameter|text|10|---|---|1|---|
|material_id|uuid|4|---|FK|1|---|
|durability_id|uuid|5|---|FK|1|---|
|status_id|uuid|1|---|FK|1|---|
|energy|text|10|---|---|1|---|
|flowrate|text|10|---|---|0|---|
|surface|text|10|---|---|0|---|
|temperature|text|10|---|---|0|---|
|electrical_conductivity|text|10|---|---|0|---|
|pressure|text|15|---|---|0|---|
|time|timestamp|---|---|---|1|---|

dbo.durability

|name|type|long|size|adjunct|mandatory|remark|
|---|---|---|---|---|---|---|
|id|uuid|---|---|PK, UQ, Auto|1|Surregaatti|
|duarability|text|30|---|---|1|---|
|explanation|text|100|---|---|0|---|

dbo.country

|name|type|long|size|adjunct|mandatory|remark|
|---|---|---|---|---|---|---|
|id|uuid|---|---|PK, UQ, Auto|1|Surregaatti|
|country|text|40|---|---|1|---|

dbo.city

|name|type|long|size|adjunct|mandatory|remark|
|---|---|---|---|---|---|---|
|id|uuid|---|32bt|PK, UQ, Auto|1|Surregaatti|
|city|text|50|---|---|1|---|

dbo.material

|name|type|long|size|adjunct|mandatory|remark|
|---|---|---|---|---|---|---|
|id|uuid|---|---|PK, UQ, Auto|1|Surregaatti|
|material|text|50|---|---|1|---|
|aptitude_id|uuid|---|---|FK|0|---|

dbo.status

|name|type|long|size|adjunct|mandatory|remark|
|---|---|---|---|---|---|---|
|id|uuid|---|32bt|PK, UQ, Auto|1|Surregaatti|
|status|text|15|---|---|1|---|
|explanation|text|100|---|---|0|---|