![](https://raw.githubusercontent.com/wiki/IoTitude/IOTCity/images/logo/IoTitude_logo_subtitle.png "Logo of the IoTitude")

# Alijärjestelmä (Sub System) - Verkkoratkaisut

* Ominaisuuden vastuuhenkilö: Jarmo Viinikanoja
* Status (Ehdotus/Hyväksytty/Hylätty)

### Kuvaus

Tämä on kuvaus verkkoratkaisusta, joka on käytössä kesän aikana 2016. 
Verkkotoimittaja on IOT City-palvelun kannalta toimittaja, joka tarjoaa pelkästään verkkoratkaisun.

* [Verkko-operaattori](profiilikuvaukset)
* [IOTCity-palvelun kehittaja](profiilikuvaukset)
* [IOTCity-datakeskus operaattori](profiilikuvaukset)

### Käyttötapaukset (Use Cases)

Täitä käyttötapauksia voidaan tarvittaessa käyttää hyväksyntätesteinä tai pohjana niille.

* [Use Case 1](https://github.com/JAMK-IT/TT0S0100-software-desing-and-testing/blob/master/pohja-kayttotapauskuvaus.md)
* [Use Case 2](https://github.com/JAMK-IT/TT0S0100-software-desing-and-testing/blob/master/pohja-kayttotapauskuvaus.md)


### Alustavat käyttäjätarinat (User Storys)

* _Käyttäjänä haluan, että lorem ipsum on näkyvillä koko käytön ajan, koska se tuo minulle turvallisen olon_
* _Ylläpitäjänä haluan, että tervehdysviesti on vaihdettavissa, koska se virkistää työntekoa!_
#3

### Verkkokuvaus

![](https://github.com/JAMK-IT/iot-city/raw/master/CF2016-network.png)

PDF: https://github.com/JAMK-IT/iot-city/raw/master/CF2016-network.pdf

### Verkkoon tarvittavat aktiivilaitteet

Device list from operator room D406:

| Device name        | Interfaces| Photo | OS | Role |
| :-------------: |:-------------:|:----:|:---:| :---: |
| OVS- device  | eth3 - switch, eth2 - measuring device (D421), eth7 - D421 workstation1, eth4 - NAT- device, eth1 - switch, eth5 - NAT- device (D407), eth6 - NAT- device (D421)| ![OVS-mylly](https://github.com/OverFlowJAMK/General/wiki/Images/20160526_131715.jpg)  | Ubuntu-server 14.04  64-bit | Main OVS which connects rooms to openstack and WWW |
| OpenStack- Compute 1  | em1 - switch, eth0 - switch | ![OverFlow](https://github.com/OverFlowJAMK/General/wiki/Images/20160526_131656.jpg) | Ubuntu-server 14.04  64-bit | Openstack's node which runs virtual machines |
| OpenStack- Compute 2  | em1 - switch, eth0 - switch |![OverFlow](https://github.com/OverFlowJAMK/General/wiki/Images/20160526_131656.jpg) | Ubuntu-server 14.04  64-bit | Openstack's node which runs virtual machines |
| OpenStack- Controller  | em1 - switch, eth0 - switch |![OverFlow](https://github.com/OverFlowJAMK/General/wiki/Images/20160526_131656.jpg) | Ubuntu-server 14.04  64-bit | Openstack's controller node |
| Router & NAT- device   | eth0 - Internet, eth1 - OVS- device | ![Reititin + NAT- kone](https://github.com/OverFlowJAMK/General/wiki/Images/20160530_124903.jpg)| Ubuntu-server 14.04 64-bit | Route to WWW |
| Controller- device | eth0 - Internet, eth1 - switch | ![admin1](https://github.com/OverFlowJAMK/General/blob/master/20160608_095908.jpg) | Ubuntu 16.04 64-bit | Admin PC which runs SDN-controller |
| Admin2 - workstation | enxf4f26d17a8c8 - Internet, enp2s0 - switch | ![OverFlow](https://github.com/OverFlowJAMK/General/blob/master/20160608_095915.jpg) | Ubuntu 16.04 64-bit | Admin PC to access internet from operator room |


### Ominaisuuteen liittyvät toiminnalliset vaatimukset

* Käyttäjä näkee jatkuvasti ruudulla "Lorem Ipsum"-viestin
* Tervehdysviesti on pääkäyttäjän muokattavissa

### Ominaisuuteen liittävät ei-toiminnalliset vaatimukset

* 
* 

### Ominaisuuteen liittyvät rajaukset

* Tervehdysviestin muodon on noudatettava standardia ZZZ123.1


### Testauksessa huomioitavaa:

* Käyttäjäpalaute on otettava huomioon mahdollisimman aikaisessa vaiheessa
* 


### Status/Aikataulu/Roadmap

| Status | |
|:----:|:----:|
| Hyväksytty/ Hylätty | - |



