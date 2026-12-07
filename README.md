---
title: "General Data Protection Regulation (RGPD) - Module 1"
description: "Découvre les notions clés du RGPD (donnée personnelle, traitement, organismes concernés) et valide le module 1 du MOOC de la CNIL."
show_toc: true
---

Le RGPD (Règlement Général sur la Protection des Données, GDPR en anglais) est un règlement européen en vigueur depuis 2018. Il constitue un cadre juridique et éthique fondamental. En tant que professionnel dans le domaine de la Data, vous **devez** en maîtriser les principes et implications.

Chaque entreprise doit désigner un DPO (Délégué à la Protection des Données, une notion que vous découvrirez dans cette ressource). Ce rôle est généralement confié à une personne du service juridique ou RH, et ne relèvera pas directement de vos responsabilités. Une gestion ou une protection inappropriée des données engage la responsabilité de l'entreprise. Vous avez donc l'obligation, si vous constatez une anomalie, d'en informer le DPO.

**Sincèrement, cette ressource n'est pas la plus passionnante. Ces notions juridiques nous enthousiasment rarement. Néanmoins, nous pouvons être fiers en Europe de disposer d'un cadre juridique global pour le traitement des données personnelles. Et comment pourrait-on légitimement se présenter comme Data Analyst, BI analyst ou Data addict sans connaître le RGPD ?**

![](images/rgpd-banniere.jpg)

Vous avez certainement entendu parler du RGPD ! Mais vous devez aller au-delà de la simple connaissance : vous devez comprendre et appliquer le RGPD.

Heureusement, la CNIL a développé un MOOC gratuit pour faciliter cette compréhension.

Commençons par répondre à quelques questions essentielles à ce sujet.

## Objectifs

- Comprendre l'utilité du MOOC sur le RGPD
- Apprendre à mettre en œuvre le RGPD
- Réussir le MOOC de la CNIL

## Qu'est-ce que le RGPD ?

![](images/rgpd-resume.png)

> Le RGPD encadre le traitement des données personnelles sur le territoire de l'Union européenne.  
> Le contexte juridique s'adapte pour suivre l'évolution des technologies et de nos sociétés (utilisation accrue du numérique, développement du commerce en ligne...).  
> Cette nouvelle réglementation européenne s'inscrit dans la continuité de la loi française de 1978 sur la protection des données et renforce le contrôle des citoyens sur l'utilisation qui peut être faite des données les concernant.  
> Elle harmonise les règles en Europe en offrant un cadre juridique unique aux professionnels. Elle permet de développer leurs activités numériques au sein de l'UE en s'appuyant sur la confiance des utilisateurs.  
> [RGPD : de quoi s'agit-il ?](https://www.cnil.fr/fr/rgpd-de-quoi-parle-t-on)

**RGPD : de quoi parlons-nous ?**

[https://www.cnil.fr/fr/rgpd-de-quoi-parle-t-on](https://www.cnil.fr/fr/rgpd-de-quoi-parle-t-on)
{:.alert-info}

## Qu'est-ce qu'une donnée personnelle ?

![](images/donnees-personnelles.jpg)

Une **"donnée à caractère personnel"** est "toute information se rapportant à une personne physique identifiée ou identifiable".

Une personne peut être identifiée :

- **directement** (exemple : nom, prénom)
- ou **indirectement** (exemple : par un identifiant (n° client), un numéro (de téléphone), une donnée biométrique, plusieurs éléments spécifiques propres à son identité physique, physiologique, génétique, psychique, économique, culturelle ou sociale, mais aussi la voix ou l'image).

L'identification d'une personne physique peut être réalisée :

- **à partir d'une seule donnée** (exemple : numéro de sécurité sociale, ADN)
- **à partir du croisement d'un ensemble de données** (exemple : une femme résidant à telle adresse, née tel jour, abonnée à tel magazine et militante dans telle association)

**Exemple :** Une base de données marketing contenant des informations précises sur la localisation, l'âge, les préférences et le comportement d'achat des consommateurs, même si leur nom n'est pas enregistré, est considérée comme un traitement de données à caractère personnel, dans la mesure où il est possible de remonter jusqu'à une personne physique particulière grâce à ces [informations](https://www.cnil.fr/fr/rgpd-de-quoi-parle-t-on).

## Qu'est-ce qu'un traitement de données à caractère personnel ?

Un "traitement de données à caractère personnel" est une opération, ou un ensemble d'opérations, portant sur des données à caractère personnel, quel que soit le procédé utilisé (collecte, enregistrement, organisation, conservation, adaptation, modification, extraction, consultation, utilisation, transmission, diffusion ou toute autre forme de mise à disposition, rapprochement).

**Exemple :** Gestion d'un fichier clients, collecte de coordonnées de prospects via un questionnaire, mise à jour d'un fichier fournisseurs, etc.

En revanche, un fichier contenant uniquement des informations sur une société (par exemple, la société "Société A" avec son adresse postale, son numéro de téléphone standard et une adresse email générique "[companyA@email.fr](mailto:companyA@email.fr)") n'est pas considéré comme un traitement de données à caractère personnel.

Un traitement de données à caractère personnel n'est pas nécessairement informatisé : les fichiers papier sont également concernés et doivent être protégés dans les mêmes conditions.
{:.alert-warning}

Un traitement de données doit avoir **une finalité**, c'est-à-dire que vous ne pouvez pas collecter ou traiter des données à caractère personnel au cas où elles vous seraient utiles un jour. Chaque traitement de données doit avoir une finalité définie, qui doit être légale et légitime au regard de votre activité professionnelle.

Exemple : Vous collectez diverses informations auprès de vos clients lors d'une livraison, de l'émission d'une facture ou de la proposition d'une carte de fidélité. Toutes ces opérations constituent votre traitement de données personnelles destiné à la gestion de votre clientèle.

## Qui est concerné par le RGPD ?

**Toute organisation, quelle que soit sa taille, son pays d'implantation et son activité, peut être concernée.**

En effet, le RGPD s'applique à toute organisation, publique ou privée, **qui traite des données personnelles pour son compte ou non, dès lors qu'elle est établie sur le territoire de l'Union européenne** ou que son activité cible **directement des résidents européens**.

Par exemple, une entreprise établie en France qui exporte tous ses produits au Maroc pour ses clients du Moyen-Orient est soumise au RGPD.

De même, une entreprise basée en Chine proposant un site e-commerce en français avec livraison en France doit respecter le RGPD.

Le RGPD **concerne également les sous-traitants** qui traitent des données personnelles pour le compte d'autres organisations.

Ainsi, si vous traitez ou collectez des données pour le compte d'une autre entité (entreprise, collectivité, association), vous avez des obligations spécifiques pour garantir la protection des [données qui vous sont confiées](https://www.cnil.fr/fr/rgpd-de-quoi-parle-t-on).

## Que contient le MOOC RGPD ?

![](images/mooc-rgpd-cnil.png)

> Ce MOOC gratuit a été élaboré par les juristes et experts de la CNIL. Il comprend des vidéos, des textes, des illustrations et des cas pratiques, ainsi que des quiz et des évaluations.  
> Le MOOC est structuré en 5 modules d'une durée moyenne totale de 5h.  
> Après avoir créé son compte, l'utilisateur progresse à son rythme. Un certificat de suivi sera délivré à tout participant ayant consulté l'ensemble du contenu et ayant répondu correctement à 80% des questions par module.

- **Module 1 : Le RGPD et ses concepts clés**
- **Module 2 : Les principes de la protection des données**
- **Module 3 : Les responsabilités des acteurs**
- **Module 4 : Le DPO et les outils de mise en conformité**
- **Module 5 : Les collectivités territoriales**

**La CNIL lance sa formation en ligne sur le RGPD ouverte à tous**

[https://cnil.fr/fr/comprendre-le-rgpd/le-mooc-de-la-cnil-est-de-retour-dans-une-nouvelle-version-enrichie](https://cnil.fr/fr/comprendre-le-rgpd/le-mooc-de-la-cnil-est-de-retour-dans-une-nouvelle-version-enrichie)
{:.alert-info}

## Challenge

![](images/challenge.gif)

Dans cette série de défis, vous devez suivre le MOOC et le réussir. **Pour ce premier défi, vous devez valider le Module 1 : Le RGPD et ses concepts clés.**

Les notions sont juridiques mais accessibles et bien expliquées. Chacun des 5 modules dure entre 60 et 90 minutes. Les 4 autres modules seront abordés par la suite.

Pour commencer, inscrivez-vous sur : [Inscription MOOC RGPD](https://atelier-rgpd.cnil.fr/) (l'inscription est accessible via "Connexion" en haut à droite)

Nous comptons sur vous pour devenir un digne représentant du RGPD dans votre future entreprise. Les données ont une valeur, et nous devons comprendre leur cadre juridique et éthique.
