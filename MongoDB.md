# **MongoDB**
MongoDB is een documentgeoriënteerd databaseprogramma. De sourcecode is beschikbaar en valt onder de NoSql-Databases. MongoDB is ontworpen om grote hoeveelheden gegevens op te slaan.
Ook ondesteunt het vele programmeertalen zoals C, C++, C#, Java, Python, ...

Het is enorm voordelig voor IT-professionals en ontwikkelaars dat MongoDB gebruik maakt van NoSQL Databases omdat het meer vrijheid, snelheid, flexibiliteit en makkelijke uitbreidbaarheid aanbiedt. NoSQL past zowel schemas als querys aan gegevensvereisten. Opgeslagen gegevens kunnen eenvoudgier herhaaldelijke verbeteringen aanbrengen. In de praktijk wordt MongoDB gebruikt voor web, cloud en mobile applicaties met grote hoeveelheden data.


# **MongoDB Installatie**
 
**Stap 1: lopen je terminal en maak een map aan dit kan met het commando `mkdir "naam van je map"`.**
![](https://github.com/Brunace/Project-IT-Landscape/blob/main/Wiki_images/Schermafbeelding%202025-06-01%20192829.png)

**Stap 2: navigeer naar de map die je net hebt aangemaakt `cd "naam van je map"`**
![](https://github.com/Brunace/Project-IT-Landscape/blob/main/Wiki_images/Schermafbeelding%202025-06-01%20193117.png)

**Stap 3: nu gaan we de container opzetten met de database vul de code die je op de printscreen ziet in in je terminal.**
![](https://github.com/Brunace/Project-IT-Landscape/blob/main/Wiki_images/Schermafbeelding%202025-06-01%20193159.png)

**Stap 4: met het commando `docker ps` gaan we nu nakijken of we een container hebben gemaakt.**
![](https://github.com/Brunace/Project-IT-Landscape/blob/main/Wiki_images/Schermafbeelding%202025-06-01%20193227.png)

**Nu heb je een MongoDB database opgestart in een docker container**

## Hier zijn een aantal Docker commandos voor het beheren van de MongoDB container:
1. Dit commando `docker exec -it bash` geef je toegang tot de shell van de docker 
   ![](https://github.com/Brunace/Project-IT-Landscape/blob/main/Wiki_images/Schermafbeelding%202025-06-01%20193415.png)
 
2.`Docker ps` voor de actieve containers te zien (zie stap 4 installatie)

3.`Docker stop mongodb` dit stopt de container

4.`Docker start mongodb` dit start de container

# Beheer
**Basisbeheeracties**

Een backup maken kan je doen met deze code 
`# docker-compose-backup.yml
services:
  mongodb:
    # ... existing configuration ...

  mongodb-backup:
    image: mongo:6.0
    volumes:
      - ./backups:/backups
    entrypoint: ["/bin/bash", "-c"]
    command:
      - |
        while true; do
          mongodump --uri="mongodb://admin:password@mongodb:27017" --out="/backups/$(date +%Y%m%d)"
          sleep 86400
        done
    depends_on:
      - mongodb`


**Docker Volumes**
Volumes kunnen gebruikt worden wanneer gegevens die gegenereerd en gebruikt worden door de docker container persistent gemaakt moeten worden. Volumes zijn eenvoudiger om te back-uppen of migreren en kunnen veiliger worden gedeeld naar andere containers. Persistente volumes zijn onafhankelijk van pods en slaat data permanent op, wat ze dus heel handig maakt.
   








