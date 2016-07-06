![](https://raw.githubusercontent.com/wiki/IoTitude/IOTCity/images/logo/IoTitude_logo_subtitle.png "Logo of the IoTitude")

* Person responsible: Ruben Laube-Pohto
* Status: Accepted

<!-- MDTOC maxdepth:6 firsth1:1 numbering:1 flatten:0 bullets:0 updateOnSave:1 -->

1. [Description](#description)   
2. [Use Cases](#use-cases)   
3. [User Stories](#user-stories)   
4. [View Mockup](#view-mockup)   
5. [Functional Requirements](#functional-requirements)   
6. [Non-Functional Requirements](#non-functional-requirements)   
7. [Definitions](#definitions)   
8. [Release Plan](#release-plan)   
9. [Testing Notes](#testing-notes)   

<!-- /MDTOC -->

<hr>

# Description

The [Field Installer](persoonakuvaukset/#asentaja-2) uses the mobile application to inform IOTCity service that a metering unit has been installed and that it's enabled for reading.

# Use Cases

* [Receive work assignments from office installer](Receive-work-assignments-from-office-installer)
* [Enable the meter after installation](Enable-the-meter-after-installation)
* [Verify the installation](Verify-the-installation)

# User Stories

* As a Field Installer I need to be able to activate the metering unit for reading with the mobile application.
* As a Field Installer I want to be able to see the installable metering units as a list on the smart phone's screen.
* As a Field Installer I want to be able to receive work assignments from the [Office Installer](persoonakuvaukset/#asentaja-1) in order to know what and where to install.
* As a Field Installer I want to be able to choose a metering unit from the list in order to activate the unit.
* As a Field Installer I want to be able to deactivate a metering unit.
* As a Field Installer I want to be able to replace a previously installed metering unit.
* As a Field Installer I want to be able to verify that a enabled metering unit has established a connection and is working normally by looking at a LED on the metering unit.
* As a Field Installer I want to know if the activation has been registered.
* As a Field Installer I want to be able to verify that the installation is made on the right spot with the right metering unit (MAC identification) in order to enable reading.
* As a Field Installer I want to be able to view the current activation status of a metering unit.
* As a Field Installer I want to be able to find the metering unit I'm installing from the task list by reading a QR code.

# View Mockup

[Mock up side menu](http://ninjamock.com/s/R23TD)  
[Mock up tabbed](https://ninjamock.com/s/BMLSD)  
[Mock up tabbed up](http://ninjamock.com/s/55VSD)

# Functional Requirements

* Metering unit has a fixed MAC address.
* Field Installer has a personal user name and password that is used for authentication.
* Identification is required in order to complete installation.
* Metering unit's information is relayed from Instapp database (BaasBox, OrientDB) to SDN cloud.
* Unauthorized calls to existing endpoints return code 404 for security reasons.
* Can read MAC address from QR code.

# Non-Functional Requirements

* Activation of a metering unit must not take longer than one minute.
* Deactivation of a metering unit must not take longer than one minute.
* User receives feedback on success or failure.
* Portal inherits its visual appearance from IOTCity Style Guide

# Definitions

* Communication between Instapp and BaasBox follows the REST principle.
* Communication between BaasBox and SDN application also follows the REST principle.

# Release Plan

[Instapp release plan](https://github.com/IoTitude/Instapp/wiki/Release-Plan)

# Testing Notes

* User feedback should be taken into account as early as possible.
