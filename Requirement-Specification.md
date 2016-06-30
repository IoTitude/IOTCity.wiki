![](https://raw.githubusercontent.com/wiki/IoTitude/IOTCity/images/logo/IoTitude_logo_subtitle.png "Logo of the IoTitude")

<!-- MDTOC maxdepth:6 firsth1:1 numbering:1 flatten:0 bullets:0 updateOnSave:1 -->

1. [About the document](#about-the-document)   
&emsp;1.1. [IOT CITY Service requirement specification](#iot-city-service-requirement-specification)   
&emsp;&emsp;1.1.1. [Material classification](#material-classification)   
&emsp;&emsp;1.1.2. [Permission](#permission)   
2. [Introduction](#introduction)   
&emsp;2.1. [Buyer](#buyer)   
&emsp;2.2. [Vendor](#vendor)   
&emsp;2.3. [Timetable](#timetable)   
3. [Identified stakeholders and customers to the service/software](#identified-stakeholders-and-customers-to-the-servicesoftware)   
&emsp;3.1. [Identified stakeholders](#identified-stakeholders)   
&emsp;3.2. [Personas related to service](#personas-related-to-service)   
&emsp;3.3. [Stakeholders map from the personas viewpoints](#stakeholders-map-from-the-personas-viewpoints)   
&emsp;3.4. [Customer Journey Map from the viewpoint of the field installer](#customer-journey-map-from-the-viewpoint-of-the-field-installer)   
4. [Service Domain areas](#service-domain-areas)   
&emsp;4.1. [Business Model Canvas of the service for the public service client](#business-model-canvas-of-the-service-for-the-public-service-client)   
&emsp;4.2. [Sectors of the IOTCity service](#sectors-of-the-iotcity-service)   
5. [[Use cases](Use-cases-home)](#use-casesuse-cases-home)   
6. [Risks](#risks)   
7. [Requirements](#requirements)   
&emsp;7.1. [Functional requirements](#functional-requirements)   
&emsp;&emsp;7.1.1. [Requirements for the service](#requirements-for-the-service)   
&emsp;&emsp;7.1.2. [Requirements for the mobile application](#requirements-for-the-mobile-application)   
&emsp;&emsp;7.1.3. [Requirements for the web application](#requirements-for-the-web-application)   
&emsp;7.2. [Non-functional requirements](#non-functional-requirements)   
8. [Rough architecture of IOTCity service](#rough-architecture-of-iotcity-service)   
&emsp;8.1. [Sequence Diagram](#sequence-diagram)   
&emsp;8.2. [Deployment diagram](#deployment-diagram)   
9. [Risk based pre testing plan](#risk-based-pre-testing-plan)   
&emsp;&emsp;9.0.1. [Identified risks and test targets](#identified-risks-and-test-targets)   
10. [Publishing plan and order of importance](#publishing-plan-and-order-of-importance)   
&emsp;10.1. [Roadmap for the IOTCity service components](#roadmap-for-the-iotcity-service-components)   
&emsp;10.2. [Order of importance](#order-of-importance)   

<!-- /MDTOC -->

<hr>

# About the document
This document is a "living"-document, which is updated regularly. The structure can, and will be edited! The goal is to create a document which merges service design and software design together seamlessly.

## IOT CITY Service requirement specification
Document version number 0.3 28.6.2016

### Material classification

Public

### Permission

* Public (Idea: Marko "NarsuMan" Rintamäki 2016)

# Introduction

This document contains all required info for the execution of the IoT Challenge.
IoT Challenge is given to the Challenge Factory 2016 team and is carried out in summer 2016.
You can read more about Challenge Factory [here](https://github.com/JAMK-IT/challenge_factory_2016/wiki).

Goal of this Challenge is to gather interested students and organizations together. By solving problems and building systems we get to know what is happening in the wolrd of IoT services.

##Short product description and customer profile

IOTCity service is a reference implementation of the system, which is used to collect measurement data from towns sewer pipes.  
Example metrizable parameters include flow rate, waterlevel, electronicresistance and different alarm tiers.  
The industry of the service is chosen arbitrarily by buyer of the project but the project still answers to real world problems.  
The goal of the assignment is to introduce students to the problems of the IOT in as wide scope as possible.  

Implementation of the service is based on compatibility of few already existing softwares and technologies.

Coarse goal is to create reference implementation of the IOT measurement system, which allows gathering of the measurement data from fictional town district and saving it to the database.  
Intend is to visualize collected data and present it to be used in a control room like enviroment.

IOTCity service is proof of concept for a system that is capable of monitoring sewer network but the goal is to make system so scalable, that it can be used to monitor sewer system of a whole country.



## Buyer

Buyer to this reference service is Marko "NarsuMan" Rintamäki from JAMK in partership with N4S and Cyber Trust research programs.

Contact information (or link to project plan)
Marko.Rintamaki@jamk.fi
Piippukatu 2, 40100 Jyväskylä Room D555
(ask if Narsu wants his phonenumber here)

## Vendor

JAMK Challenge Factory 2016
Piippukatu 2, 40100 Jyväskylä

## Timetable

Timetable is directional and will be changed over time.

  * Initial timetable for whah9142@h9142:~/Documents/iotitude/IOTCity.wiki$ git status
On branch master
Your branch is up-to-date with 'origin/master'.

nothing to commit, working directory clean
t will be done and when

| Sprint | Start | End | | |
|:-----|:-----|:-----|:-----|:-----|
| Challenge Factory starting point | 16.5.2016 | 17.5.2016 |  | P1 |
| Orientation to the assignment and meeting with stakeholders | 18.5.2016 | |  | P1 |
| Orientation to companies | 23.5.2016 |  |  | P1 |
| Demos  | x.6.2016 |  | P1 |
| Finish  | 29.7.2016 |  | P1 |


# Identified stakeholders and customers to the service/software


## Identified stakeholders

* JAMK software-, network-, media- ja cybertechnology sectors
* Digia
* Digile N4S research program
* Digile Cyber Trust research program
* Tekes
* Challenge Factory 2016-group
* Other companies from this field

## Personas related to service

Identified personas, which are created to help develop service

  * [Residents ](personas)
  * [Office Installer](personas)
  * [Field Installer](personas)
  * [Enviroment official](personas)
  * [Official](personas)
  * [System Admininstrator](personas)
  * [Activist](personas)
  * [Tester](personas)

Others  
  * [IOTCity service provider/developer IoTitude](http://iotitude.github.io/)
  * [Network operator Overflow](https://overflowjamk.github.io/)
  * [Cloud infrastructure vendor Kumos](http://kumos.github.io/)
  * [Measuring device - HW ?](alijärjestelmä-mittalaite)

## Stakeholders map from the personas viewpoints

![](images/IoTitude-stakesholdermap.png)



## Customer Journey Map from the viewpoint of the field installer

Field installer installs measuring device to sewer pipe. It collects following parameters:

* Flow rate liter/hour
* Waterlevel
* Electricity resistance

![](images/Customer-Journey-Map-FI.png)

# Service Domain areas

IOTCity Service is consists of service itself and its sub systems.
Providers of subsystems  (19.5.2016 ) are:

* Overflow oy (produces SDN based network solution)
* Kumos oy (produces computing and machine resources to run the service)
* IOTCity service

Service providers neede to serve IOTCity service are located in these rooms

| Company | Office |
|:-----|:-----|
|IoTitude|D407|
|Kumos|D421|
|Overflow|D406.1|


## Business Model Canvas of the service for the public service client

![](images/BMC-newiteration.png)


## Sectors of the IOTCity service

| Component | Name |
|:--|:--|
| BigData-tietokannat | CityIOT-palvelun tietovarasto |
| Resident application |[Dashboard](subsystem-Dashboard) |
| Metering Middleware System | Kaa |
| SDN metering network | |
| Meter unit | [KaMU](subsystem-metering-unit) |
| Instapp |  [Instapp](subsystem-Instapp) |
| Service Execution Platform | |
| Service Operations |[Portal](subsystem-Portal) |
| MitSim-simulator ||
| SimDataGen-generator ||

![](https://www.lucidchart.com/publicSegments/view/f536f2d4-7456-4aa9-8660-6d43bee1d732/image.png)

# [Use cases](Use-cases-home)


# Risks

| RISK ID |	DESCRIPTION | CONSEQUENCES | (S)EVERITY | (P)ROBABILITY | WHO'S RESPONSIBLE? | SOLUTION |
|:----|:----|:----|:----|:----|:----|:----|:----|
| RISK01 | A member can't fulfill his/her duties on time | Sprint is delayed | S2 | P2 | - | Finish the previous tasks before the next sprint |
| RISK02 | Group doesn't understand what the client wants | Finished product doesn't match the client's expectations | S2 | P2 | - | Find out what has been understood correctly and start building on that |
| RISK03 | Timeschedule plannings are insufficient | Product is not finished on given delivery date | S3 | P3 | - | Spread the work tasks evenly |
| RISK04 | A group member disappears | The project is delayed | S2 | P3 | - | Keep the rest of the group functional |
| RISK05 | A group member gets ill | The project is delayed | S3 | P2 | - | Try to patch the ill persons contribution |
| RISK06 | Project group can't share work tasks | Some member are overworked while others have nothing to do | S2 | P3 | - | 	Try to include idle members to active tasks |
| RISK07 | Customer don't have time to meet | Problems to understand client | S2 | P3 | - | Try to get a meeting soon as possible |
| RISK08 | Customer disappears | The funding ends | S1 | P3 | - | Actively try to have contact with the customer |
| RISK09 | Workstation breaks | Can't work | S3 | P3 | - | All work should be kept backed up on the cloud |
| RISK10 | Chosen technologies don't work together | System architecture compromised | S2 | P2 | - | Find alternative ways to provide functionality |
| RISK11 | Members can't access the physical workspace |  Members are unable to work | S2 | P3 | - | Members should get keys to access the workspace |
| RISK12 | Assigned members are unable to understand their task | Members don't know what to do | S3 | P2 | - | Members should seek help from others and spend time learning the subject |
| RISK13 | Team member decides to leave on a vacation | A member is not available for work | S3 | P2 | - | Members should inform others as early as possible so they can adjust |
<!-- template: | RISK00 |  |  |  |  |  |  | -->

| CODE | DESCRIPTION |
|:----:|:----:|
| S1 | Serious trouble! |
| S2 | Project getting delayed |
| S3 | Little bit effect, able to handle |
| S666 | Comparable to catastrophic implosion of the very fabric of the world that renders the work of the team irrelevant |
| P1 | Very likely to happen |
| P2 | 50 / 60 |
| P3 | Not very likely |

# Requirements

###Subsystem Requirements

| Name | Status |
|:-----|:-----|
| [Mesos](sub-system-Mesos) |  |
| [SimDatGen (SDG)](sub-system-simdatagen) |  |
| [Dashboard](subsystem-Dashboard) |  |
| [Portal](subsystem-Portal) |  |
| [Instapp](subsystem-Instapp) |  |
| [Metering unit](subsystem-metering-unit) |  |
| [Rancher](subsystem-Rancher-ajoalusta) |  |
| [SDN](subsystem-SDN-verkkoratkaisu) |  |
| [MitSim](subsysten-MitSim-mittarisimulaattori) |  |


## Functional requirements

### Requirements for the service
| Requirement ID | Description | Type | Section | Responsible | Priority |
|:-----|:-----|:-----|:-----|:-----|:-----|
|YVS0001| The service has to have a public API and API documentation. |  |  |  |  |

<hr>

### Requirements for the mobile application
| Requirement ID | Description | Type | Section | Responsible | Priority |
|:-----|:-----|:-----|:-----|:-----|:-----|
|YVM0001| The mobile application has to work on Android 4.x and newer. | Technical | Mobile application |  | P1 |
|YVM0002| Installer mobile application has to have a function to enable installed device for reading. |  | Mobile application |  |  |
|YVM0003| The mobile application has to able to receive and show work assignments. |  | Mobile application |  |  |

<hr>

### Requirements for the web application
| Requirement ID | Description | Type | Section | Responsible | Priority |
|:-----|:-----|:-----|:-----|:-----|:-----|
|YVW0001| Service web page has to work on most new web browsers. | Technical | Web page |  | P1 |
|YVW0002| Service web page has to have an option to show information on critical failures. | Implementation | Web page |  | P2 |
|YVW0003| Administrator view of the service web page has to have a function to reboot a device. | Manageability | Web page |  |  |
|YVW0004| Administrator view of the service web page has to have a function to send service requests to installer. | Maintainability | Web page |  |  |
|YVW0005| Installer view of the service web page has to have a function to add a new device to map. | Manageability | Web page |  |  |
|YVW0006| Installer view of the service web page has to have a function to remotely push updates to devices. | Maintainability | Web page |  |  |
|YVW0007| Installer view of the service web page has to have a function to remotely configure devices. | Maintainability | Web page |  |  |
|YVW0008| Installer view of the service web page has to have a function to enable or disable the reading of a device. |  | Web page |  |  |
|YVW0009| Administrator and installer views of the service web page has to have an option to list all the devices. | Implementation | Web page |  |  |
|YVW0010| Service web page has to have a function to search nearest measurement meters by address. | Implementation | Web page |  | P3 |
|YVW0011| Installer view of the service web page has to have a function to send work assignments. |  | Web page |  |  |
<hr>

## Non-functional requirements

| Requirement ID | Description | Type | Section | Responsible | Priority |
|:-----|:-----|:-----|:-----|:-----|:-----|
|VAL0201| The service has to be able to scale up to 1000 measurement menters. | Scalability |  |  | P1 |
|VAL0202| Availability of the service has to be 99.1 % | Stability |  |  | P5 |
|VAL0203| User information has to be encrypted. | Security |  |   | P3 |
<hr>

* Legends: P1 = Very important, P3 = Essential, P5 = Trivial




# Rough architecture of IOTCity service

![](images/overall3.png)

<!--

  * Tämä osio voidaan sisällyttää osaksi teknistä suunnittelua.
  * Vaatimusmäärittelyssä voi kuitenkin olla  hyvä tarvittaessa kuvata yleistä totetutusta ja siihen liittyviä ongelmakohtia



   * [Esimerkki elävästä elämästä](https://confluence.csc.fi/display/OPHPALV/Koodistopalvelun+tekninen+dokumentaatio)


-->


## Sequence Diagram

![](images/architecture/kamu-activation-sequence.png)
<!--

  * Sekvenssikuvalla on aika kätevä esittää muutakin

![](https://en.wikipedia.org/wiki/File:CheckEmail.svg)

-->

## Deployment diagram

<!--

  * Vaatimusmäärittelyssä tämä saattaa olla yksi hyödyllisimpiä UML-kuvauksia ?
  * Miten ohjelmisto/palvelu tulee karkeasti toimimaan osana vanhaa totetutusta..
  * Miten olemassa oleva järjestelmä tulee karkeasti toimimaan

![](https://www.lucidchart.com/publicSegments/view/6f727a36-f880-4dca-b5ac-133f6f860697/image.png)
-->

# Risk based pre testing plan

### Identified risks and test targets

<!--
Jaakko tekee

  * Riski -> Testaustarve
  * Vaatimus -> Testaustarve

-->


#  Publishing plan and order of importance

## Roadmap for the IOTCity service components
![Roadmap for the IOTCity service components](images/IOTCity-Roadmap_transparent.png)

<!--

Julkaisujärjestys ei aina ole lineaarinen. [Ks. Kriittinen polku](https://fi.wikipedia.org/wiki/Kriittinen_polku)
Joskus se saattaa tuntua siltä: [Release Plan](https://wiki.documentfoundation.org/ReleasePlan)

-->
## Order of importance

| Subsystem | Importance |
|:-----|:-----|
| [SimDatGen (SDG)](sub-system-simdatagen) | P1 |
| [Dashboard](subsystem-Dashboard) | P3 |
| [Portal](subsystem-Portal) | P2 |
| [Instapp](subsystem-Instapp) | P2 |
| [Metering unit](subsystem-metering-unit) | P1 |
| [Rancher](subsystem-Rancher-ajoalusta) | P2 |
| [SDN](subsystem-SDN-verkkoratkaisu) | P2 |

P1 = Critical  
P2 = Essential  
P3 = Trivial, can be presented with mockpup  


<<<<<<< HEAD
[Back to top](#)  
=======
[Back to top](#)  
>>>>>>> c5cbf3820c12b61309c3b80edb015ff08aa9d82f
