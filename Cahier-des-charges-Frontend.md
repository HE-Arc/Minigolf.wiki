# Application web

Application qui met en forme les données récoltées sur le serveur. 

### Technologies

* Docker
* [Nuxt](https://nuxtjs.org/) (framework VueJS)
* [Vuetify](https://vuetifyjs.com/) (material design)
* [ApexChartsJS](https://apexcharts.com/) (data visualization)

### Objectifs principaux

* Site web de consultation des données 
  * Pas de modification de l'état
  * N'est pas axé sur un utilisateur
* Landing:
  * Bref présentation du concept
  * Mise en avant de certaines statistiques
* Page des classements:
  * Par: Villes / Régions / Pays / Monde
  * Quantité de données: Journalier / Hebdomadaire / Mensuel / annuel
* Page de statistiques (plots)
  * Affiche la progression du total de swipe en fonction du temps pour:
    * Utilisateur / Ville / Région / Pays / Monde
    * Quantité de données: Journalier / Hebdomadaire / Mensuel / annuel

### Objectifs secondaires

* Amener le concept des points d'intérêt au site web
  * Point d'intérêt "scale" sur la quantité d'utilisateurs
    * "Aujourd'hui l'humanité a swipé jusqu'à Vénus"
    * "Les habitants de Monbled ont traversé la Russie à coup de swipe"
    * ...
  * Infographies correspondantes