![](https://raw.githubusercontent.com/wiki/IoTitude/IOTCity/images/logo/IoTitude_logo_subtitle.png "Logo of the IoTitude")


Alijärjestelmä SimDataGen-generaattori (SDG v1.0)

* Ominaisuuden vastuuhenkilö: Sanna Räisänen
* Status (Hyväksytty)

<!-- MDTOC maxdepth:6 firsth1:1 numbering:1 flatten:0 bullets:0 updateOnSave:1 -->

1. [Kuvaus](#kuvaus)   
2. [Status and release map](#status-and-release-map)   
3. [Käyttötapaukset (Use Cases)](#käyttötapaukset-use-cases)   
4. [Alustavat käyttäjätarinat (User Storys)](#alustavat-käyttäjätarinat-user-storys)   
5. [Karkea arkkitehtuuri](#karkea-arkkitehtuuri)   
6. [Järjestelmän ominaisuudet](#järjestelmän-ominaisuudet)   
7. [Järjestelmään liittyvät toiminnalliset vaatimukset](#järjestelmään-liittyvät-toiminnalliset-vaatimukset)   
8. [Järjestelmään liittävät ei-toiminnalliset vaatimukset](#järjestelmään-liittävät-ei-toiminnalliset-vaatimukset)   
9. [Järjestelmään liittyvät rajaukset](#järjestelmään-liittyvät-rajaukset)   
10. [Testauksessa huomioitavaa:](#testauksessa-huomioitavaa)   
&emsp;10.1. [Status/Aikataulu/Roadmap](#statusaikatauluroadmap)   

<!-- /MDTOC -->

<hr>

# Kuvaus

MitSim-simulaattorin avulla luodaan luentajärjestelmälle testi dataa virtuaalisille mittaripaikoille.

Oleellista on, että generoitu mittausdata käyttäytyy "todellisen" ympäristön mukaisesti

# Status and release map

| Status | Step | Status |
|:----|:----|:----|
| Accepted/ Denied | sewer network simulation | - |
| Accepted/ Denied | Simulation of the flowrate of 10 datapoints | - |
| Accepted/ Denied | Data generated to external database | - |
| Accepted/ Denied | Real time data generation | - |
| Accepted/ Denied | Simulation of clogging, misuse and fissures | - |  

# Käyttötapaukset (Use Cases)

Täitä käyttötapauksia voidaan tarvittaessa käyttää hyväksyntätesteinä tai pohjana niille.

* [Use Case 1](https://github.com/JAMK-IT/TT0S0100-software-desing-and-testing/blob/master/pohja-kayttotapauskuvaus.md)
* [Use Case 2](https://github.com/JAMK-IT/TT0S0100-software-desing-and-testing/blob/master/pohja-kayttotapauskuvaus.md)

# Alustavat käyttäjätarinat (User Storys)

* Testaajana 1 haluan, että voin generoida tarvittaessa mittausdataa 1000000 max mittapisteelle
* Testaajana haluan, että voin tyhjentää "vesimassan" pois mitatulta alueelta
* Testaajana haluan, että voin tuottaa sini-muotoista mittausdataa
* Testaajana haluan, että voin asettaa mittausdatan generoinnille eri algoritmeja
* Testaajana haluan, että voin tarvittaessa muokata algoritmeja "helposti"
* Testaajana haluan, että voin asettaa alkuarvot (Seed), jotka johtavat samaan lopputulokseen


# Karkea arkkitehtuuri

![](https://camo.githubusercontent.com/c609ea5e1dbb896f54940e829caef701308ce99d/68747470733a2f2f7777772e6c7563696463686172742e636f6d2f7075626c69635365676d656e74732f766965772f66353336663264342d373435362d346161392d383636302d3664343362656531643733322f696d6167652e706e67)

# Järjestelmän ominaisuudet

* Simulaattori luo mahdollisimman todenmukaista dataa viemäriverkostosta
* Simulaattorilla simuloidaan 10 mittakaivon virtausta
* Simulaattori luo dataa ulkoiseen tietokantaan mittareille kerättäväksi
* Simulaattori päivittää mittakaivojen tietoja reaaliajassa
* Simulaattorilla voidaan simuloida putken tukkeumia, väärin kytkettyjä putkia ja putken halkeamia

# Järjestelmään liittyvät toiminnalliset vaatimukset

+ Jokaisella simuloidulla mittapaikalla on itsenäinen data
* Simulaattori tallentaa tietokantaan seuraavaa dataa:

|tarvittavat tiedot|yksikkö|
|---|---|
|nimi||
|sijainti/koordinaatti|KKJ=kartastokoordinaattijärjestelmä|
|korkeus merenpinnasta|m|
|tila|on/off/notresponding|
|virtausnopeus|m/s|
|vedenpinta|m|
|lämpötila|C|
|sähkönjohtavuus||
|paine|Pa|
|aikaleima|time|

* Tarkistuskaivot 50 - 100 metrin välein
* Isommat kuluttajat (kuten uimahalli)
* Generaattori ylikirjoittaa aina aiemmin tuotetun datan tietokannassa

# Järjestelmään liittävät ei-toiminnalliset vaatimukset

* Testaajana 1 haluan, että voin generoida tarvittaessa mittausdataa max 1000000 mittapisteelle


# Järjestelmään liittyvät rajaukset

* MitSim-työkalun on toimittava myös ilman City Skylines peliä (rajoitetusti)
* MitSim-simulaattorin on oltava ajettavissa Linux, Mac ja Windows ympäristöissä

# Testauksessa huomioitavaa:

* Käyttäjäpalaute on otettava huomioon mahdollisimman aikaisessa vaiheessa
*

## Status/Aikataulu/Roadmap

| Status | |
|:----:|:----:|
| Hyväksytty | 10.5.2016 |
