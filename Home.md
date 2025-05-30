![](https://oneclick-cloud.com/wp-content/uploads/2023/08/Bigstock_-139961875-Docker-Emblem.-A-Blue-Whale-With-Several-Containers.-e1574090673987-1.jpg)




**Docker** is een software die gemaakt is voor systeembeheerders en ontwikkelaars. Deze software kan vooral nuttig zijn voor toepassingen zoals serverdiensten en commandline-tools. Docker maakt gebruik van containertechnologie.

**Waarom Docker?**

* Gaat zuinig om met RAM-Geheugen 
* Docker-containers beïnvloeden elkaar/host niet
* Makkelijk te verplaatsen
* Opruimen is vlot

**Historie van Docker**

Docker's geschiedenis begint in 2010 met dotCloud, een bedrijf opgericht door Kamel Founadi, Solomon Hykes en Sebastien Pahl.

De eerste stappen:

2010 -> dotCloud inc wordt opgericht, een met als doel een Platform as a Service te ontwikkelen.

2011 -> DotCloud, later Docker, lanceert het platform voor het implementeren van applicaties.

2013 -> DotCloud wordt Docker en focust zich volledig op de creatie van Docker.

**Huidige Toepassingen**

Docker wordt vooral gebruikt voor het verpakken, versturen en uitvoeren van applicaties in containers. Dit maakt de applicaties draagbaar en eenvoudig te implementeren. (Een container is een draagbare en uitvoerbare eenheid. Elke container is geïsoleerd van andere containers en bevat alles wat nodig is een applicatie uit te voeren.)

**Hoe Docker downloaden?**

Als eerste surf je naar deze website https://www.docker.com/products/docker-desktop/ en klik je op '**Download Docker Desktop**' en kies je de installatie voor u device.

![](https://private-user-images.githubusercontent.com/190081960/448970833-1d85e0d7-60dd-44bc-af06-3edd3700262f.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDg1NDY2NDEsIm5iZiI6MTc0ODU0NjM0MSwicGF0aCI6Ii8xOTAwODE5NjAvNDQ4OTcwODMzLTFkODVlMGQ3LTYwZGQtNDRiYy1hZjA2LTNlZGQzNzAwMjYyZi5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUwNTI5JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MDUyOVQxOTE5MDFaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1mOWMyMmUxNTU5MTYwMTY0OTBhMDI1NTZkOGMzNTk5YTk3M2VjMWFkNDFlODgwOTM5MTIyMTBlN2NiNWM1OTA2JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.nfGXuktLJYQKqhDFx4G6QLvW1eqdP3pK_w-yJvDxcMc)

Als alles goed is verlopen zou je op dit menu moeten komen.

![](https://private-user-images.githubusercontent.com/190081960/448970839-2f0e8b73-b5e8-4c69-93eb-a5faec6d1c7b.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDg1NDY2NDEsIm5iZiI6MTc0ODU0NjM0MSwicGF0aCI6Ii8xOTAwODE5NjAvNDQ4OTcwODM5LTJmMGU4YjczLWI1ZTgtNGM2OS05M2ViLWE1ZmFlYzZkMWM3Yi5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUwNTI5JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MDUyOVQxOTE5MDFaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1jMjJhN2U4YmVlMjdjZWY1Zjk1ZmEwZTA0NWU1MzNkNDljZGFjYzhiODBlNzBmMzYyOTJmOTczNTAxYTg5MDlhJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9._R6MS9QmnyPqU6LMQPq_g1gU_siU9dS1BTU1DYAG4sY)

Om te kijken of Docker werkt voeren we dit commando in in je terminal '**docker run -dp 80:80 docker/getting-started**' en druk je op enter.

![](https://private-user-images.githubusercontent.com/190081960/448970841-a6f0473a-f2f4-418c-a012-ec852d03aea7.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDg1NDY2NDEsIm5iZiI6MTc0ODU0NjM0MSwicGF0aCI6Ii8xOTAwODE5NjAvNDQ4OTcwODQxLWE2ZjA0NzNhLWYyZjQtNDE4Yy1hMDEyLWVjODUyZDAzYWVhNy5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUwNTI5JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MDUyOVQxOTE5MDFaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT0xNzNiMjA2OWRmYjA1NTQyNWQ1ZWFkOTZhMjE0MzdkYTM5ZWUxNzNhMzg4YWY5ZjZmYzk0ZDE3NmU2MjVlZmJlJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.LOu042WDLMAWS5eC3vb3agoVT4VSaHORoonKw3Jc4ec)

Daarna klik je op deze link 'http://localhost/' en zou je als alles goed is gegaan op dit scherm moeten komen en is de installatie geslaagd.

![](https://private-user-images.githubusercontent.com/190081960/448970844-1c65d7c8-1491-4430-914a-7159ab755f37.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDg1NDY2NDEsIm5iZiI6MTc0ODU0NjM0MSwicGF0aCI6Ii8xOTAwODE5NjAvNDQ4OTcwODQ0LTFjNjVkN2M4LTE0OTEtNDQzMC05MTRhLTcxNTlhYjc1NWYzNy5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUwNTI5JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MDUyOVQxOTE5MDFaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT0zM2Y4ZmVmMmViOTc5ZDA4MTQ3Y2VjOGEzOTViODY0NWIyNmU3ZGNmODQzMjk3MmJmOGFlMWQ4Nzk0ZTkyY2Y4JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.9SqJzBT-_0SNSvaq66yaJZsPevY-WmmP8q3-bdZR2n0)


**Basiscommandos voor Docker**

docker ps -> Dit commando laat je actieve dockercontainers zien.

docker logs <container_id> -> toont de uitvoer van de container.

docker start <container_id> -> start de container

docker stop <container_id> -> stop de container

docker rm <container_id> -> verwijdert de container (kan enkel bij een gestopte container)

docker help -> toont alle commandos die je kan uitvoeren



