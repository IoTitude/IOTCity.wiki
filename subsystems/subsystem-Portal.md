![](https://raw.githubusercontent.com/wiki/IoTitude/IOTCity/images/logo/IoTitude_logo_subtitle.png "Logo of the IoTitude")

* Person in charge of the feature:
* Status (Approved/Denied)

<!-- MDTOC maxdepth:6 firsth1:1 numbering:1 flatten:0 bullets:0 updateOnSave:1 -->

1. [Description](#description)   
2. [Status and release map](#status-and-release-map)   
3. [Use Cases](#use-cases)   
4. [User Stories](#user-stories)   
5. [View Mockup](#view-mockup)   
6. [Functional Requirements](#functional-requirements)   
7. [Non-Functional Requirements](#non-functional-requirements)   
8. [Definitions](#definitions)   
&emsp;8.1. [User groups and permissions](#user-groups-and-permissions)   
&emsp;&emsp;8.1.1. [Environment Official](#environment-official)   
&emsp;&emsp;8.1.2. [Office Installer](#office-installer)   
&emsp;&emsp;8.1.3. [Service Administrator](#service-administrator)   
9. [Testing Notes](#testing-notes)   

<!-- /MDTOC -->

<hr>

# Description

Portal is an overview and maintanence tool of the components of the system. It allows user too get crasp of the current status of the backend, condition of the meters and measurements in one view.
Portal customizes to the needs of the different usergroups.

# Status and release map

| Status | Step |
|:----|:----|
| Accepted | Wireframe views |
| Accepted | Map integration |
| Accepted | Login system |
| Accepted | Database connection |
| Accepted | Kaa integration |
| Denied | Ticket system |
| Accepted | Styles |
| Accepted | Data visualization |
| Accepted | Message system |


##Release plan

#Release plan for Portal 0.1
| Feature | Status |
|:----|:----:|
|Wireframe views| Done |
|Map integration| - |
|Login system| Done |

#Release plan for Portal 0.2

| Feature | Status |
|:----|:----:|
|Database connection| - |
|Kaa integration| - |
|Data visualization tests| - |
|BaasBox services| - |

#Release plan for Portal 0.3

| Feature | Status |
|:----|:----:|
|Styles| - |
|Data visualization| - |
|Message system| - |

# Use Cases

## Accepted use cases

* [Office Installer: Update and configure measurement meters](Update-measurement-meters)
* [Office Installer: Get detailed overview](Get-detailed-overview-office)
* [Service administrator: Overview backend and system components](Overview-backend)

## Declined use Cases

* [Office Installer: Receive work assignments](Receive-work-assignments)
* [Service administrator: Get detailed overview](Get-detailed-overview)
* [Service administrator: Make service requests / tickets](Make-service-requests)
* [Service administrator: Distribute information to users](Distribute-information-to-users)
* [Service administrator: List malfunctioned devices](List-malfunctioned-devices)

# User Stories

* As Office Installer I would like to see general overview of the system
*  As Office Installer I would like to see meters, that are in non working state to get them up and running again
*  As Office Installer I would like to see if there are new updates available for measurement meters
*  As a Service administrator I would like to get information about critical failures to be able to take actions upon them
* As a Service administrator I would like to list malfunctioning devices

## Declined user stories

* As Office Installer I would like to see issued tickets on general overview to be able to process them faster
*  As a Office Installer/ Service administrator I would like to see if pipe network functions normally
* As a Service administrator I would like to install assignment for install and repair
* As a Service administrator I would like to make service tickets
* As a Service administrator I would like to distribute information to users as easy as possible

# View Mockup

[Mockup made with Ninjamock](http://ninjamock.com/s/R9HJD)  
[Mockup made with FluidUI](https://www.fluidui.com/editor/live/preview/p_ATuJSUaPk9wtTt78KovlDBSTf5r2qsds.1467788562669)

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

* Portal is available as a website for user (supported browsers in Technical Documentation)
* Different usergroups have different views of the Portal (Usergroups listed in Definitions)
* In Portal there is:
 * Message area for available updates, alerts about meters or system and alerts about unusual measurement data or critical failures
 * General overview of the sewer network on map
 * Some essential data mined from measurement meters data (average water level etc?)
 * Get raw data from database as downloadable .csv
 * List of all KaMUs and ability to:
	  * Add
	  * Delete
	  * Update
	  * Boot  


# Non-Functional Requirements

* Portal must be easy to use and provided language its user understands
* Portal inherits its visual appearance from IOTCity Style Guide

# Definitions

## User groups and permissions

### Environment Official

* Login required
* Essential data mined from measurement meters data (average water level etc?)
* Raw data from database downloadable as .csv or other similar format

### Office Installer

* Login required
* General overview of the system components
* Essential data mined from measurement meters data (average water level etc?)
* Raw data from database downloadable as .csv or other similar format
* Message area with available updates, alerts about meters or system and alerts about unusual measurement data
* List of all devices and their status
* Ability to update meters
* View to read full information about tickets

### Service Administrator

* Login required
* General overview of the system components
* Essential data mined from measurement meters data (average water level etc?)
* Raw data from database downloadable as .csv or other similar format
* Message area with available updates, alerts about meters or system and alerts about unusual measurement data
* List of all devices and their status
* View to make and send tickets


# Testing Notes

* User feedback should be taken into account as early as possible.
* There will be automated tests ([example](test-verify-metering-unit-activation))
