![](https://raw.githubusercontent.com/wiki/IoTitude/IOTCity/images/logo/IoTitude_logo_subtitle.png "Logo of the IoTitude")

<!--This wiki-document's structure is based upon the following source.
http://www.cs.tut.fi/ohj/dokumenttipohjat/pohjat/suunnittelu/hytt_drsuunnittelu.doc
Thank you for the original creators!-->

<!-- MDTOC maxdepth:6 firsth1:1 numbering:0 flatten:0 bullets:1 updateOnSave:1 -->

   - [The Purpose and coverage](#the-purpose-and-coverage)   
   - [Product and the environment](#product-and-the-environment)   
   - [Definitions, notations and abbreviations](#definitions-notations-and-abbreviations)   
- [System overview](#system-overview)   
   - [Application area's description](#application-areas-description)   
   - [System's relation with its environment](#systems-relation-with-its-environment)   
   - [Setup-environment](#setup-environment)   
   - [Software-environment](#software-environment)   
   - [Solution's essential preconditions](#solutions-essential-preconditions)   
- [Description of the architecture](#description-of-the-architecture)   
   - [Designing principles](#designing-principles)   
      - [KaMU activation process](#kamu-activation-process)   
      - [BaasBox JSON data format](#baasbox-json-data-format)   
- [Module descriptions](#module-descriptions)   
   - [BaasBox](#baasbox)   
      - [Module overview](#module-overview)   
      - [Interface functions](#interface-functions)   
      - [Implementation of the module](#implementation-of-the-module)   
      - [Error handling](#error-handling)   
   - [Instapp](#instapp)   
      - [Module overview](#module-overview-1)   
      - [Interface functions](#interface-functions-1)   
      - [Implementation of the module](#implementation-of-the-module-1)   
      - [Error handling](#error-handling-1)   
   - [Portal](#portal)   
      - [Module overview](#module-overview-2)   
      - [Interface functions](#interface-functions-2)   
      - [Implementation of the module](#implementation-of-the-module-2)   
   - [KaMU](#kamu)   
      - [Module overview](#module-overview-3)   
      - [Interface functions](#interface-functions-3)   
      - [Implementation of the module](#implementation-of-the-module-3)   
      - [Error handling](#error-handling-2)   
   - [AdminKaMU-REST](#adminkamu-rest)   
      - [Module overview](#module-overview-4)   
      - [Interface functions](#interface-functions-4)   
      - [Error handling](#error-handling-3)   
   - [AdminKaMU](#adminkamu)   
      - [Module overview](#module-overview-5)   
      - [Interface functions](#interface-functions-5)   
      - [Implementation of the module](#implementation-of-the-module-4)   
      - [Error handling](#error-handling-4)   
   - [Testchain](#testchain)   
      - [Module overview](#module-overview-6)   
      - [Interface functions](#interface-functions-6)   
      - [Implementation of the module](#implementation-of-the-module-5)   
      - [Error handling](#error-handling-5)   
- [Abandoned implementation options](#abandoned-implementation-options)   
- [Thoughts of follow-up development](#thoughts-of-follow-up-development)   

<!-- /MDTOC -->

<hr>

## The Purpose and coverage

This document contains technical documentation of the IOTCity service.

Goal of Challenge Factory 2016 is to gather interested students and organizations together. By solving problems and building systems we get to know what is happening in the world of IoT services.

## Product and the environment

IOTCity services purpose is to provide real time information about different parameters of sewer water. These are:
* Water level
* Flow rate
* Electronic conductivity

IOTCity is IoT based service, so its backend is varied bunch of technologies and services, but for the customer to there is only need for a computer with a browser and access to internet.  



## Definitions, notations and abbreviations

IoT = (Internet of Things) consist of all the devices connected to the Internet   
Backend = Consists of all things that are required for the service to run that are invisible to the customer.  
KaMU = Measurement unit software. When spoken means software and physical measurement unit  
AdminKaMU = Administration tool to control, update and profile KaMU measurement units  
API = programming interface which allows different services to exchange data  
Service = In non technical context it means the IOTCity service. In technical context it means some part of the whole system, which can be used by other parts of the system  
Subsystem = Parts of the IOTCity service [listed here](https://github.com/IoTitude/IOTCity/wiki/Requirement-Specification#sectors-of-the-iotcity-service)  
SDN = Software defined network, which is used to add security to our connection between KaMUs and backend
SDN controller = Controls traffic from the Internet to IOTCity servers   
SUT = System under test. Used in testing  
Scrum = [Agile software development framework](https://en.wikipedia.org/wiki/Scrum_(software_development)  
Backlog = Board where development team gathers tasks which to execute on sprint  
Sprint = basic time unit of development team (we used two week sprints)
Techonology stack = Concept that consists of all of the technologies used on development


# System overview

IOTCity service is provided as a whole package to the customer. Customer don't have to take care of backend or KaMUs, but IoTitude, the service provider will provide all of these.  
Also maintanence of the KaMUs is done by IoTitude.

KaMUs are installed to desired knot areas of sewer system to get most comprehensive image of the status of the sewer network and condition of it.
There is no need to dig sewer pipes from the ground, but use already available manholes as a metering spot.

Customer gets valuable data about their sewer system condition.  
First of all the condition of the pipes can be measured by the electronic conduction, because this gives clear image of how much groundwater is leaking to pipes.  
Water level and flow rate gives clear image of the load the sewer system is on at any given moment.  
These are great information when there is need to plan for expansions or maintenance of the sewer system.


## Application area's description

Our service is a working proof of consept of the IoT based metering system.  
This service is designed to sewer system of communities, cities and countries.
Geographical area or number of KaMUs is not the problem because this service is designed to be scalable to any size.


## System's relation with its environment

KaMUs are designed to be installed to manholes so there is no need to modify sewer system.  

For service to work as effective and to provide most relevant data to customer positioning of the KaMUs must be planned with professionals, that are aware of the complexity of the matter and are familiar on how given sewer system is designed to work.

## Setup-environment

Networking between KaMUs and backend infrastructure is run through SDN network provided by Overflow. System will function without SDN but then it becomes more vulnerable.

All subsystems are run in Docker containers so there is no specific requirements for the server units.  
For added security we are using SDN technology to be sure that measurement data is not manipulated on the way to our servers.



## Software-environment

* [BaasBox 0.9.5](https://github.com/IoTitude/BaasBox)

* [Instapp](https://github.com/IoTitude/Instapp)
  * Ionic Framework 1.7.14
  * BaasBox 0.9.5


* [Portal](https://github.com/IoTitude/Portal)
  * NodeJS 6.X
  * Angular2 rc 6
    * [Package.json for dependencies](https://github.com/IoTitude/Portal/blob/master/package.json)
  * [Custom BaasBox service plugins](https://github.com/IoTitude/Portal/tree/master/app/services)


* [KaMU and AdminKamu](https://github.com/IoTitude/KaMU)
  * Kaa 0.9.0
  * Oracle JDK 8
  * MariaDB 5.5
  * Zookeeper 3.4.5
  * Cassandra 3.5
  * Baasbox 0.9.5
  * OrientDB 1.7.10


* [AdminKaMU-REST](https://github.com/IoTitude/AdminKaMU-REST)
  * GlassFish 4.1
  * Oracle JDK 7 Update 65+
  * Postman Chrome App 4.4.2
  * Google Chrome Version 51.0.2704.106 (64-bit)
  * Cloned AdminKaMU-REST
  * WizTools.org RESTClient 3.6


* [SimDataGen (SDG)](https://github.com/IoTitude/SimDataGen)
  * Python 2.7.6
  * Cassandra 2.2.6.
  * cqlsh 5.0.1.
  * pip 8.1.2.
  * matplotlib 1.3.1
  * SimDataGen repository


* [KaaContainer](https://github.com/IoTitude/KaaContainer)
  * Kaa 0.9.0
  * MariaDB 5.5
  * Cassandra 2.2.6
  * ZooKeeper 3.4.6


* [Testchain](https://github.com/IoTitude/Jenkins)
  * Jenkins 1.651.2
  * docker  Version  1.11.2
  * java version "1.8.0_91"
  * Mozilla firefox 46.0
  * Robot Framework 3.0 (Python 2.7.6 on linux2)
  * Robot Framework-ExtendedSelenium2Library 0.9.1
  * Karma 1.1.2
  * Karma-jasmine 1.0.2
  * Karma-phantomjs-launcher 1.0.1


## Solution's essential preconditions

For customer the only demand is to have KaMU locations assigned. After that IoTCity installer will proceed to install KaMUs and activate them for reading.  
To view information customer need computer with the internet access and login credentials for IOTCity service site: Portal.

# Description of the architecture


## Designing principles

Our service is designed to be run in Docker containers. This will give us ability to deploy our service components to servers with varied hardware and operating systems.  
Our solution consists of as much ready made components as possible to accerlate software development.  
Also most of our technologies are cutting edge and constantly evolving, so some solutions made are not going to work if same versions are not used to construct this again.

### KaMU activation process

![kamu-activation-sequence.png](images/architecture/kamu-activation-sequence.png)

### BaasBox JSON data format

[Instapp/Data specification](https://github.com/IoTitude/Instapp/wiki/Data-specification)


# Module descriptions

## BaasBox

### Module overview

BaaxBox works as an backend for Instapp, Portal and AdminKamu.  
It has KaMU database that holds information about active measurement units.  
Also it was planned to have user database, but it was not implemented due to time restrictions.  
It has plugins that integrate different system components together.
### Interface functions

* REST Api
  * login
  * getKamuCollection
  * getProfileCollection
* BaasBox plugin Api
  * Update profile
  * Update software
  * Restart
  * Enable/disable KaMU toggle
  * Check enabled/disabled status of the device for the SDN controller
### Implementation of the module

Lightweight library with shared functions. Basic javascripting.
It uses BaasBoxes REST Api and builds on that.
### Error handling

Basic try/catch error handling. Returns error messages.

## Instapp

### Module overview

Instapp is installation software for installer of the measurement unit. It is run on android phone.  
It uses BaasBox as a backend and database.  
It can set KaMUs to enabled or disabled state.
### Interface functions

* List all KaMUs
* QR reader
* Toggle KaMU status
* login
### Implementation of the module

It uses Ionic Framework which is 100% re-usable.  
BaasBox is re-usable. Everything else is angular specific.
It is written with simplicity in mind but executed as complex as possible.
### Error handling


Error handling could be more robust, but it returns basic errors.

## Portal
### Module overview

Portal is used as a tool to view status of the system components and manage KaMUs. It uses BaasBox plugins to manage KaMUs.  
It also uses Zeppelin and Spark to mine and draw charts of measurement data.
### Interface functions

* View status of the system components (Kaa, Cassandra and BaasBox)
* Downloading of the measurement data was not implemented due to time limitations
* List of KaMUs
  * Update, change profile and boot KaMUs
  * View recent measurement data of single KaMU as a chart
### Implementation of the module

Portal uses BaasBox plugins to manage KaMUs.  
View components are done with basic html/css and javascript, angular2-material and ng2-material. Components and are re-usable and are re-used in component many times.  

## KaMU

### Module overview

KaMU is measurement application that is located inside measurement unit in sewer.  
It is used to send measurement data from measurement unit to IOTCity backend.

### Interface functions

* Send registration information to AdminKaMU-REST
* Receive profiles
* Update KaMU
* Reboot
* Send measurement data to backend
### Implementation of the module

KaMU uses a lot of Kaa platforms functions. Most complexity comes with the implementation parts with Kaa.
Led class can be reused to any raspberry pi device.  
All events work with most of Kaa versions with some minor configurations.
### Error handling

Error handling is handled with try catch sequencing the code.

## AdminKaMU-REST

### Module overview

AdminKaMU-REST is a management service for KaMU devices.  
User can control KaMUs with Portal service. All commands go through BaasBox to AdminKaMU-REST.
### Interface functions

* Transmit data in between BaasBox and AdminKaMU
### Error handling

* For most of the project it has returned 500 response
## AdminKaMU

### Module overview

AdminKaMU-REST is a management tool for KaMU devices.  
User can control KaMUs with Portal service. All commands go through AdminKaMU-REST to AdminKaMU.
### Interface functions

* Fetch all devices from BaasBox
* Register devices to BaasBox
* Import its own endpoint hash to BaasBox
* Send profile change, reboot and update calls to KaMUs
### Implementation of the module

Event and BaasBox classes can be re-used.
### Error handling

* For most of the project it has returned 500 response

## Testchain

### Module overview

Testchain is for developer to get instant feedback of his committed change.  
It fetches latest builds of Instapp and Portal and runs end to end tests against them.
### Interface functions

* Fetch newest builds of Instapp and Portal from repositories
* Fetch newest tests from test repository
* Run tests
* Return test results
### Implementation of the module

Jenkins setup can be re-used out-of-the-box.  
Other containers are specifically fabricated to do particular things.
Script that is run inside container is usually more complex than the container creation script.  
Tests and container configuration files can be copied and altered easily.
### Error handling

If something broke while building SUTs or tests there is cleaner Jenkins job, that destroys all the containers started by Jenkins.

# Abandoned implementation options

When [requirements specification](https://github.com/IoTitude/IOTCity/wiki/Requirement-Specification) is compared to ready PoC there are some usecases that were not implemented.  
This is because we worked on scrum development mode which focuses to prioritize backlog items and deliver working product every sprint. This allowed us to focus getting most critical functions to work and deliver working solution on time.  
Dashboard application was left to mockup stage, because that was not important when looking at the epic story and its requirements.
Also functionality of Portal was stripped to demonstrate our technology stack working end to end.


# Thoughts of follow-up development

If we would have month or two more time we would focus on hardening our technology stack and work on edge cases.  
Zeppelin and Spark or some similar data mining and presentation software would be properly put to container.  
There should be more test cases written to recognize edge cases and to fill pass requirements.  
Running in Rancher environment could be optimized and our KaMU developers feel like KaMU should be rewritten.  
Client server development will be continued. Port opening will be automated and connection handling stabilized at least up to 1000 connections.


[Back to top](#)  
