As a service administrator I want to be able to get the overview of the backend in order to manage the system.

## Diagram

<!--
![](https://www.lucidchart.com/publicSegments/view/85d4ebe5-0c59-4c9f-b6f5-71f7fc7972e5/image.png)

Actor: Service administrator
-->

## Author Lauri Mäkinen

  * 5.7.2016 / V 0.1
  * Process: Service administration

## Preinformation

* Service administrator has admin account for the service web page
* Service administrator has access to the internet
* Service administrator has logged in to the service

## Use case description

* Service administrator navigates to the service web page

* Service administrator gets situation view of the system components and backend

## Blueprint diagram
<!--
![Blueprint of the use case](images/Service_Blueprints/Use_Cases/Service_Blueprint_Service_Adminstrator_1_transparent.png)
-->

## Exceptions

| Code | Description | What to do |
| :---: | :--- | :--- |
| Ex1 | Service is down | Call to Kumos |

## End result

Service administrator knows the status of the service components and the backend.
