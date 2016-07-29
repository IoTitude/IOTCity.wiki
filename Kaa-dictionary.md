# Kaa dictionary

#### Admin UI

Admin UI is the graphical user interface for managing users and applications. Admin UI has all the needed tools for creating and modifying users and applications. All operations that can be done with admin UI can also be done with Kaa REST API.

#### Application CTL

Application CTL is a Common Type Library with an application scope. These CTLs are only visible to applications that have the scope that the CTL is defined with. For example, a CTL defined with an application scope in Application A is not visible for Application B.

#### Avro UI form

Avro UI form is a GUI component in the Admin UI. Avro UI form components are used to create schemas and records.

#### Avro UI forms GWT Sandbox

Avro UI forms GWT Sandbox is a testing tool in Kaa Sandbox. It is used for testing schema and record adding and seeing what the result would look like.

#### Bootstrap service

Bootstrap service is one of the three parts of Kaa node. Bootstrap service is responsible for directing endpoints to Operations services. Bootstrap service has its own list of available Operations services

#### Cassandra

Cassandra, or Apache Cassandra, is an open-source database management system. It is usually used as a big data storage. Cassandra is one of the two possible big data storage options for Kaa, the other being MongoDB.

#### Client-side endpoint profile

Client-side endpoint profile is a set of data that the client exposes for the access by Kaa application. Client-side structure is used during SDK generation and changes to client-side structure require generation of new SDK.

#### Common Type Library

Common Type Library is a repository of reusable data type schemas. These schemas can be reused and referenced as the user creates schemas for other Kaa modules. CTL schemas can be used as a base for other schemas. CTLs can be defined with three different scopes, which are SYSTEM, TENANT and APPLICATION. These scopes impact the visibility of CTLs.

#### Control service

Kaa Control service is responsible for managing overall system data, processing API calss and delivering notifications to Operations service. A Control service manages data stored in a database, notifies every Operations service on data updates and maintains a list of available Operations services by continuously obtaining information from Zookeeper. Administration UI is also provided bu Control service.

#### Endpoint

An endpoint is a registered client within a Kaa deployment. The same application installed on different devices, e.g. on a mobile phone and on a table are considered as different endpoints.

#### Endpoint group

Endpoints of the same application can be grouped to endpoint groups. An endpoint group is an independent managed entity which is defined by the profile filters assigned to the group. Endpoints whose profile matches the filters will be automatically assigned as a member of the group. One endpoint can have a membership in multiple endpoint group at the same time.

#### Endpoint profile

Endpoint profiles are used to classify endpoint into endpoint groups. They consist of client-side endpoint profile, server-side endpoint profile and system part. Client-side and server-side endpoint profiles are defined by application developer.

#### Endpoint SDK

An endpoint SDK is a library which provides communication, data transfer, persistence and other function available in Kaa for a specific type of an endpoint. This SDK can be used to create Kaa clients.

#### Event

Events are a component in Kaa for delivering configurable messages across connected devices. Events can be send to all devices using certain application, to only one device or multiple devices by using endpoint hashes. Events allow for passing parameters from application to application. For example, one could create an application for collecting data from meters, and an admin application for controlling those meters.

#### Event class

Event class is a single event that the application can use. For example, sending a ping from one application to another is a event class.

#### Event class family

Event class family groups multiple event classes by subject areas. Event class family could be restated as a class in object-oriented programming, and every event class a method inside that class.

#### Event family mapping

Event class families can be used by multiple applications. This is where event family mapping comes in. Event family mapping allows the developer to create a certain version of the event class family to a certain application. With event family mappings you can decide if the application should be the source (sender) or the sink (receiver) or both for each event class in the event class family. 

#### Fully Qualified Name

Fully Qualified Name is an unambiguous name that specifies which object, funtion or variable a call refers to without regard to the context of the call. In a hierarchical structure, a name is fully qualified when it "is complete in the sense that it includes (a) all names in the hierarchic sequence above the given element and (b) the name of the given element itself". In Kaa, FQNs can't conflict in any given scope.

#### Kaa

aa is a production-ready, multi-purpose middleware platform for building complete end-to-end IoT solutions, connected applications, and smart products. The Kaa platform provides an open, feature-rich toolkit for the IoT product development and thus dramatically reduces associated cost, risks, and time-to-market. For a quick start, Kaa offers a set of out-of-the-box enterprise-grade IoT features that can be easily plugged in and used to implement a large majority of the IoT use cases. On top of all this, Kaa is 100% open-source.

#### Kaa admin

Kaa admin is the highest level user of Kaa. He is able to create, edit and delete tenant admins. Kaa admin can also change password of any user.

#### Kaa client

Kaa client is a piece of software that is developed using an endpoint SDK and is installed on a device connected to Kaa deployment. Each Kaa client is listed as a separate endpoint within Kaa.

#### Kaa cluster

Kaa cluster consists of Kaa nodes that use Zookeeper for service coordination. Kaa cluster also requires SQL database (MariaDB/PostgreSQL) for internal data (users, schemas etc.) storage and NoSQL database (Cassandra/MongoDB) for application data storage.

#### Kaa cluster node

Kaa cluster node consists of Control, Operations and Bootstrap services. One Kaa cluster node is a part of Kaa cluster. Mode nodes allows for higher system stability and availability.

#### Kaa REST API

Kaa REST API can be used instead of Administration UI. Kaa REST API has all the same operations as Administration UI.

#### Kaa Sandbox

Kaa Sandbox is a private Kaa environment which includes demo client applications. Sandbox includes all necessary Kaa components and is the perfect tool for testing Kaa, building proof of concept applications and testing applications locally.

#### Log appender

Log appenders are responsible for writing logs received by the Operations service into specific storage system. Kaa has several default implementations of log appenders, including Hadoop, MongoDB, Oracle NoSQL, Cassandra, Spark, Couchbase, CDAP and Kafka. It is also possible to create custom log appenders.

#### MariaDB

MariDB is a relational database management system. In Kaa MariaDB is used to store data concerning Kaa configuration and users and other Kaa related information. It's also possible to use PostgreSQL for the same purpose instead of MariaDB.

#### MongoDB

MongoDB is an open-source document-oriented database. It is usually used as a big data storage and instead of using the traditional table-based relational database, MongoDB favors JSON-like documents with dynamic schemas. MongoDB is one of the two possible big data storage options for Kaa, the other being Cassandra.

#### Notification

Notifications are a module in Kaa. Notifications enables delivery of messages from the Kaa server to endpoints.

#### Notification topic

Notifications in Kaa are organized into topics. Each topic can be associated with one or multiple endpoint groups. Topics can be mandatory and optional, and registration to mandatory topics is done automatically. Registration to optional topics must be done manually in the application.

#### Operations service

Kaa Operations service handle tasks like endpoint registration, endpoint profile updates, configuration update distribution and notification delivery. Multiple Operations services can be enabled, and if a service outage happens, the corresponding endpoints switch to other available Operations service automatically.

#### PostgreSQL

PostgreSQL is an object-relational database management system. In Kaa PostgreSQL is used to store data concerning Kaa configuration and users and other Kaa related information. It's also possible to use MariaDB for the same purpose instead of PostgreSQL.

#### Server-side endpoint profile

Server-side endpoint profile is a set of data that is controlled by Kaa servers. Server-side endpoint profile is designed to be accessed and modified by server-side applications through Kaa REST API or Administration UI. Server-side endpoint profiles can be used to create endpoint groups, which can be used, for example, to send targeted notifications. Server-side profile is not accessible from endpoint SDK.

#### Tenant admin

Tenant admin is a user who is responsible for managing applications, users and event class families.

#### Tenant CTL

Tenant CTL is a Common Type Library with a tenant scope. These CTLs are only visible to tenants that have the scope that the CTL is defined with. For example, a CTL defined with tenant A scope is not visible for tenant B.

#### Tenant developer

Tenant developer is a user who creates SDKs. Tenant developers set the Kaa schemas, group endpoints and control notification processes. Tenant developers can only work on applications that have been created by the tenant admin who created the tenant developer.

#### User verifier

Kaa component that handles user verification. Kaa has Twitter, Facebook, Google+ and Trusted verifier out of the box, and custom user verifiers can be also made. Trustful verifier is created for debug purposes only, as it accepts any user id and access token.

#### Zookeeper

Apache Zookeeper enables distributed coordination between Kaa nodes. Kaa nodes can change information about connection parameters, enabled services and service load between with each other and Kaa nodes can communicate with other nodes using Zookeeper. Kaa's Control service also uses Zookeeper to get information about Bootstrap services.
