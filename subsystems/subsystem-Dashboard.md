![](https://raw.githubusercontent.com/wiki/IoTitude/IOTCity/images/logo/IoTitude_logo_subtitle.png "Logo of the IoTitude")

* Person in charge of the feature:
* Status (Approved/Denied)

<!-- MDTOC maxdepth:6 firsth1:1 numbering:1 flatten:1 bullets:0 updateOnSave:1 -->

1. [Description](#description)   
2. [Status and release map](#status-and-release-map)   
2.1. [Release plan](#release-plan)   
2.1.1. [Release plan for Dashboard 0.1](#release-plan-for-dashboard-01)   
2.1.2. [Release plan for Dashboard 0.2](#release-plan-for-dashboard-02)   
2.1.3. [Release plan for Dashboard 0.3](#release-plan-for-dashboard-03)   
3. [Use Cases](#use-cases)   
4. [User Stories](#user-stories)   
5. [View Mockup](#view-mockup)   
6. [Functional Requirements](#functional-requirements)   
7. [Non-Functional Requirements](#non-functional-requirements)   
8. [Definitions](#definitions)   
8.1. [User groups and permissions](#user-groups-and-permissions)   
8.1.1. [Resident](#resident)   
9. [Testing Notes](#testing-notes)   

<!-- /MDTOC -->

<hr>

# Description

Dashboard in an overview of the components of the system. It allows user too get crasp of the current status of the backend, condition of the meters and measurements in one view.
Dashboard customizes to the needs of the different usergroups.

# Status and release map

| Status | Step |
|:----|:----|
| Accepted | Wireframe views |
| Accepted | Map integration |
| Accepted | Database connection |
| Accepted | Message system |
| Accepted | Kaa integration |
| Accepted | Styles |
| Accepted | Data visualization |

## Release plan

### Release plan for Dashboard 0.1
| Feature | Status |
|:----|:----:|
|Wireframe views| - |
|Map integration| - |

### Release plan for Dashboard 0.2

| Feature | Status |
|:----|:----:|
|Database connection| - |
|Kaa integration| - |
|Data visualization tests| - |

### Release plan for Dashboard 0.3

| Feature | Status |
|:----|:----:|
|Styles| - |
|Data visualization| - |
|Message system| - |


# Use Cases

<!--
* [Office Installer: Receive work assignments](Receive-work-assignments)
* [Office Installer: Update and configure measurement meters](Update-measurement-meters)
* [Office Installer: Get detailed overview](Get-detailed-overview-office)
* [Service administrator: Get detailed overview](Get-detailed-overview)
* [Service administrator: Make service requests / tickets](Make-service-requests)
* [Service administrator: Distribute information to users](Distribute-information-to-users)
* [Service administrator: List malfunctioned devices](List-malfunctioned-devices)-->
* [Resident: Overview the sewer network](Overview-the-sewer-network)


# User Stories
<!--
* As Office Installer I would like to see general overview of the system
* As Office Installer I would like to see issued tickets on general overview to be able to process them faster
*  As Office Installer I would like to see meters, that are in undesiriable status to get them back online
*  As Office Installer I would like to see if there are new updates available for measurement meters
*  As a Office Installer/ Service adminstrator I would like to see if pipe network functions normally
*  As a Service adminstrator I would like to get information about critical failures to be able to take actions upon them
* As a Service adminstrator I would like to install assignment for install and repair
* As a Service adminstrator I would like to make service tickets
* As a Service adminstrator I would like to distribute information to users as easy as possible
* As a Service adminstrator I would like to list malfunctioned devices
-->
* As a Resident I would like to get overview of the sewer network functionality on my neighbourhood

# View Mockup

[Mockup of the application for the Citizen](http://ninjamock.com/s/BG5DD)  
[Interaction demo of the application for the Citizen](https://www.dropbox.com/s/3i517co1jcqqi7h/dashboard_demo_uusi.mp4?dl=0)
<!--
office installerin appis
graafit yms detailed lehdelle
tiketit paremmin näkyviin


messaget mitä OI kiinnostaa
ticketit
service requestit (asennus, update yms)
karttanäkymä tärkeämpi system adminidsratrislqawer


meters= listassa suoraan täppä onko hengissä

Tietona milloin viimeksi ollut päällä. päivitetty ymsymsym.


Kartassa mittari nodet värikoodattu vihr, kelt, pun... harmaa Parametristä pitää sopia

dropdown: ID, päivitykset, koneen tila, koneen kunto.

Graafit voisi klikatessa laajentua
Karttaan checkbox, jolla valita (näkyykö putket, mikä parametri mittari nodella värikoodataan)
-->


# Functional Requirements

* Dashboard is available as a website for user _(supported browsers in [Technical Documentation]())_
* Different usergroups have different views of the Dashboard _(Usergroups listed in [Definitions](#definitions))_
* In Dashboard there is:
 * Message area for available updates, alerts about meters or system and alerts about unusual measuerement data
 * General overview of the sewer network on map
 * Some essential data mined from measurement meters data (average water level etc?)

# Non-Functional Requirements

* Dashboard must be easy to use and provided language its user understands
* Portal inherits its visual appearance from IOTCity Style Guide

# Definitions

## User groups and permissions

### Resident

* No login required
* General view
* Search basic information based on address (average water level etc?)
* essential data mined from measurement meters data (average water level etc?)

# Testing Notes

* User feedback should be taken into account as early as possible.
* There will be automated tests ([example](test-verify-metering-unit-activation))
