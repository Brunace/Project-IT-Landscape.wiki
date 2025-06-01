![](https://github.com/Brunace/Project-IT-Landscape/blob/main/Wiki_images/output%20(2).jpg)
# **1. MongoDB**
MongoDB is een documentgeoriënteerde databaseprogramma. De sourcecode is beschikbaar en valt onder de NoSQL-Databases. MongoDB is ontworpen om grote hoeveelheden gegevens op te slaan.
Ook ondersteunt het vele programmeertalen zoals C, C++, C#, Java, Python, ...

Het is enorm voordelig voor IT-professionals en ontwikkelaars dat MongoDB gebruik maakt van NoSQL-Databases omdat het meer vrijheid, snelheid, flexibiliteit en gemakkelijke uitbreidbaarheid aanbiedt. NoSQL past zowel schemas als querys aan gegevensvereisten. Opgeslagen gegevens kunnen eenvoudiger herhaaldelijke verbeteringen aanbrengen. In de praktijk wordt MongoDB gebruikt voor web, cloud en mobile applicaties met grote hoeveelheden data.


# **2. MongoDB Installatie**
 
**Stap 1: open je terminal en maak een map aan dit kan met het commando `mkdir "naam van je map"`.**
![](https://github.com/Brunace/Project-IT-Landscape/blob/main/Wiki_images/Schermafbeelding%202025-06-01%20192829.png)

**Stap 2: navigeer naar de map die je net hebt aangemaakt `cd "naam van je map"`**
![](https://github.com/Brunace/Project-IT-Landscape/blob/main/Wiki_images/Schermafbeelding%202025-06-01%20193117.png)

**Stap 3: nu gaan we de container opzetten met de database vul de code die je op de printscreen ziet in in je terminal.**
![](https://github.com/Brunace/Project-IT-Landscape/blob/main/Wiki_images/Schermafbeelding%202025-06-01%20193159.png)

**Stap 4: met het commando `docker ps` gaan we nu nakijken of we een container hebben gemaakt.**
![](https://github.com/Brunace/Project-IT-Landscape/blob/main/Wiki_images/Schermafbeelding%202025-06-01%20193227.png)

**Nu heb je een MongoDB database opgestart in een docker container**

**Hier zijn een aantal Docker commandos voor het beheren van de MongoDB container:**
1. Dit commando `docker exec -it bash` geef je toegang tot de shell van de docker 
   ![](https://github.com/Brunace/Project-IT-Landscape/blob/main/Wiki_images/Schermafbeelding%202025-06-01%20193415.png)
 
2.`Docker ps` voor de actieve containers te zien (zie stap 4 installatie)

3.`Docker stop mongodb` dit stopt de container

4.`Docker start mongodb` dit start de container

# **3. Beheer**
**Basisbeheeracties**

Dingen toevoegen aan de database zoals bijvoorbeeld een user:
![](https://github.com/Brunace/Project-IT-Landscape/blob/main/Wiki_images/Schermafbeelding%202025-06-01%20193519.png)

of het verwijderen van een user:
![](https://github.com/Brunace/Project-IT-Landscape/blob/main/Wiki_images/Schermafbeelding%202025-06-01%20193738.png)



# **4. Docker Volumes**

Volumes kunnen gebruikt worden wanneer gegevens die gegenereerd en gebruikt worden door de docker container persistent gemaakt moeten worden. Volumes zijn eenvoudiger om te back-uppen of migreren en kunnen veiliger worden gedeeld naar andere containers. Persistente volumes zijn onafhankelijk van pods en slaat data permanent op, wat ze dus heel handig maakt.
   


# Bronnen
* https://www.youtube.com/watch?v=uklyCSKQ1Po

* https://azure.microsoft.com/nl-nl/resources/cloud-computing-dictionary/what-is-nosql-database#:~:text=De%20voordelen%20van%20NoSQL%2Ddatabases,cloud%20voor%20bestaande%20NoSQL%2Dworkloads.

* https://www.ovhcloud.com/nl/learn/what-is-mongodb/#:~:text=MongoDB%20is%20een%20documentgeori%C3%ABnteerd%20databaseprogramma,horizontale%20schaalbaarheid%20met%20ingebouwde%20sharding.

* https://docs.docker.com/engine/storage/volumes/#backup-restore-or-migrate-data-volumes 









