---
title: "Prénom NOM"
description: "Étudiant(e) en BTS SIO — Option [SISR / SLAM]"
# Remplacez le chemin ci-dessous par votre photo de profil (ex : /assets/img/ma_photo.jpg)
avatar: "/assets/img/logo_btssio.webp"
avatar_alt: "Logo BTS SIO — Lycée Henri Matisse Cugnaux"
# Vos coordonnées et liens (propagés automatiquement dans l'en-tête et le menu du site)
ville: "Cugnaux / Toulouse"
email: "prenom.nom@exemple.fr"
linkedin: "https://www.linkedin.com/in/votre-profil"
github: "https://github.com/lynjadev"
cv_url: "https://votre-lien-cv.fr"
---

## Profil

Étudiant(e) en **BTS Services Informatiques aux Organisations (BTS SIO)** — option **[SISR / SLAM]** au **Lycée Henri Matisse (Cugnaux)**.

Passionné(e) par **[l'administration des systèmes et réseaux / le développement d'applications et la conception logicielle]** ainsi que par la **cybersécurité**, je développe mes compétences techniques et méthodologiques à travers mes projets d'atelier de professionnalisation, mes travaux pratiques et mes périodes de stage en entreprise.

---

## Parcours académique

<<<<<<< HEAD
Je m'appelle **Andrew PHAKEOVILAY**, étudiant en **BTS SIO** — option **SISR** au sein de **Henri Matisse**.

Passionné(e) par l'informatique, **l'administration des systèmes et réseaux** ainsi que la **cybersécurité**, je développe mes compétences techniques et méthodologiques à travers mes projets d'atelier de professionnalisation, mes travaux pratiques et mes périodes de stage en entreprise.

---

## 🎓 Mon Parcours Académique

* **2026 – 2028 : BTS SIO (Option SISR)** — *Lycée Henri Matisse, Cugnaux*
=======
* **2024 – 2026 : BTS SIO (Option [SISR / SLAM])** — *Lycée Henri Matisse, Cugnaux*
>>>>>>> upstream/main
  * Administration des systèmes et réseaux, gestion de parc, développement et cybersécurité.
* **2024 : BUT Informatique Parcours A** — *IUT Blagnac, Blagnac*
  *  Développement d'applications

---

## Expériences professionnelles et stages

### Stage de 2e année — *[Nom de l'entreprise]* *(À venir / Dates)*
* **Missions principales :**
  * *[Exemple : Mise en place d'une infrastructure réseau segmentée / Développement d'un module métier]*
  * *[Lien vers la fiche de réalisation correspondante]*

### Stage de 1re année — *Clinique Sainte-Anne (Montpellier)* *(Mai 2025)*
* **Missions principales :**
  * Automatisation du déploiement de l'agent GLPI par GPO Active Directory et remontée d'inventaire.
  * Voir la réalisation : [Déploiement d'un agent GLPI](./realisations/gestion_de_parc/fiche_glpi.html)

---

## Projet professionnel

À l'issue de mon BTS SIO, je souhaite :
* **Objectif métier :** Devenir *Technicien support*.

---

## Contact et liens utiles

<<<<<<< HEAD
* 📄 **CV en ligne :** [Consulter mon CV](./cv.pdf)
* 💼 **LinkedIn :** [linkedin.com/in/andrew-phakeovilay](https://www.linkedin.com/in/andrew-phakeovilay-731925234/?isSelfProfile=true)
* 💻 **GitHub :** [github.com/andrew-phakeovilay](https://github.com/andrew-phakeovilay/)
* ✉️ **Email :** [andrew.p_pro@outlook.com](mailto:andrew.p_pro@outlook.com)
=======
{%- if page.cv_url contains '://' -%}
  {%- assign cv_href = page.cv_url -%}
{%- else -%}
  {%- assign cv_href = page.cv_url | relative_url -%}
{%- endif %}

* **CV en ligne :** [Consulter mon CV]({{ cv_href }}) *(modifiez `cv_url` en haut de ce fichier, ou pointez vers un PDF local ex. `/assets/cv.pdf`)*
* **LinkedIn :** [{{ page.linkedin | remove: 'https://' | remove: 'http://' }}]({{ page.linkedin }})
* **GitHub :** [{{ page.github | remove: 'https://' | remove: 'http://' }}]({{ page.github }})
* **Email :** [{{ page.email }}](mailto:{{ page.email }})
>>>>>>> upstream/main
