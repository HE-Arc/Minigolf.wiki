# Backend

Ne contient que des données et n'est en charge d'aucune logique autre que de la création automatique de certaines entités de la BDD (`City`, `Area`, `Country`) en fonction des données des champs `city`, `area`, `country` envoyées lors de la première utilisation de l'app par l'utilisateur et si les entités correspondantes à ces champs n'existent pas encore.

Pour pouvoir tester correctement le projet, il serait interessant (nécessaire) de la déployer sur un serveur externe à la HE-Arc pour permettre aux Smartphones de contacter le serveur. Github For Education met à disposition 50$ de crédit Digital Ocean ainsi que plusieurs registrar pour des noms de domaines (1 an gratuit). 

### Technologies
* Laravel
* Apache

### Objectifs principaux

* API REST exposant des données à l'usage de l'application mobile et du site web
* Centralise les données des utilisateurs de l'application
* Authentification simple (pas d'utilisation d'Auth0) mais sécurisée avec JWT pour les utilisateurs de l'application Android.


### Modèles

* `User`
  * ID, km_swept, created_at, last_update, area(fk), city(fk), country(fk)
  * Création lors de l'activation de l'application Android
* `City`
  * ID, name, area(fk), country(fk)
  * Création lors de la création d'un `User` et si cette `City` n'existe pas
* `Country`
  * ID, name
  * Création lors de la création d'un `User` et si ce `Country` n'existe pas
* `Swipe` 
  * ID, user(fk), distance, created_at

### Endpoints

* **api/auth**:
  * POST: (Se renseigner sur l'auth à partir d'un téléphone)
    * retourne: SecretKey & Refresh
* **api/users**
  * GET: `User` list
  * POST: Create `User` 
    * Ne peut être appelé que de l'app Android ()
* **api/users/pk**
  * GET: `User`
  * PATCH: Update `User` data 
    * Ne peut être appelé que de l'app Android
  * DELETE: Remove `User` 
    * Ne peut être appelé que de l'app Android
* **api/cities**
  * GET: `City` list
* **api/cities/pk**
  * GET: `City`
* **api/countries**
  * GET: `Country` list
* **api/countries/pk**
  * GET: `Country`
* **api/swipes/**
  * GET: Summary (À discuter, singleton?, mass computing?, ...)
* **api/swipes/user/pk**
  * GET: `Swipe` list (À discuter) 
  * POST: Bulk create `Swipe` entities
    * Reçois un `array` d'objets `Swipe`
    * Ne peut être appelé que de l'app Android
* **api/swipes/city/pk**
  * GET: `Swipe` list (À discuter, summary?, list?, both?) 
* **api/swipes/area/pk**
  * GET: `Swipe` list (À discuter, summary?, list?, both?) 
* **api/swipes/country/pk**
  * GET: `Swipe` list (À discuter, summary?, list?, both?) 


### Serializers

**Todo**