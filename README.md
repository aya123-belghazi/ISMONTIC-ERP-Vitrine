# ISMONTIC ERP — Gestion Pédagogique

> Plateforme web centralisée pour digitaliser la gestion pédagogique et administrative de l'ISMONTIC (ISTA NTIC Tanger).
> **Projet de fin d'études 2025/2026** · Technicien Spécialisé en Développement Informatique, option Full Stack.

🔒 **Le code source est privé.** Ce dépôt présente le projet (fonctionnalités, architecture, captures d'écran). L'accès au code est disponible sur demande pour les recruteurs : voir la section [Contact](#contact).

---

## Aperçu

L'ISMONTIC gérait de façon traditionnelle ses notes, absences, documents et demandes administratives, ce qui entraînait des pertes de temps et des difficultés d'accès à l'information. Cette plateforme web remplace ces démarches manuelles par un système **centralisé, sécurisé et responsive**, avec **4 espaces** adaptés au rôle de chaque utilisateur : visiteur, administration, formateur et stagiaire.

## Captures d'écran

<table>
  <tr>
    <td><img src="screenshots/01-accueil.png" alt="Page d'accueil" width="400"></td>
    <td><img src="screenshots/02-connexion.png" alt="Page de connexion" width="400"></td>
  </tr>
  <tr>
    <td align="center">Accueil (espace visiteur)</td>
    <td align="center">Connexion</td>
  </tr>
  <tr>
    <td><img src="screenshots/03-dashboard-admin.png" alt="Tableau de bord du directeur" width="400"></td>
    <td><img src="screenshots/04-formateur-absences.png" alt="Gestion des absences par le formateur" width="400"></td>
  </tr>
  <tr>
    <td align="center">Tableau de bord du directeur</td>
    <td align="center">Appel et absences (formateur)</td>
  </tr>
  <tr>
    <td><img src="screenshots/05-stagiaire-dashboard.png" alt="Tableau de bord du stagiaire" width="400"></td>
    <td><img src="screenshots/06-stagiaire-notes.png" alt="Consultation des notes" width="400"></td>
  </tr>
  <tr>
    <td align="center">Tableau de bord du stagiaire</td>
    <td align="center">Suivi des notes</td>
  </tr>
</table>

<details>
<summary><b>Voir plus de captures (9)</b></summary>
<br>

<table>
  <tr>
    <td><img src="screenshots/07-faq-chatbot.png" alt="FAQ et chatbot" width="400"></td>
    <td><img src="screenshots/08-admin-import-emploi-du-temps.png" alt="Import Excel de l'emploi du temps" width="400"></td>
  </tr>
  <tr>
    <td align="center">FAQ et chatbot (visiteur)</td>
    <td align="center">Import Excel de l'emploi du temps (directeur)</td>
  </tr>
  <tr>
    <td><img src="screenshots/09-admin-statistiques-absences.png" alt="Statistiques d'absences" width="400"></td>
    <td><img src="screenshots/10-admin-gestion-utilisateurs.png" alt="Gestion des utilisateurs" width="400"></td>
  </tr>
  <tr>
    <td align="center">Statistiques d'absences (directeur)</td>
    <td align="center">Gestion des utilisateurs (directeur)</td>
  </tr>
  <tr>
    <td><img src="screenshots/11-formateur-dashboard.png" alt="Tableau de bord du formateur" width="400"></td>
    <td><img src="screenshots/12-formateur-notes.png" alt="Saisie des notes" width="400"></td>
  </tr>
  <tr>
    <td align="center">Tableau de bord du formateur</td>
    <td align="center">Saisie des notes (formateur)</td>
  </tr>
  <tr>
    <td><img src="screenshots/13-responsable-attestations.png" alt="Demandes d'attestations" width="400"></td>
    <td><img src="screenshots/14-stagiaire-reclamations.png" alt="Réclamations du stagiaire" width="400"></td>
  </tr>
  <tr>
    <td align="center">Demandes d'attestations (responsable des stagiaires)</td>
    <td align="center">Réclamations (stagiaire)</td>
  </tr>
  <tr>
    <td colspan="2" align="center"><img src="screenshots/15-stagiaire-elearning.png" alt="Ressources d'e-learning" width="400"><br>Ressources d'e-learning (stagiaire)</td>
  </tr>
</table>

</details>

## Fonctionnalités par espace

### 🌐 Espace Visiteur
- Présentation de l'établissement, de ses valeurs et de ses objectifs
- Catalogue des filières 
- Présentation du staff, actualités, horaires et coordonnées
- Localisation avec carte interactive (Google Maps) et liens vers les réseaux sociaux
- FAQ et **chatbot** pour répondre aux questions fréquentes
- Formulaire de contact
- **Mode clair / sombre**

### 🏛️ Espace Administration — Directeur
- Tableau de bord avec indicateurs clés (taux d'absences, utilisateurs actifs, emplois du temps) et alertes automatiques
- Planification : emplois du temps, affectation des modules aux formateurs, répartition des groupes
- **Import de données depuis des fichiers Excel**
- Statistiques d'absences par module, groupe ou période, avec rapports exportables en **PDF / Excel**
- Alertes de dépassement du seuil d'absences
- Traitement des demandes administratives (attestations) avec génération des documents
- Gestion des comptes : activation / désactivation, réinitialisation des mots de passe, rôles et permissions
- Paramétrage global de la plateforme

### 🗂️ Espace Administration — Responsable des stagiaires
- Tableau de bord opérationnel (stagiaires actifs, taux d'absences, dossiers à traiter)
- Consultation des emplois du temps des groupes et des formateurs (lecture seule, export PDF)
- Suivi des absences, traitement des justificatifs et statistiques
- Gestion des demandes d'attestations : notifications aux stagiaires et planification des rendez-vous de retrait
- Supervision des comptes utilisateurs

### 👩‍🏫 Espace Formateur
- Tableau de bord : cours programmés, groupes, modules, absences récentes
- Emploi du temps hebdomadaire (présentiel ou à distance)
- Enregistrement des absences et retards avec chargement automatique de la liste des stagiaires, justificatifs et corrections
- Saisie des notes par groupe, module et type d'évaluation
- Statistiques d'assiduité et de performance
- Profil professionnel (groupes encadrés, modules, volume horaire)

### 🎓 Espace Stagiaire
- Tableau de bord : dernières notes, annonces, prochains cours, taux de présence, moyenne générale
- Profil personnel modifiable
- Historique des notes par module et évaluation
- Emploi du temps interactif téléchargeable en PDF
- Documents pédagogiques et administratifs
- Annonces et actualités
- Réclamations et support : type de demande, pièces jointes, suivi en temps réel
- Demande d'attestations et prise de rendez-vous
- Couverture médicale
- Accès centralisé aux ressources d'**E-learning** (ScholarVox, OFPPT Langues, Altissia, Microsoft Teams)

## Technologies

| Couche | Technologies |
|---|---|
| Front-end | React.js (application monopage), Tailwind CSS |
| Back-end | Laravel (architecture MVC), API REST, authentification et gestion des rôles |
| Base de données | MySQL, schéma géré avec les migrations Laravel, identifiants UUID |
| Conception | Modélisation UML et Merise, maquettes Figma |
| Outils | Git / GitHub (branches et merge requests), Jira (Scrum), Postman, VS Code |

## Architecture

```
┌──────────────────┐    API REST (JSON)    ┌──────────────────┐         ┌───────────┐
│  Front-end React │ ◄───────────────────► │  Back-end Laravel │ ◄─────► │   MySQL   │
│  + Tailwind CSS  │                       │  (MVC, routes API)│         │ (migrations)
└──────────────────┘                       └──────────────────┘         └───────────┘
```

Le front-end et le back-end sont séparés et communiquent via une API REST. Les routes ont été testées avec Postman avant leur intégration côté client.

## Méthodologie

- **Scrum** : sprints de 2 semaines, backlog géré sur **Jira**
- **5 phases** : analyse et spécification, conception UI/UX (Figma), back-end Laravel, front-end React, tests et déploiement
- **Git** : développement par branches isolées, puis fusion vers la branche principale

## Équipe

Projet réalisé en équipe de trois :

- **Aya BELGHAZI**
- **Yasmine HARROUDI**
- **Zaid SAOUSAOU**

Encadrante : Mme EL AKEL Bouchra.

### Ma contribution
 
 
Les tâches ont été réparties entre les trois membres de l'équipe sur **Jira** (deux projets : *ISMONTIC Front-End* et *PFE Back-End*, organisés en sprints). Mes réalisations :
 
**Front-end (React)**
- Conception de l'architecture de navigation : sitemap global et diagramme de flux
- Création de la charte graphique de l'ISMONTIC (logo, couleurs, typographie)
- Développement des pages **Filières** et **Staff** de l'espace visiteur (grilles et cartes)
- Développement des pages **Documents** et **E-learning** de l'espace stagiaire (listes et téléchargements)
- Mise en place de l'architecture des données *mock* pour développer l'interface avant l'API
 
**Back-end (Laravel)**
- Développement de l'**API REST des deux espaces d'administration** : **Directeur** et **Responsable des stagiaires** (gestion des comptes, emplois du temps, absences et justificatifs, attestations, statistiques)
- Création des **seeders** (utilisateurs et profils, données pédagogiques, contenu CMS) pour disposer de données de test
- Génération des squelettes des contrôleurs de l'API
 
**Qualité et livraison**
- Tests croisés de l'espace Administration
- Préparation de la présentation et de la démonstration pour la soutenance

## Perspectives d'évolution

- Modules prédictifs (intelligence artificielle) pour anticiper le décrochage scolaire ou optimiser les emplois du temps
- Application mobile pour les stagiaires et les formateurs
- API d'interopérabilité avec d'autres systèmes de gestion académique

## Contact

**BELGHAZI Aya** — Développeuse Full Stack

- LinkedIn : [linkedin.com/in/aya-belghazi](https://linkedin.com/in/aya-belghazi/)
- E-mail : ayabelghazi263@gmail.com

Un accès au code source ou une démonstration en direct peut être organisé sur demande.

---

© 2026 — Tous droits réservés. Le contenu de ce dépôt (textes et images) ne peut pas être réutilisé sans autorisation.