![](https://raw.githubusercontent.com/wiki/IoTitude/IOTCity/images/logo/IoTitude_logo_subtitle.png "Logo of the IoTitude")

* Person in charge of this subsystem: Timo Saukonoja
* Status (Accepted)

<!-- MDTOC maxdepth:6 firsth1:1 numbering:1 flatten:0 bullets:0 updateOnSave:1 -->

1. [Description](#description)   
2. [Use Cases](#use-cases)   
3. [User Stories](#user-stories)   
4. [Mock](#mock)   
5. [Functional requirements](#functional-requirements)   
6. [Non-functional requirements](#non-functional-requirements)   
7. [Limitations](#limitations)   
8. [To be noted in testing:](#to-be-noted-in-testing)   
9. [Status/Timetable/Roadmap](#statustimetableroadmap)   

<!-- /MDTOC -->

<hr>

# Description

Kakke Meter Unit or KaMU is a modular sewer metering system that can be modified to perform variety of measurements related to sewer management.

KaMU can be fitted with variety of sensors ranging from simple water level sensor to more complicated water flow sensors for your measuring and budget needs.

KaMU uses Kakke1.0 software to provide an IOT based solution of todays technology.


# Use Cases

These use cases can be used for approval test.

* [Field Installer - Enable meter after installation](Enable-the-meter-after-installation)
* [Field Installer - Verify installation](Verify-the-installation)
* [Office Installer - Update meters](Update-measurement-meters)


# User Stories

* _As Field installer I want to be able check if I have the right meter on the right site_
* _As Field installer I want to be able to make fast and easy placement on measuring site_
* _As Field installer I want to be able to easily turn on the measuring unit_
* _As Field installer I want to be able to see if connection is alive after meter has been enabled for reading_
* _As Office installer I want to be able to see when the measuring unit has been turned on_
* _As Office installer I want to be able to see if the connection is alive_
* _As Office installer I want to be able to update the software remotely from my office_
* _As Office installer I want to be able to boot the measuring unit remotely_
* _As Office installer I want to be able to see if the measuring unit is collecting data_


# Mock

KaMU will use a single led to produce information about the state of the connection.
![](http://www.instructables.com/files/orig/FTV/ZP2J/IIYWUY07/FTVZP2JIIYWUY07.jpg)
![](http://www.modmypi.com/image/data/tutorials/new-modmypi-raspberry-pi-case/Case_1.jpg)


# Functional requirements

* Measuring units come pre-installed from the provider
* Measuring units have a unique QR-code
* Measuring units are easily placed to measuring site
* Measuring units has indicating led to produce information about their state(1 Hz when waiting activation, 0.5 Hz when connecting, continuous when all OK).
* Measuring units have a unique MAC-address
* Measuring units have fixed cable for connecting to Metering service
* Measuring units connect to Metering service
* Measuring units can be fitted with different compositions of sensors
* Measuring units can be profiled to perform different kinds of measurements (default water level)
* Measuring units can be configured to send data in different intervals (0.1s-3600s)
* If the software tilts it will be automatically restarted within five minutes
* The software can be updated automatically and remotely



# Non-functional requirements

* Single measuring unit cannot cost more than 100€.
* Measuring unit cannot be more than 15 cm wide, 15 cm tall and 8 cm thick.


# Limitations

*


# To be noted in testing:

*
*


# Status/Timetable/Roadmap

![](http://i.imgur.com/TM6azXy.png)

| Status | |
|:----:|:----:|
| Hyväksytty/ Hylätty | - |
