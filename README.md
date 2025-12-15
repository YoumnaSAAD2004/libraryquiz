# Application de gestion de bibliothèque avec quiz, récompenses et chatbot

## Présentation du projet

Cette application web permet de gérer une bibliothèque en ligne en intégrant un système de quiz et de récompenses afin d’encourager la lecture et l’engagement des utilisateurs.  
Elle propose des fonctionnalités de gestion des livres, des utilisateurs, des emprunts et des quiz, ainsi qu’un système de points et de badges reflétant la progression des utilisateurs.

Le projet a été initialement pensé dans une architecture PHP/MySQL, puis cette version a été développée avec le framework **Django (Python)** afin de renforcer la structuration du code, la séparation des responsabilités et la maintenabilité de l’application.

---

## Fonctionnalités principales

### Authentification et gestion des rôles
- Inscription et connexion des utilisateurs
- Gestion des accès selon les rôles (employés, responsable IT)
- Sécurisation des fonctionnalités selon les permissions

### Gestion des utilisateurs
- Création, modification et suppression des comptes utilisateurs
- Gestion du profil utilisateur
- Consultation du score et de l’historique des quiz
- Suivi des emprunts effectués

### Gestion des livres
- Ajout de nouveaux livres
- Modification des informations d’un livre
- Suppression de livres
- Recherche par titre, auteur ou catégorie

### Emprunts et retours
- Emprunt de livres
- Retour de livres
- Historique détaillé des emprunts par utilisateur

### Système de quiz
- Création de quiz associés à des livres existants
- Participation des utilisateurs aux quiz
- Correction automatique des réponses
- Calcul du score obtenu

### Système de récompenses
- Attribution de points après chaque quiz réussi
- Suivi de la progression de l’utilisateur
- Attribution automatique de badges ou de niveaux selon le score

### Tableau de bord administrateur
- Consultation de statistiques globales
- Suivi de l’activité de la plateforme

---

## Chatbot LibraryBot

L’application intègre un chatbot nommé **LibraryBot**, conçu comme un assistant spécialisé pour accompagner les utilisateurs dans l’utilisation de la plateforme LibraryQuiz.

Le chatbot repose sur une interface conversationnelle intégrée côté frontend et utilise l’API OpenAI pour générer des réponses, selon un ensemble de règles strictes définies dans le code.

### Rôle et périmètre du chatbot
LibraryBot est volontairement **restreint à un domaine fonctionnel précis**.  
Il répond uniquement aux questions liées :
- aux livres existants
- aux quiz
- aux badges et niveaux
- aux emprunts
- à la navigation sur le site

Toute question hors de ce périmètre déclenche une réponse indiquant que le chatbot est spécialisé pour la plateforme LibraryQuiz.

### Fonctionnement
- Le chatbot est accessible via une page dédiée (`chatbot.html`)
- Les messages de l’utilisateur sont envoyés à l’API OpenAI avec un prompt structuré
- Le prompt définit explicitement :
  - les règles de réponse
  - le format attendu pour les quiz
  - les conditions de validation des livres
  - les règles de badges et d’emprunts
- Les réponses sont affichées en temps réel grâce à un mécanisme de streaming

### Fonctionnalités spécifiques du chatbot
- Résumé de livres existants
- Génération automatique de quiz de 5 questions à choix multiple
- Indication de la bonne réponse pour chaque question
- Explication des règles de badges et de progression
- Aide à la navigation sur la plateforme

### Objectifs techniques
- Mise en œuvre d’une interface conversationnelle dynamique
- Utilisation contrôlée d’une API de génération de texte
- Gestion du streaming des réponses
- Amélioration de l’expérience utilisateur par l’assistance contextuelle

---

## Technologies utilisées

### Backend
- Python 3
- Django

### Frontend
- HTML / CSS
- Bootstrap
- django-crispy-forms
- crispy-bootstrap4 ou crispy-bootstrap5

### Base de données
- SQLite (base par défaut de Django)

