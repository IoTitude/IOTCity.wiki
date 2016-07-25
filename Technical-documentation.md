![](https://raw.githubusercontent.com/wiki/IoTitude/IOTCity/images/logo/IoTitude_logo_subtitle.png "Logo of the IoTitude")

<!--This wiki-document's structure is based upon the following source.
http://www.cs.tut.fi/ohj/dokumenttipohjat/pohjat/suunnittelu/hytt_drsuunnittelu.doc
Thank you for the original creators!-->


<!-- MDTOC maxdepth:6 firsth1:1 numbering:1 flatten:0 bullets:0 updateOnSave:1 -->

1. [Introduction](#introduction)   
&emsp;1.1. [The Purpose and coverage](#the-purpose-and-coverage)   
&emsp;1.2. [Product and the environment](#product-and-the-environment)   
&emsp;1.3. [Definitions, notations and abbreviations](#definitions-notations-and-abbreviations)   
&emsp;1.4. [References](#references)   
&emsp;1.5. [Document overview](#document-overview)   
2. [System overview](#system-overview)   
&emsp;2.1. [Application area's description](#application-areas-description)   
&emsp;2.2. [System's relation with its environment](#systems-relation-with-its-environment)   
&emsp;2.3. [Setup-environment](#setup-environment)   
&emsp;2.4. [Software-environment](#software-environment)   
&emsp;2.5. [Solution's essential preconditions](#solutions-essential-preconditions)   
&emsp;2.6. [Contracts and standards](#contracts-and-standards)   
3. [Description of the architecture](#description-of-the-architecture)   
&emsp;3.1. [Designing principles](#designing-principles)   
&emsp;3.2. [Software architecture, modules and processes.](#software-architecture-modules-and-processes)   
&emsp;&emsp;3.2.1. [KaMU activation process](#kamu-activation-process)   
&emsp;3.3. [Database architecture](#database-architecture)   
&emsp;&emsp;3.3.1. [BaasBox JSON data format](#baasbox-json-data-format)   
&emsp;3.4. [Error and exception handling](#error-and-exception-handling)   
4. [Module/Class/Process-descriptions](#moduleclassprocess-descriptions)   
&emsp;4.1. [Module X (of each module, an own subsection 4.i)](#module-x-of-each-module-an-own-subsection-4i)   
&emsp;&emsp;4.1.1. [Module overview](#module-overview)   
&emsp;&emsp;4.1.2. [Interface in general](#interface-in-general)   
&emsp;&emsp;4.1.3. [Interface functions](#interface-functions)   
&emsp;&emsp;4.1.4. [Implementation of the module](#implementation-of-the-module)   
&emsp;&emsp;4.1.5. [Error handling](#error-handling)   
&emsp;4.2. [Prefabricated parts and special technical solutions](#prefabricated-parts-and-special-technical-solutions)   
5. [Abandoned implementation options](#abandoned-implementation-options)   
6. [Thoughts of follow-up development](#thoughts-of-follow-up-development)   
7. [Additionally: open thoughts](#additionally-open-thoughts)   

<!-- /MDTOC -->

<hr>


# Introduction

<!--
This chapter gives an overview of the design.
-->




## The Purpose and coverage

<!--
Introducing the purpose of this document and giving answer to the following questions: Why it has been made? For what purpose it has been made for? Who is it made for?

A list for all the things that are examined in the document; especially if the reader isn't used to reading design documents.
-->

This document contains technical documentation of the IOTCity service.

Goal of this Challenge is to gather interested students and organizations together. By solving problems and building systems we get to know what is happening in the world of IoT services.

## Product and the environment
<!--
Product name, purpose and goals. Cover product's work environment generally: for example, PC, Windows98 and local network.
-->

IOTCity services purpose is to provide real time information about different parameters of sewer water. These are:
* Water level
* Flow rate
* Electronic conductivity

IOTCity is IoT based service, so its backend is varied bunch of technologies and services, but for the customer to there is only need for a computer with a browser and access to internet.  



## Definitions, notations and abbreviations
<!--
Explaining all the words and concepts (in alphabetical order), that aren't familiar with the reader(s), or can that cause confusion. It is preferred that these words and concepts are introduced in alphabetical order. For example from ASCII-character set it is defined whether it is 7-bit (e.g ISO 10646) or 8-bit (e.g ISO 8859-1).
-->

IoT (Internet of Things) = consist of all the devices connected to the Internet
Backend  
KaMU  
AdminKaMU  
...


## References
<!--
Listing all references from other sources (documents, standards, manuals, style guidelines etc.) in alphabetical order.
Name, version, date and source should be found from references. Reference examples:

-Documents, that have be references (e.g definition)
-Documents concerning the system or its building
-Additional information
-(coding)style guidelines.
-Whether the design doesn't cover the whole definition, it is mentioned here. At the same time it is clarified whether other documents of the designing phase do exist.
e.g database or user interface design could've been separated as an own document.
-->

## Document overview
<!--
Overview of the document's structure, content and organizing; what each chapter is about. This is important especially if the reader isn't used to reading design documents.  Whether the first chapter is, in its entirety, in the same page as this section (1.5 Document overview) or it is very short, it needs no mention in this section. Instead you can start from chapter 2. Each chapter's content should give more insight about the subject than the chapter's entry in the table of contents. All possible supplements are illustrated here, e.g supplements 1-4 contain system's main class diagrams.
-->

# System overview
<!--
Chapter presents an overview of the system that is being established, introduction to the client's environment and application area.
-->

IOTCity service is provided as a whole package to the customer. Customer don't have to take care of backend or KaMUs, but IoTitude, the service provider will provide all of these.  
Also maintanence of the KaMUs is done by IoTitude.

KaMUs are installed to desired knot areas of sewer system to get most comprehensive image of the status of the sewer network and condition of it.
There is no need to dig sewer pipes from the ground, but use already available manholes as a metering spot.

Client gets valuable data about their sewer system condition.  
First of all the condition of the pipes can be measured by the electronic conduction, because this gives clear image of how much groundwater is leaking to pipes.  
Water level and flow rate gives clear image of the load the sewer system is on at any given moment.  
These are great information when there is need to plan for expansions or maintenance of the sewer system.


## Application area's description
<!--
Describing the environment for which the product or system is designed for. e.g Tampere University of Techonology's
the student affairs office's hall reserving system.
-->
This service is designed to sewer system of communities, cities and countries.
Geographical area or number of KaMUs is not the problem because this service is designed to be scalable to any size.


## System's relation with its environment
<!--
Define what the system does in this environment, and does the described system use other programs of systems.
-->

KaMUs are installed to manholes so there is no need to modify sewer system.  
Installation and maintenance are done by service provider and planned with the client.

## Setup-environment
<!--
Describing the setup environment, where the system runs. e.g what peripheral devices are required, what is expected of the system unit, what features does the program utilize, what setup features limit technical solutions and how are the connections to other computers.
-->


For service to work as effective and to provide most relevant data to customer positioning of the KaMUs must be planned with professionals, that are aware of the complexity of the matter and are familiar on how given sewer system is designed to work.  


## Software-environment
<!--
Describing the system's software-environment with exact versions: operating system, compiler, other tools, database software, data communications software, internet browser, connections with other software and applications as well as other programs that are running simultaneously with the system. Explaining the developing- and testing environment if necessary.
-->

## Solution's essential preconditions
<!--
Mentioning the essential preconditions. They are often demands of the client. They can be e.g implementing equipment, software, laws or regulations, response time, legitimacy, security and programming language. Here can be also mentioned a guide to the document and the code's comments, variables and functions.
-->

## Contracts and standards
<!--
If any methods (design methods, depiction styles, documentation models etc.) are used against agreements or standards, they are mentioned. Describing possible pre-made parts and their naming conventions (a reference to supplement or documentation, if necessary). Any directives, authority orders or guidelines are mentioned if they affect the designing.
Here they can be mentioned by name and in section 1.5 their source in full detail. If necessary it should be also mentioned whether the project documentation is confidential or not. Sharing, storing, deleting of old versions etc. are things related to confidentiality.
-->

# Description of the architecture
<!--
This is the designing document's most important section. This chapter holds all the things that everyone working with the implementation of the system must know and understand. Chapter depicts (with justification), among other things, designing principles, technology choices and software architecture in general. Dividing into subsections in the way this chapter presents might not be the most optimal, instead it should be considered what would be the most rational order to presenting the contents of this chapter. E.g sections 3.1 and 3.2 should be merged sometimes.
-->

## Designing principles
<!--
This section represents the "basic philosophy" of the implementation of the system that is being developed. Philosophy defines a simple set of basic concepts and rules, by which some of the designing decisions of the present and future are made. Basic concepts and rules can be related to some of the section 3.2's architecture description's essential modules so firmly, that their description should be moved here (or even merge sections 3.1 and 3.2). Technology choices and be part of the "rules" as well. Philosophy can be thought as containing the things about the system's implementation that are most likely going stay unchanged during the whole project. Philosophy eases communication between the executors and standardize the designing solutions in different parts of the system. For example:

Control system is implemented in a micro controller without operating system support.
The system is divided into following: hardware-abstraction level, operating system level and application module level.
The purpose of the hardware-abstraction level is to hide the used circuit card's feature, so that the implementing platform is changeable later if necessary.
Operating system executes the scheduling and abortion handling of the application module level.
Application module level's modules are either passive (libraries) or active (processes). Examples of the module types are found in e.g reference x, which contains skeletons of their code.
For each external abortion source, an active application module which handles abortion is defined.
E.g class and event sequence charts can be used to clarify the description.
-->

## Software architecture, modules and processes.
<!--
This section portrays in great detail the software's division into subsystems, programs, processes, modules, packages and/or classes. Also communication between the modules is depicted by event sequence charts. "Premade parts", aka parts that are from elsewhere "as is" or as edited, should be separated from the modules. These matters can be depicted in e.g a module chart with different emphasis.
Here you can also show different naming conventions, references to style guide etc. all things that are related to the implementation of the modules.
-->

### KaMU activation process

![kamu-activation-sequence.png](images/architecture/kamu-activation-sequence.png)

## Database architecture
<!--
This section presents files and databases, division into files and/or databases, links between files and databases, the organizing of files and databases, used database software (if there is), protection, recovery, insurance, maintenance, administration. Structure of the files and databases should be described (e.g charts aka relation depictions, if the implementation is done via relational database). In the design document, data content descriptions are converted into descriptions of the physical database. E.g when using a relational database, all the possible inheritance- and other relations of the definition document's data content are "unpacked" here. Also all the indexes required for the navigation are defined. Based of the description, one should be able to write the database when creating the necessary SQL-language's, create table- and create index- statements. Database solutions and files are depicted:

Solution overview, databases, files and relations between them
software and systems using the database
database's support software (e.g insurance, recovery, testing)
of databases and files
database structure (class diagram with explanation)
descriptions of the file's structs' fields and database's  tables:
field name or ID
meaning of the field
field length and shape
allowed values type
processing- and calculation rules
relations with other files
updating criteria and habits
status requirements
administration aspects
insurance aspects
safety aspects
-->

### BaasBox JSON data format

[Instapp/Data specification](https://github.com/IoTitude/Instapp/wiki/Data-specification)

## Error and exception handling
<!--
Error and exception handling on a general (architectural) level. In chapter 4 it is depicted in detail on a modular level.
Error message texts should be attached in the design phase (it would be better to think about them already in definition phase). In regards of exception handling, following matters should be taken into consideration:

general exception handling rules
general modules to handle errors
detection of error messages
storing of error messages (memory, disk)
grouping of error messages (seriousness, user or system)

error message texts. Execution in abnormal situations belongs to the definition document, but in should be taken into consideration at the latest in the design phase. E.g how the system acts during power shortage: "does it stand up itself" or "does it get stuck"
-->

# Module/Class/Process-descriptions
<!--
This chapter's chapter structure is designed to fit the program's architecture: If one-dimensional division is enough, the portrayed method should be used (4.1 Module X, 4.2 Module Y...). If the program is divided e.g in packages, which contain several classes, it is recommended to make an own section for each package, whose subsection each class is described.
In extensive undertakings each package's or subsystem's internal structure is written on a separate design document. Of each module their function, connections to other parts, interface and implementation aspects are presented. Technical details must be explained so thoroughly, that by their description you can perform module testing as black box testing.
-->

## Module X (of each module, an own subsection 4.i)

### Module overview
<!--
Module name: module type: (class, function, process, package, subsystem, library) Overview: short description of the module - why does it exist, what it does. Clients: what/which types of parts of the system need this part's services (in case of a general use component this section is missing). Relations and connections to other modules: Short description, how the module takes advantage of other modules and services in its environment (can often be merged into overview).
-->

### Interface in general
<!--
General description of the services and interface functions the module provides (e.g handling of error situations). In some cases it is recommended to give examples of module's usage by describing the communication between the client and the module e.g via an event-sequence chart. Mentions of the possible public constants of the interface etc. definitions, possible capacity limits and changing them, status info stored by the module etc.
-->

### Interface functions
<!--
Here, in each subsection, is described each interface function separately.

Function name
Function parameters and return value.
Operation: what the function does.
Pre-terms: describe what each program's state has to be before the function call
Post-terms: describe what each program's state has the be after the function call (side effects?)
Error situations: exceptions and other error situations, operation when pre-terms do not apply when called.
-->

### Implementation of the module
<!--
Can be given orders for implementations when necessary. For example:

Thoughts about the implementation of the inner databases.
Thoughts about the algorithms that are being used.
Known possibly re-usable components.
Whether the module is complex, you can use pseudo code, activity charts etc. A separate module-design document can be made if necessary.
-->

### Error handling
<!--
Description of the handling of errors and exceptions on a modular level.
-->

## Prefabricated parts and special technical solutions
<!--
In the event that there are prefabricated parts or so called external component, the following is reported:

From where they have been received
To where are they set
Usage
Other relevant information (so that someone else could build the implementation). In the event that some things deviate from the usual working methods of the project. "Solutions that deviate from the traditional methods of the field", of which an employee of the field might not guess instantly. E.g following thing, provided that it is necessary:

protection, safety
insurance
recovery
maintenance
flexibility
portability or mobility. Especially if some special or deviating method to do something. Tools that are being used for the implementation can also be mentioned here, in the event that is really relevant to mention already in this (design) stage (rare and not recommended, e.g B-translator's version 2.77 which supports D-library 4.56). Project plan should have accurate information in regards of the tools. For example whether the program can recover automatically after a power outage or from operating system "crashing"?
-->

# Abandoned implementation options
<!--
Thought but abandoned execution options are recommended to document with justifications to some chapter or section with dates. Then the next reader of the document can see the alternative solutions that have been thought of. Also if you are going to read the design document later it can be hard to recall what things had been thought of when creating the system.

In the conclusion of the project, the abandoned implementation options are gathered.
-->

# Thoughts of follow-up development
<!--
Useful thoughts collected during the project, which aren't designed more accurately or implemented considering the limitations (lack of time, money, resources or skills) of this project. Thoughts on follow-up development should be numbered so that referencing to them would be easier later. Date and proposer's name(initials) help in the post mortem, if the project surprisingly ends up receiving additional funding for follow-up development later. At the end of the project this chapter is collected in the end of the project plan. Thoughts on follow-up development could also be portrayed as an own supplement.
-->

# Additionally: open thoughts

<!--
This chapter is unofficial and it shouldn't exist at the end of the project. Open, or things that require resolution, are marked here during the project's lifetime, so that they could be remembered to resolve before document's completion. -->

[Back to top](#)  
