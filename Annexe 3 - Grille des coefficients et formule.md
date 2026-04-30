---
title: Annexe 3 — Méthode objective de calcul du coefficient de risque
scope: Méthode mathématique de calcul du coefficient de risque à partir d'indicateurs de traction observables, et modalités de calcul du plafond de remboursement par fonctionnalité
status: prêt_à_présenter
last_update: 2026-04-23
---

# Annexe 3 — Méthode objective de calcul du coefficient de risque

*Annexée au [[Contrat de licence exclusive de logiciel|contrat de licence exclusive de logiciel]] et en faisant partie intégrante.*

---

## 1. Objet de la présente annexe

La présente annexe décrit la méthode objective employée par les Parties pour déterminer, à la date de chaque commande de Fonctionnalité, le coefficient servant au calcul du plafond de remboursement en financement différé, ainsi que le pourcentage additionnel appliqué au Chiffre d'affaires.

Le principe directeur retenu par les Parties est de **remplacer une appréciation subjective du niveau de risque par un calcul fondé sur des indicateurs de traction observables et mesurables** : chiffre d'affaires annualisé, croissance mensuelle, nombre d'Utilisateurs actifs et ancienneté du projet. Ces indicateurs sont arrêtés contradictoirement à la date de chaque devis, appliqués dans une formule contractuelle dont tous les paramètres sont figés au présent contrat, et produisent un coefficient que les Parties ne peuvent modifier unilatéralement.

## 2. Vue d'ensemble de la méthode

La méthode se déroule en quatre étapes successives.

**Étape 1 — Calcul des quatre sous-scores de traction** (entre 0 et 100), à partir des valeurs observées des quatre indicateurs.

**Étape 2 — Calcul du score de traction global *T*** (entre 0 et 100), par combinaison linéaire pondérée des quatre sous-scores.

**Étape 3 — Traduction du score *T* en probabilité d'échec *p*** (comprise entre 5 % et 40 %), par une fonction affine décroissante bornée.

**Étape 4 — Traduction de la probabilité *p* en coefficient** (somme d'une composante de base *x*, d'une composante d'option forfaitaire *y* et d'une composante d'option cessation de bonne foi *z*), chacune déterminée par interpolation linéaire dans une grille de référence.

## 3. Étape 1 — Calcul des sous-scores

Chaque sous-score est déterminé par lecture de la tranche du tableau correspondant dans laquelle se situe la valeur observée de l'indicateur. La règle de lecture est la suivante : pour une valeur donnée de l'indicateur, on retient le score de la tranche dont la borne inférieure est la plus élevée parmi celles qui sont inférieures ou égales à la valeur observée. Autrement dit, on lit **la valeur du palier strictement inférieur ou égal** à l'observation.

### 3.1 — Sous-score du chiffre d'affaires annualisé (*scoreCA*)

Le chiffre d'affaires annualisé est calculé par extrapolation simple : Chiffre d'affaires encaissé sur les trois mois calendaires précédant la date du devis, multiplié par quatre.

| Chiffre d'affaires annualisé | *scoreCA* |
|---|---|
| Inférieur à 1 000 € | 0 |
| Entre 1 000 € et 5 000 € | 20 |
| Entre 5 000 € et 15 000 € | 40 |
| Entre 15 000 € et 40 000 € | 60 |
| Entre 40 000 € et 80 000 € | 80 |
| Supérieur à 80 000 € | 100 |

### 3.2 — Sous-score de croissance mensuelle (*scoreCroissance*)

La croissance mensuelle moyenne est calculée sur les trois mois précédant la date du devis, comme la moyenne arithmétique des taux de croissance mensuels observés (d'un mois sur le mois précédent).

| Croissance mensuelle moyenne | *scoreCroissance* |
|---|---|
| Inférieure à 0 % (décroissance) | 0 |
| Entre 0 % et 5 % | 20 |
| Entre 5 % et 15 % | 50 |
| Entre 15 % et 30 % | 80 |
| Supérieure à 30 % | 100 |

### 3.3 — Sous-score du nombre d'utilisateurs actifs (*scoreClients*)

Le nombre d'Utilisateurs actifs est constaté au dernier jour du mois précédent la date du devis, conformément à la définition de l'Utilisateur actif retenue à l'article 1 du contrat.

| Nombre d'Utilisateurs actifs | *scoreClients* |
|---|---|
| Inférieur à 10 | 0 |
| Entre 10 et 50 | 20 |
| Entre 50 et 200 | 40 |
| Entre 200 et 1 000 | 60 |
| Entre 1 000 et 5 000 | 80 |
| Supérieur à 5 000 | 100 |

### 3.4 — Sous-score d'ancienneté (*scoreAncienneté*)

L'ancienneté est comptée en mois pleins depuis la date de mise en ligne commerciale de l'Application sur les plateformes de distribution. Ce sous-score reflète la maturité du projet : un projet jeune sans traction est moins sévèrement jugé qu'un projet ancien sans traction.

| Ancienneté | *scoreAncienneté* |
|---|---|
| Moins de 6 mois | 20 |
| Entre 6 mois et 12 mois | 40 |
| Entre 12 mois et 24 mois | 60 |
| Entre 24 mois et 36 mois | 80 |
| Supérieure à 36 mois | 100 |

## 4. Étape 2 — Score de traction global

Le score global de traction *T* est calculé par combinaison linéaire pondérée des quatre sous-scores, selon la formule :

> **T = 0,40 × *scoreCA* + 0,30 × *scoreCroissance* + 0,20 × *scoreClients* + 0,10 × *scoreAncienneté***

Les pondérations (0,40 ; 0,30 ; 0,20 ; 0,10) reflètent la hiérarchie retenue par les Parties : le chiffre d'affaires absolu est l'indicateur le plus probant, la croissance est le plus prédictif à moyen terme mais plus sensible au bruit en volume faible, le nombre d'utilisateurs traduit la base commerciale constituée, et l'ancienneté joue un rôle de correction pour ne pas pénaliser un projet jeune en démarrage.

Le score *T* est compris entre 0 (aucune traction sur tous les indicateurs) et 100 (traction maximale sur tous les indicateurs).

## 5. Étape 3 — Traduction en probabilité d'échec

La probabilité d'échec *p* est calculée à partir du score *T* par la formule suivante, exprimée en décimal :

> **p = max(0,05 ; min(0,40 ; 0,50 − (*T* / 100) × 0,45))**

Autrement dit : on calcule la valeur brute *p* = 0,50 − (*T* / 100) × 0,45 ; si cette valeur est inférieure à 0,05, on retient 0,05 (plancher) ; si elle est supérieure à 0,40, on retient 0,40 (plafond) ; sinon, on retient la valeur brute.

Cette fonction affine décroissante bornée produit les correspondances de référence suivantes :

| Score de traction *T* | Probabilité d'échec *p* |
|---|---|
| 0 | 40,00 % (plafond) |
| 10 | 40,00 % (plafond) |
| 20 | 40,00 % (plafond) |
| 30 | 36,50 % |
| 40 | 32,00 % |
| 50 | 27,50 % |
| 60 | 23,00 % |
| 70 | 18,50 % |
| 80 | 14,00 % |
| 90 | 9,50 % |
| 100 | 5,00 % (plancher) |

## 6. Étape 4 — Calcul du coefficient

### 6.1 — Grille de référence

Trois grilles de référence, figées au présent contrat, permettent de traduire la probabilité *p* en valeurs respectives des composantes *x* (base), *y* (supplément option forfaitaire) et *z* (supplément option cessation de bonne foi).

| Probabilité *p* | *x* (base) | *y* (option forfaitaire) | *z* (option cessation de bonne foi) | Coefficient maximum (toutes options) |
| --------------- | ---------- | ------------------------ | ------------------------------ | ------------------------------------ |
| 5 %             | 1,15       | + 0,10                   | + 0,05                         | 1,30                                 |
| 15 %            | 1,30       | + 0,15                   | + 0,15                         | 1,60                                 |
| 25 %            | 1,40       | + 0,20                   | + 0,20                         | 1,80                                 |
| 40 %            | 1,55       | + 0,25                   | + 0,30                         | 2,10                                 |

### 6.2 — Interpolation entre les valeurs de la grille

Lorsque la valeur de *p* calculée à l'étape 3 est intermédiaire entre deux valeurs de référence de la grille, la valeur applicable de chacune des composantes *x*, *y* et *z* est déterminée par **interpolation linéaire** entre les deux points de référence encadrant *p*.

Formellement, soit *p₁* et *p₂* les deux valeurs de référence encadrant *p* (avec *p₁ < p < p₂*), et soit *v₁* et *v₂* les valeurs de la composante considérée correspondant respectivement à *p₁* et à *p₂*. La valeur interpolée *v* est donnée par :

> **v = v₁ + (v₂ − v₁) × (p − p₁) / (p₂ − p₁)**

Si *p* est égal à la valeur plancher (5 %) ou à la valeur plafond (40 %), la valeur retenue est celle figurant en regard de cette borne.

### 6.3 — Composition finale du coefficient

Le Concessionnaire choisit, pour chaque Fonctionnalité indépendamment des autres, d'activer ou non l'option forfaitaire et l'option cessation de bonne foi. Le coefficient final est la somme des composantes effectivement retenues :

> **Coefficient = *x* + *y* (si option forfaitaire activée) + *z* (si option cessation de bonne foi activée)**

## 7. Formule du pourcentage additionnel

À défaut d'activation de l'option forfaitaire, le pourcentage additionnel appliqué au Chiffre d'affaires pour le remboursement d'une Fonctionnalité est déterminé par la formule suivante :

> **Pourcentage additionnel = Coût devisé HT (en euros) / 2 000**

Le résultat est exprimé en pourcentage du Chiffre d'affaires, soit un demi-point de pourcentage par tranche de mille euros hors taxes du coût devisé. À titre d'illustration : une Fonctionnalité devisée à 4 000 € HT donne un pourcentage additionnel de 2 % ; une Fonctionnalité devisée à 10 000 € HT donne un pourcentage additionnel de 5 %.

Lorsque l'option forfaitaire est activée pour une Fonctionnalité, le pourcentage additionnel applicable est, par exception à la formule ci-dessus, fixé forfaitairement à **un pour cent (1 %)** du Chiffre d'affaires, indépendamment du coût devisé de la Fonctionnalité.

## 8. Inclusion d'office de l'option cessation de bonne foi pour les petites fonctionnalités

Pour toute Fonctionnalité dont le coût devisé est strictement inférieur à **mille euros hors taxes (1 000 € HT)**, l'option cessation de bonne foi est incluse d'office, sans application de la composante *z* supplémentaire au coefficient. Le coefficient est alors calculé sur la seule base de *x* (et, le cas échéant, de *y* si l'option forfaitaire a été retenue). Cette inclusion d'office reflète le constat que, sur les Fonctionnalités de faible montant, le coût et l'aléa d'un recouvrement éventuel du solde en cas de cessation sont disproportionnés par rapport à l'enjeu financier.

## 9. Procédure contradictoire de détermination

### 9.1 — Constat contradictoire à la date du devis

À chaque commande de Fonctionnalité, les Parties procèdent à un constat contradictoire écrit des quatre indicateurs de traction, daté du jour du devis. Ce constat est annexé au devis et signé par les deux Parties. Il énonce, pour chaque indicateur : la valeur observée, le sous-score correspondant, la source des données retenues (export *Stripe*, factures B2B émises, extraction de la base utilisateurs, historique commercial).

Sur la base de ce constat, le coefficient et le pourcentage additionnel applicables à la Fonctionnalité commandée sont calculés et inscrits au devis signé par les Parties.

### 9.2 — Arbitrage en cas de désaccord

En cas de désaccord entre les Parties sur une ou plusieurs des valeurs observées des indicateurs, les Parties mandatent d'un commun accord un expert-comptable tiers indépendant, dont la mission est de constater les valeurs en litige à partir des pièces comptables et techniques qui lui sont remises. L'avis de l'expert-comptable s'impose aux Parties pour le calcul du coefficient de la Fonctionnalité concernée.

Les honoraires et frais de l'expert-comptable sont partagés à parts égales entre les Parties, sauf si le constat de l'expert démontre qu'une des Parties avait sciemment avancé des valeurs erronées, auquel cas les frais sont à sa charge exclusive.

### 9.3 — Rétroactivité nulle

Le coefficient et le pourcentage additionnel applicables à une Fonctionnalité sont figés à la date d'acceptation du devis de ladite Fonctionnalité. Ils ne peuvent être ni révisés ni recalculés ultérieurement, quelle que soit l'évolution des indicateurs de traction après la commande. Les Fonctionnalités déjà en cours de remboursement conservent intégralement leurs paramètres initiaux.

## 10. Exemples chiffrés

### 10.1 — Situation au jour de la signature (démarrage lent)

Indicateurs observés au jour de la signature, à titre illustratif :

- Chiffre d'affaires annualisé : environ 200 € HT.
- Croissance mensuelle : environ 5 % (prudemment estimée à ce niveau en l'absence de données statistiquement significatives).
- Utilisateurs actifs : 6.
- Ancienneté : 7 mois.

Sous-scores correspondants : *scoreCA* = 0 ; *scoreCroissance* = 20 ; *scoreClients* = 0 ; *scoreAncienneté* = 40.

Score global : *T* = 0,40 × 0 + 0,30 × 20 + 0,20 × 0 + 0,10 × 40 = **10**.

Probabilité d'échec : 0,50 − 0,10 × 0,45 = 0,455, plafonnée à **40 %**.

Coefficient de base *x* = 1,55 (valeur de référence à *p* = 40 %).

Pour une Fonctionnalité devisée à 5 000 € HT avec l'option cessation de bonne foi activée seule : coefficient = 1,55 + 0,30 = **1,85**. Plafond de remboursement = 5 000 × 1,85 = **9 250 € HT**. Pourcentage additionnel = 5 000 / 2 000 = **2,5 %**.

### 10.2 — Traction légère, dix-huit mois plus tard

Indicateurs projetés à titre illustratif :

- Chiffre d'affaires annualisé : 4 000 € HT.
- Croissance mensuelle : 10 %.
- Utilisateurs actifs : 200.
- Ancienneté : 19 mois.

Sous-scores : *scoreCA* = 20 ; *scoreCroissance* = 50 ; *scoreClients* = 60 ; *scoreAncienneté* = 60.

Score global : *T* = 0,40 × 20 + 0,30 × 50 + 0,20 × 60 + 0,10 × 60 = 8 + 15 + 12 + 6 = **41**.

Probabilité d'échec : 0,50 − 0,41 × 0,45 = 0,316, soit **31,6 %**. Par interpolation entre *p* = 25 % et *p* = 40 %, on obtient *x* ≈ 1,47.

Pour une Fonctionnalité devisée à 5 000 € HT avec option cessation de bonne foi seule : composante *z* interpolée ≈ 0,24. Coefficient ≈ 1,47 + 0,24 ≈ **1,71**. Plafond ≈ 5 000 × 1,71 = **8 550 € HT**. Pourcentage additionnel = 5 000 / 2 000 = **2,5 %**.

### 10.3 — Projet mature, trente-six mois plus tard

Indicateurs projetés à titre illustratif :

- Chiffre d'affaires annualisé : 50 000 € HT.
- Croissance mensuelle : 8 %.
- Utilisateurs actifs : 2 500.
- Ancienneté : 43 mois.

Sous-scores : *scoreCA* = 80 ; *scoreCroissance* = 50 ; *scoreClients* = 80 ; *scoreAncienneté* = 100.

Score global : *T* = 0,40 × 80 + 0,30 × 50 + 0,20 × 80 + 0,10 × 100 = 32 + 15 + 16 + 10 = **73**.

Probabilité d'échec : 0,50 − 0,73 × 0,45 = 0,171, soit **17,1 %**. Par interpolation entre *p* = 15 % et *p* = 25 %, on obtient *x* ≈ 1,32.

Pour une Fonctionnalité devisée à 10 000 € HT avec les deux options activées : composantes *y* ≈ 0,16 et *z* ≈ 0,16. Coefficient ≈ 1,32 + 0,16 + 0,16 ≈ **1,64**. Plafond ≈ 10 000 × 1,64 = **16 400 € HT**. Pourcentage additionnel forfaitaire = 1 %.

## 11. Stabilité des paramètres

Les valeurs numériques retenues au présent contrat (pondérations, seuils des sous-scores, bornes de la probabilité, grilles des composantes *x*, *y* et *z*, formule du pourcentage additionnel, seuil d'inclusion d'office de la cessation de bonne foi) sont **figées** et ne peuvent être modifiées que par avenant écrit signé des deux Parties. Toute modification ultérieure ne s'applique qu'aux Fonctionnalités commandées postérieurement à la signature de l'avenant.
