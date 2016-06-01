# List malfunctioned devices
As a service administrator I want to be able to easily list malfunctioned devices.

## Diagram

![](https://www.lucidchart.com/publicSegments/view/3fdae404-1e10-4d15-a34a-3cdaef4cb0ce/image.png)

Actor: Service administrator

## Author Jaakko Pöyhönen

  * 24.5.2016 / V 0.1  
  * Process: Service administration	

## Preinformation

* Service administrator has the service web page open, and is logged in.

## Use case description

* Service administrator clicks List measurement meters button.
* Service administrator selects Sort list by device condition.

##Blueprint diagram

![Blueprint of the use case](images/Service_Blueprints/Use_Cases/Service_Blueprint_Service_Adminstrator_3_transparent.png)

## Exceptions

| Code | Name | What to do |
| :---: | :---: | :---: |
| Ex1 | Service is down | Call the office installer |
	
## End result

Service administrator sees a list of devices, sorted by device condition.


