# Lab 8 : Threads et AsyncTask en Android
analyste : Youssra Norddine
**Contexte :** 4ème année Ingénierie Cybersécurité & Réseaux (EMSI)
**Sujet :** développement d’une application Android comportant un bouton qui lance un traitement long et un bouton qui affiche immédiatement un Toast.

---

Ce projet présente une application Android pédagogique qui montre comment gérer des tâches asynchrones sans bloquer le fil d’exécution principal (UI Thread).

## Description

L’application met en œuvre deux approches courantes pour exécuter des opérations lourdes en arrière-plan, tout en conservant une interface utilisateur fluide et réactive.

## Fonctionnalités

1. **Chargement d’image (Thread + Handler)** : simule le téléchargement ou l’affichage d’une image complexe en utilisant un `Thread` Java classique, puis met à jour l’interface via un `Handler`.
2. **Calcul intensif (AsyncTask)** : réalise un calcul lourd en arrière-plan avec la classe `AsyncTask`, en affichant l’avancement sur une barre de progression.
3. **Test de réactivité** : un bouton affiche un message (`Toast`) immédiatement pour démontrer que l’interface reste réactive pendant l’exécution des tâches.

## Concepts techniques

- **UI Thread** : gère l’affichage et les interactions utilisateur.
- **Background Thread** : exécute des tâches longues comme des calculs ou des délais simulés.
- **Handler / Looper** : permet de transmettre les résultats depuis le thread secondaire vers le thread principal.
- **AsyncTask** : structure une tâche en plusieurs étapes (avant, pendant, progression, après).

## Aperçu de l’interface

L’interface inclut :
- un champ de statut (`TextView`) pour informer l’utilisateur,
- une barre de progression (`ProgressBar`) pour le retour visuel,
- un espace de présentation d’image (`ImageView`),
- trois boutons d’action.

## Installation

1. Cloner le dépôt.
2. Ouvrir le projet dans **Android Studio**.
3. Synchroniser Gradle.
4. Exécuter l’application sur un émulateur ou un appareil réel (API 24+ recommandé).

## Test et validation

<img width="311" height="696" alt="image" src="https://github.com/user-attachments/assets/a5e4bfd0-924e-434b-bed2-bc9cf57cdfa1" />

<img width="313" height="731" alt="image" src="https://github.com/user-attachments/assets/eb7e785e-94fd-475a-9599-49c756e57e62" />

---
*Ce projet a été réalisé dans le cadre du cours sur la programmation concurrente sous Android.*
