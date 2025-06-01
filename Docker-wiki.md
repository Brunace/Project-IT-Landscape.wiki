![](https://oneclick-cloud.com/wp-content/uploads/2023/08/Bigstock_-139961875-Docker-Emblem.-A-Blue-Whale-With-Several-Containers.-e1574090673987-1.jpg)


# **1. Docker**

**Docker** is een software die gemaakt is voor systeembeheerders en ontwikkelaars. Deze software kan vooral nuttig zijn voor toepassingen zoals serverdiensten en commandline-tools. Docker maakt gebruik van containertechnologie.

## **1.1 Waarom Docker?**

* Gaat zuinig om met RAM-Geheugen 
* Docker-containers beïnvloeden elkaar/host niet
* Makkelijk te verplaatsen
* Opruimen is vlot

## **1.2 Historie van Docker**

Docker's geschiedenis begint in 2010 met dotCloud, een bedrijf opgericht door **Kamel Founadi**, **Solomon Hykes** en **Sebastien Pahl**.

### **De eerste stappen:**

2010 -> dotCloud inc wordt opgericht, met als doel een Platform as a Service te ontwikkelen.

2011 -> DotCloud, later Docker, lanceert het platform voor het implementeren van applicaties.

2013 -> DotCloud wordt Docker en focust zich volledig op de creatie van Docker.

## **1.3 Huidige Toepassingen**

Docker wordt vooral gebruikt voor het verpakken, versturen en uitvoeren van applicaties in containers. Dit maakt de applicaties draagbaar en eenvoudig te implementeren. (Een container is een draagbare en uitvoerbare eenheid. Elke container is geïsoleerd van andere containers en bevat alles wat nodig is een applicatie uit te voeren.)

# **2. Hoe Docker downloaden?**

Als eerste surf je naar deze website https://www.docker.com/products/docker-desktop/ en klik je op '**Download Docker Desktop**' en kies je de installatie voor jouw device.

![](https://private-user-images.githubusercontent.com/190081960/448970833-1d85e0d7-60dd-44bc-af06-3edd3700262f.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDg1NDY2NDEsIm5iZiI6MTc0ODU0NjM0MSwicGF0aCI6Ii8xOTAwODE5NjAvNDQ4OTcwODMzLTFkODVlMGQ3LTYwZGQtNDRiYy1hZjA2LTNlZGQzNzAwMjYyZi5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUwNTI5JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MDUyOVQxOTE5MDFaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1mOWMyMmUxNTU5MTYwMTY0OTBhMDI1NTZkOGMzNTk5YTk3M2VjMWFkNDFlODgwOTM5MTIyMTBlN2NiNWM1OTA2JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.nfGXuktLJYQKqhDFx4G6QLvW1eqdP3pK_w-yJvDxcMc)

Als alles goed is verlopen zou je op dit menu moeten komen.

![](https://private-user-images.githubusercontent.com/190081960/448970839-2f0e8b73-b5e8-4c69-93eb-a5faec6d1c7b.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDg1NDY2NDEsIm5iZiI6MTc0ODU0NjM0MSwicGF0aCI6Ii8xOTAwODE5NjAvNDQ4OTcwODM5LTJmMGU4YjczLWI1ZTgtNGM2OS05M2ViLWE1ZmFlYzZkMWM3Yi5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUwNTI5JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MDUyOVQxOTE5MDFaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1jMjJhN2U4YmVlMjdjZWY1Zjk1ZmEwZTA0NWU1MzNkNDljZGFjYzhiODBlNzBmMzYyOTJmOTczNTAxYTg5MDlhJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9._R6MS9QmnyPqU6LMQPq_g1gU_siU9dS1BTU1DYAG4sY)

Om te kijken of Docker werkt voeren we dit commando in in je terminal '**docker run -dp 80:80 docker/getting-started**' en druk je op enter.

![](https://private-user-images.githubusercontent.com/190081960/448970841-a6f0473a-f2f4-418c-a012-ec852d03aea7.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDg1NDY2NDEsIm5iZiI6MTc0ODU0NjM0MSwicGF0aCI6Ii8xOTAwODE5NjAvNDQ4OTcwODQxLWE2ZjA0NzNhLWYyZjQtNDE4Yy1hMDEyLWVjODUyZDAzYWVhNy5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUwNTI5JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MDUyOVQxOTE5MDFaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT0xNzNiMjA2OWRmYjA1NTQyNWQ1ZWFkOTZhMjE0MzdkYTM5ZWUxNzNhMzg4YWY5ZjZmYzk0ZDE3NmU2MjVlZmJlJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.LOu042WDLMAWS5eC3vb3agoVT4VSaHORoonKw3Jc4ec)

Daarna klik je op deze link 'http://localhost/' en zou je als alles goed is gegaan op dit scherm moeten komen en is de installatie geslaagd.

![](https://private-user-images.githubusercontent.com/190081960/448970844-1c65d7c8-1491-4430-914a-7159ab755f37.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDg1NDY2NDEsIm5iZiI6MTc0ODU0NjM0MSwicGF0aCI6Ii8xOTAwODE5NjAvNDQ4OTcwODQ0LTFjNjVkN2M4LTE0OTEtNDQzMC05MTRhLTcxNTlhYjc1NWYzNy5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUwNTI5JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MDUyOVQxOTE5MDFaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT0zM2Y4ZmVmMmViOTc5ZDA4MTQ3Y2VjOGEzOTViODY0NWIyNmU3ZGNmODQzMjk3MmJmOGFlMWQ4Nzk0ZTkyY2Y4JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.9SqJzBT-_0SNSvaq66yaJZsPevY-WmmP8q3-bdZR2n0)


# **3. Basiscommandos voor Docker**

**docker ps** -> Dit commando laat je actieve dockercontainers zien.
![](https://private-user-images.githubusercontent.com/190081960/449308289-6f4ea978-4976-4a00-aaee-c86bf0359a5b.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDg2MjE2MjUsIm5iZiI6MTc0ODYyMTMyNSwicGF0aCI6Ii8xOTAwODE5NjAvNDQ5MzA4Mjg5LTZmNGVhOTc4LTQ5NzYtNGEwMC1hYWVlLWM4NmJmMDM1OWE1Yi5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUwNTMwJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MDUzMFQxNjA4NDVaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1jZDIyODUwODQ0Y2Q1YTliMjVjY2NhMjI1OGU0NWNmODBkYjE4NzI2NjgzODgzYzI5YWMyZTA2NWVjZmZiMDhjJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.LPvzt1A3FHYsTr6FIoLV3t68UnAUpqKx9p_rILTWnOg)

**docker logs <container_id>** -> toont de uitvoer van de container.
![](https://private-user-images.githubusercontent.com/190081960/449308295-2ae9875f-ba2c-4e33-9cfc-c578be1d1222.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDg2MjIzMTEsIm5iZiI6MTc0ODYyMjAxMSwicGF0aCI6Ii8xOTAwODE5NjAvNDQ5MzA4Mjk1LTJhZTk4NzVmLWJhMmMtNGUzMy05Y2ZjLWM1NzhiZTFkMTIyMi5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUwNTMwJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MDUzMFQxNjIwMTFaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1mZWNmNTc5MTNkOWRiZjVkOWM0Y2U1NTM0NGVkNWIyOTg5ZGI1YTdjZGU4NTE5OTI2OTIwMDhlY2E1ODFlNzc3JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.5DdVXrCRle5E1UJo44qp6r0MAkUbcTwyT4kD6ZIRyfU)

**docker start <container_id>** -> start de container

![](https://private-user-images.githubusercontent.com/190081960/449308301-e1b1e579-a914-4331-ba3d-c1aa77e54197.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDg2MjE2MjUsIm5iZiI6MTc0ODYyMTMyNSwicGF0aCI6Ii8xOTAwODE5NjAvNDQ5MzA4MzAxLWUxYjFlNTc5LWE5MTQtNDMzMS1iYTNkLWMxYWE3N2U1NDE5Ny5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUwNTMwJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MDUzMFQxNjA4NDVaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT0xZDk0ZGQ0M2M5ODliZDU2MWFmMmQ3ZWIyNDg3ODg2YjE1NTdkYWFmMjA0YjA4YmFkNmE0NGVmNWRhODk1MWU1JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.MQNOlTBjT0kfdqkAawJUbJbG_wSdrPCvO1PC7umiMgQ)
**docker stop <container_id>** -> stop de container

![](https://private-user-images.githubusercontent.com/190081960/449308298-3f2bef93-74a8-478f-a293-2e1d9d6eff86.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDg2MjE2MjUsIm5iZiI6MTc0ODYyMTMyNSwicGF0aCI6Ii8xOTAwODE5NjAvNDQ5MzA4Mjk4LTNmMmJlZjkzLTc0YTgtNDc4Zi1hMjkzLTJlMWQ5ZDZlZmY4Ni5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUwNTMwJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MDUzMFQxNjA4NDVaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1jMzBkZGIwNTliNGY2YzE4ZTc0YWVjYWRiNzg1M2VmZjEyYjJmMzcyMmRmNzZhOTNiMGEzZGRhODk1YjNiM2Y1JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.JUiV8JwH_FES7uiLp4OBMTAjuu4Dx-rveeUk5GulqcE)
**docker rm <container_id>** -> verwijdert de container (kan enkel bij een gestopte container)

![](https://private-user-images.githubusercontent.com/190081960/449308307-898fc081-4ac3-456c-8a87-6ad110c79099.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDg2MjE2MjUsIm5iZiI6MTc0ODYyMTMyNSwicGF0aCI6Ii8xOTAwODE5NjAvNDQ5MzA4MzA3LTg5OGZjMDgxLTRhYzMtNDU2Yy04YTg3LTZhZDExMGM3OTA5OS5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUwNTMwJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MDUzMFQxNjA4NDVaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1jNTRiODE4MzNlZDAwYzlmZWIxMDE1YmVkM2Q0ZjUzNGQ5M2U4ZmY0MDg3MTViYjk0NmRhOWY3ZDk2NjVlMzQxJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.Rk0ylnIAbeI4QVtmuFeYcZtun_s4BBOFOEjLxspF6IE)

**docker help** -> toont alle commandos die je kan uitvoeren

![](https://private-user-images.githubusercontent.com/190081960/449308302-7fada769-1c9b-489e-bee3-d4da9e3ac9e2.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDg2MjE2MjUsIm5iZiI6MTc0ODYyMTMyNSwicGF0aCI6Ii8xOTAwODE5NjAvNDQ5MzA4MzAyLTdmYWRhNzY5LTFjOWItNDg5ZS1iZWUzLWQ0ZGE5ZTNhYzllMi5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUwNTMwJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MDUzMFQxNjA4NDVaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1iZWNmZDYyMzcwOGFiNTBhYjI0YTRkMTQ0OTZiNDg0N2NkYjYyYmM2MmNjZmY5ZThiNzA1NzQzODBkYjhlY2E3JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.ULNgL81hdRbbLId1XZwhyk8Hyospnsu1SKC_B4P87_Y)

# **4. Dockerfile**

DockerFiles zijn tekstbestanden die een lijst van instructies bevat die Docker dan volgt bij het maken van de containerbestand. Deze instructies bestaan uit sleutelwoorden die een specifieke actie uitvoeren. Docker ondersteunt 15 van deze instructies (bijvoorbeeld FROM, COPY, ADD, ...)

Hier zie je een Dockerfile dat ik gemaakt heb (FROM alpine gebruikt een Linux als basis en CMD voert de echo "Hello world" uit): 
![](https://raw.githubusercontent.com/Brunace/Project-IT-Landscape/refs/heads/main/Wiki_images/Schermafbeelding%202025-05-30%20230504.png)

Wanneer ik dit uitvoer zegt het 'Hello world'
![](https://raw.githubusercontent.com/Brunace/Project-IT-Landscape/refs/heads/main/Wiki_images/Schermafbeelding%202025-05-30%20230755.png)

# **5. Docker Compose**

**Docker Compose** is een tool voor het definiëren en uitvoeren van multi-containerapplicaties. Compose vereenvoudigt de controle over heel uw applicatiestack wat ervoor zorgt dat je het makkelijker kan beheren.

enkele voordelen van **Docker Compose** zijn:
* vereenvoudigde controle
* efficiënte samenwerking
* snelle applicatieontwikkeling
* overdraagbaarheid tussen omgevingen
* uitgebreide community en ondersteuning

Hier is een voorbeeld van een Docker Compose:
![](https://github.com/Brunace/Project-IT-Landscape/blob/main/Wiki_images/Schermafbeelding%202025-05-31%20000721.png)

met dit yml bestand start Docker een webserver (Nginx in dit geval) die de website weergeeft vanaf een map op mijn laptop. Alles wat in de submap zit bij het yml bestand verschijnt nu op je localhost.
![](https://github.com/Brunace/Project-IT-Landscape/blob/main/Wiki_images/Schermafbeelding%202025-05-31%20000759.png)


# Bronnen
* https://www.ct.nl/achtergrond/wat-is-docker-en-waarom-zou-je-het-gebruiken-uitleg/

* https://medium.com/@fred.j/docker-in-depth-first-part-history-499682db0c12

* https://en-m-wikipedia-org.translate.goog/wiki/Docker_(software)?_x_tr_sl=en&_x_tr_tl=nl&_x_tr_hl=nl&_x_tr_pto=sge#:~:text=or%20re%2Dcreated.-,History,in%20Founder's%20Den%20first%20cohort.

* https://oneclick-cloud.com/en/blog/trends/docker/

* https://spacelift.io/blog/dockerfile

* https://docs.docker.com/compose/




