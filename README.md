# GreenTech Solutions

## État des lieux de la consommation d'électricité des logements dans la métropole de Lyon

---

## 🎯 Objectifs

GreenTech Solutions vous propose un outil de pilotage permettant de comprendre **comment les logements de la métropole de Lyon consomment de l'électricité** et **quels logements sont prioritaires** pour une rénovation énergétique.

Le rapport dresse donc un état des lieux :

- de la **consommation d'électricité** des logements (en énergie finale) et de sa répartition par usage ;
- de la **performance énergétique** des logements (étiquettes DPE de A à G) et des facteurs qui l'expliquent ;
- des **logements prioritaires** (chauffés à l'électricité et classés E, F ou G) et de leur localisation.

**Périmètre :** logements neufs et existants de la métropole de Lyon. La page « Consommation » porte uniquement sur les logements existants, car les données de consommation disponibles pour le neuf étaient insuffisantes.

**Outils :** Power BI · Canva · GitHub Desktop

---

## 📦 Livrables

| Livrable | Lien |
|---|---|
| Rapport publié sur Power BI Service | [Ouvrir le rapport](https://app.powerbi.com/groups/92955c2f-6bab-48be-9d61-491f7e9667a5/reports/0a2cf014-88de-462d-95f3-7712ebd95dcb/da24721dda1f680753cc?experience=power-bi) |
| Maquette et charte graphique | [Voir sur Canva](https://canva.link/v34ez3ukd0l40sv) |
| Vidéo de démonstration | [Voir sur YouTube](https://youtu.be/X6jph7SqOVA) |
| Documentation technique | [Documentation_technique_GreenTech_Solutions](Documentation_technique_GreenTech_Solutions.pdf) |
| Documentation fonctionnelle | [Documentation_fonctionnelle_GreenTech_Solutions](Documentation_fonctionnelle_GreenTech_Solutions.pdf) |

---

## 📊 Le rapport

| Page | Question traitée |
|---|---|
| Consommation | Comment les logements consomment-ils de l'électricité ? *(logements existants uniquement)* |
| Performance énergétique | Quels facteurs expliquent la performance énergétique des logements ? |
| Priorités | Où se trouvent les logements à rénover en priorité (chauffés à l'électricité et classés E, F ou G) ? |

Toutes les pages sont filtrables par commune et disposent d'un bouton de réinitialisation des filtres.

---

## 🗂️ Sources de données

| Source | Description | Lien |
|---|---|---|
| ADEME – DPE logements existants | Diagnostics de performance énergétique (étiquettes, consommations, équipements, période de construction…) | [dpe03existant](https://data.ademe.fr/datasets/dpe03existant) |
| ADEME – DPE logements neufs | Diagnostics de performance énergétique des logements neufs | [dpe02neuf](https://data.ademe.fr/datasets/dpe02neuf) |
| Enedis | Données de consommation électrique | [data.gouv.fr](https://defis.data.gouv.fr/defis/65b76f15d7874915c8e41298) |
| Base Adresse Nationale | Référentiel des adresses et communes | [adresse.data.gouv.fr](https://adresse.data.gouv.fr/donnees-nationales) |

Les données DPE (logements neufs et existants) ont été récupérées via l'API de l'ADEME, filtrées sur les communes de la métropole de Lyon, puis transformées dans Power Query.

---

## ⚙️ Utilisation

1. Installer **Power BI Desktop**.
2. Cloner le repository.
3. Ouvrir le fichier **.pbix** du dossier.

---

## 👥 Équipe

**NICOLAS Maëva · TEMIRBOULATOVA Pétimate · GAVAZZI Vincent**

BUT Science des Données – IUT Lumière Lyon 2 – Décembre 2026
