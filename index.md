---
title: "Andrew Phakeovilay"
description: "Étudiant en BTS SIO — Option SISR"
# Remplacez le chemin ci-dessous par votre photo de profil (ex : /assets/img/ma_photo.jpg)
avatar: "/assets/img/logo_btssio.webp"
avatar_alt: "Logo BTS SIO — Lycée Henri Matisse Cugnaux"
# Vos coordonnées et liens (propagés automatiquement dans l'en-tête et le menu du site)
ville: "Cugnaux / Toulouse"
email: "andrew.p_pro@outlook.com"
linkedin: "https://www.linkedin.com/in/andrew-phakeovilay-731925234"
github: "https://github.com/andrew-phakeovilay"
cv_url: "./assets/cv.pdf"
---

## Profil

Étudiant en **BTS Services Informatiques aux Organisations (BTS SIO)** — option **SISR** au **Lycée Henri Matisse (Cugnaux)**.

Passionné par **l'administration des systèmes et réseaux** ainsi que par la **cybersécurité**, je développe mes compétences techniques et méthodologiques à travers mes projets d'atelier de professionnalisation, mes travaux pratiques et mes périodes de stage en entreprise.

---

## Parcours académique

* **2024 – 2026 : BTS SIO (Option SISR)** — *Lycée Henri Matisse, Cugnaux*
  * Administration des systèmes et réseaux, gestion de parc, développement et cybersécurité.
* **2024 : BUT Informatique Parcours A** — *IUT Blagnac, Blagnac*
  *  Développement d'applications

---

## Expériences professionnelles et stages

### Stage de 1ère année BTS SIO — *[Nom de l'entreprise]* *(À venir / Dates)*
* **Missions principales :**
  * *[Exemple : Mise en place d'une infrastructure réseau segmentée / Développement d'un module métier]*
  * *[Lien vers la fiche de réalisation correspondante]*

### TEST Stage de 1re année — *Clinique Sainte-Anne (Montpellier)* *(Mai 2025)*
* **Missions principales :**
  * Automatisation du déploiement de l'agent GLPI par GPO Active Directory et remontée d'inventaire.
  * Voir la réalisation : [Déploiement d'un agent GLPI](./realisations/gestion_de_parc/fiche_glpi.html)

### Professeur à domicile - *Acadomia* *(2 mois 2026)*
* **Missions principales :**
  * *Enseignement de cours de mathématiques de 1ère et 3ème*
  * *Interaction dynamique avec les élèves*

### POE Équipier Polyvalent - *LIDL* *(2 mois 2026)*
* **Missions principales :**
  * *Gestion des opérations courantes en magasin*
  * *Réapprovisionnement et mise en rayon des produits*
  * *Accueil et orientation des clients*
  * *Respect des procédures de qualité, d’hygiène et de sécurité*

### Stagiaire Développeur — *Soplami* *(4 mois 2024)*
* **Missions principales :**
  * *Participation à la migration d’une application web de PHP vers JavaScript*
  * *Refactorisation et optimisation du code existant afin d'améliorer la maintenabilité et les performances*
  * *Amélioration et gestion de la base de données*
  * *Réalisation de tests et corrections d’anomalies*

### Stagiaire Développeur — *Mecaprotec* *(2 mois 2023)*
* **Missions principales :**
  * *Participation à la migration et à l’administration d’un serveur LAMP*
  * *Traitement et résolution de tickets de support informatique*
  * *Rédaction de documentation technique et procédures internes*
  * *Assistance aux équipes techniques sur les tâches de maintenance*

---

## Projet professionnel

À l'issue de mon BTS SIO, je souhaite :
* **Objectif métier :** Devenir *Technicien support*.

---

## Contact et liens utiles

{%- if page.cv_url contains '://' -%}
  {%- assign cv_href = page.cv_url -%}
{%- else -%}
  {%- assign cv_href = page.cv_url | relative_url -%}
{%- endif %}

* **CV en ligne :** [Consulter mon CV]({{ cv_href }})
* **LinkedIn :** [{{ page.linkedin | remove: 'https://' | remove: 'http://' }}]({{ page.linkedin }})
* **GitHub :** [{{ page.github | remove: 'https://' | remove: 'http://' }}]({{ page.github }})
* **Email :** [{{ page.email }}](mailto:{{ page.email }})
