# Student Management API - Documentation du Projet

## 📋 Description du Projet

Ce lab guide pas à pas la réalisation d’une API REST de gestion des étudiants avec Spring Boot, MySQL, Spring Data JPA, DTO, record, mapper manuel et Swagger UI.
L’objectif n’est pas seulement de produire du code fonctionnel. L’objectif est aussi de comprendre le rôle de chaque couche, la logique de circulation des données, et la manière d’organiser une application backend de façon propre et professionnelle.
À la fin du lab, l’application sera capable de :
enregistrer un étudiant dans MySQL
afficher tous les étudiants
rechercher un étudiant par identifiant
modifier les informations d’un étudiant
supprimer un étudiant
tester toutes les opérations à partir de Swagger UI

## 🛠 Technologies Utilisées
Java 17

Spring Boot 3.5.11

Spring Web (Endpoints REST)

Spring Data JPA (Persistance)

MySQL (Base de données)

Swagger/OpenAPI (Documentation et tests)

Java Records (DTOs)

Maven (Gestion des dépendances)

## 📁 Architecture du Projet
[src/main/java/ma/fst/studentapi/
│
├── controller/
│   └── StudentController.java
├── dto/
│   ├── StudentRequestDTO.java
│   └── StudentResponseDTO.java
├── entity/
│   └── Student.java
├── exception/
│   ├── GlobalExceptionHandler.java
│   └── ResourceNotFoundException.java
├── mapper/
│   └── StudentMapper.java
├── repository/
│   └── StudentRepository.java
├── service/
│   └── StudentService.java
└── StudentApiApplication.java]

## 🚀 Installation et Démarrage
[JDK 17+

MySQL

Maven]




## 📸 Tests Swagger - Scénario Complet

### Test 1 : Création d'un étudiant (POST)


**Capture d'écran - Réponse :**
![POST-Response](screenshots/post-response.png)

---

### Test 2 : Liste de tous les étudiants (GET)



**Capture d'écran - Réponse :**
![GETALL-Response](screenshots/getall-response.png)

---

### Test 3 : Recherche par ID (GET)



**Capture d'écran - Réponse :**
![GETBYID-Response](screenshots/getbyid-response.png)

---


### Test 5 : Suppression d'un étudiant (DELETE)


**Capture d'écran - Réponse :**
![DELETE-Response](screenshots/delete-response.png)

---

### Test 6 : Vérification après suppression (GET)


**Capture d'écran - Réponse :**
![GETAFTERDELETE-Response](screenshots/getafterdelete-response.png)

---


## 👨‍💻 Auteur

AIT LECHGUEUR BASMA


