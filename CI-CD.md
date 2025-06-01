# **1. Wat is CI/CD?**
CI/CD staat voor _Continuous Integration en Continuous Delivery_. Dit is een benaming voor een manier van werken in software teams. De afhandeling van codewijzigingen wordt gedaan door geautomatiseerde stappen

**Hier zijn enkele voordelen van CI/CD:**
1. snellere ontwikkelingscycli -> automatische implementatie = meer updates/nieuwe functies
2. Minder fouten en bugs -> automatisering = minder kans op menselijke fouten
3. betere samenwerking in teams
4. betere softwarekwaliteit

# **2. Hoe een pipeline opstarten?** 

**Eerst ga je naar settings.**

![](https://github.com/Brunace/Project-IT-Landscape/blob/main/Wiki_images/Schermafbeelding%202025-06-01%20014103.png)
**Daarna ga je naar 'Secrets and variabels' > 'Actions'**
![](https://github.com/Brunace/Project-IT-Landscape/blob/main/Wiki_images/Schermafbeelding%202025-06-01%20014345.png)



**Wanneer je dat gedaan hebt, moet je deze 2 bestanden aanmaken.**
![](https://github.com/Brunace/Project-IT-Landscape/blob/main/Wiki_images/Schermafbeelding%202025-06-01%20014415.png)
**In deze bestanden zet je je user en wachtwoord van Docker, zie de afbeelding van waar je je user terug kan vinden.**
![](https://github.com/Brunace/Project-IT-Landscape/blob/main/Wiki_images/docker%20user.png)



**Wanneer je dat gedaan hebt maak je een bestand en clone je hier je git in. Daarna open je dit bestand in VS Code. en maak je een build.yml bestand aan en een package.json**


![](https://github.com/Brunace/Project-IT-Landscape/blob/main/Wiki_images/Schermafbeelding%202025-06-01%20014856.png)



**Daarna plaats je deze code in de "build.yml"**
![](https://github.com/Brunace/Project-IT-Landscape/blob/main/Wiki_images/Schermafbeelding%202025-06-01%20015001.png)



**En deze code in "Package.json"**

![](https://github.com/Brunace/Project-IT-Landscape/blob/main/Wiki_images/Schermafbeelding%202025-06-01%20015040.png)



**Vervolgens doe je `npm install` in de terminal van de package.json en daarna voer je deze commands uit in de git bash van deze map:**


![](https://github.com/Brunace/Project-IT-Landscape/blob/main/Wiki_images/Schermafbeelding%202025-06-01%20013519.png)



**Ten laatste kan je naar je actions gaan in je repository en wanneer het vinkje groen is heb je een werkende CI/CD Pipeline gelegd (Ik had 2 rode testen wegens vergeten van wachtwoord)**


![](https://github.com/Brunace/Project-IT-Landscape/blob/main/Wiki_images/Schermafbeelding%202025-06-01%20014451.png)


# Bronnen

* https://docs.docker.com/get-started/workshop/02_our_app/
* https://docs.github.com/en/actions/use-cases-and-examples/publishing-packages/publishing-docker-images#publishing-images-to-github-packages
* https://www.elasticweb.nl/kennisbank/continuous-integration-en-continuous-delivery-verder-uitgelegd
* https://workingtalent.nl/continuous-integration-continuous-deployment

* https://www.youtube.com/watch?v=euEkYEFCrI8



