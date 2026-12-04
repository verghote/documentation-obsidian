## 1. Présentation générale

L'**AIPD** (_Analyse d'Impact Relative à la Protection des Données_), également appelée **PIA** (_Privacy Impact Assessment_), est un outil prévu par l'**article 35 du RGPD** (Règlement Général sur la Protection des Données). Il s'agit d'une démarche préventive visant à identifier, évaluer et minimiser les risques liés à la protection des données personnelles au sein d'un projet, d'une application ou d'un traitement informatique.

Elle est requise dès lors qu'un traitement est susceptible d'engendrer un **risque élevé pour les droits et libertés des personnes concernées** (atteinte à la vie privée, discrimination, usurpation d'identité, préjudice financier ou physique).

> **Principe fondamental (**_**Privacy by Design**_**) :** L'AIPD doit être menée **avant** la mise en œuvre du traitement. Elle permet de conclure que le projet peut être déployé en conformité avec le RGPD, sous réserve de l'application effective des mesures de sécurité identifiées.

### Les 3 objectifs clés d'une AIPD

1. **Identifier et évaluer les risques :** Analyser les scénarios redoutés (accès illégitime, modification non désirée, disparition de données) et mesurer leur gravité ainsi que leur vraisemblance pour les personnes concernées.
    
2. **Minimiser les risques :** Définir et mettre en œuvre des mesures techniques et organisationnelles proportionnées pour ramener les risques à un niveau acceptable.
    
3. **Démontrer la conformité (**_**Accountability**_**) :** Prouver aux autorités de contrôle (comme la CNIL) et aux utilisateurs que le traitement respecte les principes fondamentaux du RGPD.
    

### Quand une AIPD est-elle obligatoire ?

Selon le RGPD et les lignes directrices du Comité Européen de la Protection des Données (CEPD), une AIPD est systématiquement obligatoire dans les situations suivantes :

- **Traitement de données sensibles à grande échelle :** Données de santé, données biométriques, génétiques, opinions politiques, convictions religieuses, orientation sexuelle ou données relatives aux condamnations pénales (ex. : dossier médical partagé, application de suivi de santé).
    
- **Surveillance systématique à grande échelle de zones accessibles au public :** Vidéosurveillance intelligente dans un centre commercial, une gare ou l'espace public.
    
- **Évaluation systématique et approfondie d'aspects personnels (profilage) :** Scoring bancaire ou assurantiel, analyse comportementale automatisée produisant des effets juridiques ou significatifs.
    
- **Utilisation de technologies innovantes :** Intelligence artificielle (IA), reconnaissance faciale, objets connectés (IoT) collectant des données personnelles sensibles.
    
- **Exigence explicite de l'autorité de contrôle :** Traitements inscrits sur la liste noire publiée par la CNIL (ex. : dispositifs d'alerte professionnelle, entrepôts de données de santé).
    

> **Règle pratique des 9 critères (CEPD) :** En dehors de ces cas explicites, la CNIL recommande de réaliser une AIPD dès qu'un traitement remplit au moins **deux des neuf critères** définis au niveau européen (données sensibles, personnes vulnérables, grande échelle, croisement de données, surveillance, technologies innovantes, etc.).

### Contenu minimal obligatoire et gouvernance

Conformément à l'article 35.7 du RGPD, une AIPD doit comporter au minimum quatre éléments :

1. **Une description systématique** des opérations de traitement envisagées, des finalités poursuivies et, le cas échéant, de l'intérêt légitime poursuivi par le responsable de traitement.
    
2. **Une évaluation de la nécessité et de la proportionnalité** des opérations au regard des finalités (minimisation des données, durées de conservation, respect des droits des personnes).
    
3. **Une évaluation des risques** pour les droits et libertés des personnes concernées (analyse de la gravité et de la vraisemblance).
    
4. **Les mesures envisagées** pour faire face aux risques (garanties, mesures de sécurité techniques et organisationnelles) et démontrer la conformité.
    

#### Cycle de vie et validation

- **Validation formelle :** L'AIPD doit être soumise à l'avis du **DPO** (_Délégué à la Protection des Données_), puis **validée et signée par la direction** (responsable de traitement) avant le lancement du projet.
    
- **Conservation et révision :** Elle doit être documentée, conservée comme preuve de conformité et **révisée régulièrement** (notamment en cas d'évolution technique, de changement de sous-traitant ou d'apparition d'une nouvelle menace).
    
- **Outil recommandé :** La CNIL met gratuitement à disposition le logiciel open source [**PIA**](https://www.cnil.fr/fr/outil-pia-telechargez-et-installez-le-logiciel-de-la-cnil "null") pour guider les organisations pas à pas dans la réalisation de leurs analyses.
    

### Les 6 étapes de la méthodologie PIA (CNIL)

```
[1. Contexte & Description] ──> [2. Principes fondamentaux] ──> [3. Évaluation des risques]
                                                                            │
[6. Consultation CNIL] <── [5. Documentation & Validation] <── [4. Mesures de protection]
   (si risque résiduel élevé)
```

1. **Description du traitement :** Délimiter le périmètre, les objectifs, les données collectées, les flux et les acteurs impliqués (responsable de traitement, sous-traitants).
    
2. **Évaluation de la nécessité et de la proportionnalité :** Vérifier la base légale, la minimisation des données, les durées de conservation et les modalités d'exercice des droits.
    
3. **Identification et évaluation des risques :** Estimer l'impact (gravité) et la probabilité (vraisemblance) de chaque scénario de menace.
    
4. **Proposition de mesures de protection :** Sélectionner les contrôles techniques (chiffrement, contrôle d'accès) et organisationnels (chartes, audits) pour réduire les risques.
    
5. **Documentation et validation :** Formaliser le rapport, recueillir l'avis du DPO et la signature de la direction.
    
6. **Consultation préalable de l'autorité de contrôle :** Si, malgré toutes les mesures prévues, le **risque résiduel demeure élevé**, le responsable de traitement doit obligatoirement consulter la **CNIL** avant de démarrer le traitement.
    

## 2. Étude de cas : Application mobile de suivi de santé (_HealthTrack_)

### Contexte du projet

L'entreprise _HealthTrack_ développe une application mobile permettant aux utilisateurs de suivre quotidiennement leur état de santé (rythme cardiaque, glycémie, pression artérielle, activité physique et régime alimentaire). L'application analyse ces données afin de fournir des conseils de santé personnalisés.

> **Justification de l'AIPD :** Ce traitement porte sur des **données de santé** (données sensibles au sens de l'article 9 du RGPD) collectées à **grande échelle** auprès de particuliers, incluant une forme de **profilage** pour générer des recommandations. L'AIPD est donc strictement obligatoire.

### Étape 1 : Description du traitement

#### Nature, portée, contexte et finalités

- **Nature :** Collecte, stockage et analyse automatisée de données de santé personnelles via une application mobile connectée à un serveur cloud.
    
- **Portée :** Plusieurs milliers d'utilisateurs répartis dans plusieurs pays européens.
    
- **Contexte :** Utilisation quotidienne par des particuliers dans un cadre personnel et préventif (hors diagnostic médical réglementé).
    
- **Finalités :** Fournir un tableau de bord de suivi de santé et délivrer des recommandations personnalisées de bien-être.
    

#### Catégories de données personnelles collectées

- **Données d'identification :** Nom, prénom, adresse e-mail, âge, sexe.
    
- **Données de santé (sensibles) :** Fréquence cardiaque, taux de glucose, pression artérielle.
    
- **Données liées au mode de vie :** Nombre de pas, séances sportives, habitudes alimentaires.
    
- **Données de localisation :** Traces GPS lors des séances d'activité physique en extérieur.
    

#### Destinataires des données

- Les utilisateurs eux-mêmes (via l'interface de l'application).
    
- Le personnel habilité de _HealthTrack_ (équipes de support technique et d'amélioration produit, sous accord de confidentialité).
    
- Les sous-traitants techniques (hébergeur certifié _Hébergement de Données de Santé - HDS_ et prestataire d'analyse statistique anonymisée).
    

#### Durées de conservation

- **Données de compte :** Conservées jusqu'à la suppression du compte par l'utilisateur (ou après 3 ans d'inactivité).
    
- **Données de santé et d'activité :** Conservées **2 ans** après la dernière utilisation de l'application, puis supprimées ou irréversiblement anonymisées.
    

### Étape 2 : Évaluation de la nécessité et de la proportionnalité

#### Bases légales du traitement

- **Consentement explicite (Art. 9.2.a du RGPD) :** Requis avant toute collecte ou traitement des données de santé et de géolocalisation.
    
- **Exécution du contrat (Art. 6.1.b du RGPD) :** Applicable à la gestion du compte utilisateur et à la fourniture des fonctionnalités de base de l'application.
    

#### Garanties et respect des droits des personnes

- **Recueil du consentement :** Cases à cocher distinctes, non pré-cochées, avec possibilité de retrait à tout moment depuis les paramètres de l'application.
    
- **Minimisation :** La géolocalisation est désactivée par défaut et uniquement activée à la demande lors d'une séance sportive.
    
- **Droit à la portabilité :** Fonction d'exportation de l'historique de santé au format standardisé (JSON / CSV).
    
- **Droit à l'effacement :** Bouton permettant la suppression immédiate et définitive du compte et de l'ensemble des données associées.
    
- **Sécurité dès la conception :** Chiffrement systématique des données en transit (TLS 1.3) et au repos (AES-256).
    

### Étape 3 : Identification et évaluation des risques

|   |   |   |   |   |
|---|---|---|---|---|
|**Scénario de risque**|**Conséquences pour les personnes**|**Probabilité (Vraisemblance)**|**Impact (Gravité)**|**Niveau de risque initial**|
|**1. Accès non autorisé aux données de santé** (fuite de base de données, piratage de compte)|Atteinte grave à l'intimité, chantage, discrimination à l'embauche ou à l'assurance.|Moyenne|Élevé|**Élevé**|
|**2. Utilisation des données à des fins non prévues** (revente à des tiers, démarchage publicitaire ciblé)|Perte de contrôle sur ses données personnelles, sollicitations intrusives.|Faible|Élevé|**Moyen**|
|**3. Perte ou altération des données** (panne serveur, ransomware, erreur de synchronisation)|Perte de l'historique médical, conseils de santé erronés ou inadaptés.|Faible|Élevé|**Moyen**|
|**4. Profilage excessif des utilisateurs** (inférence d'états pathologiques non sollicités)|Anxiété injustifiée de l'utilisateur, atteinte à l'autonomie décisionnelle.|Moyenne|Moyen|**Moyen**|

### Étape 4 : Mesures prévues pour traiter les risques

|                            |                                                                                                                                                                                                                                                                                                                                                                                                                                                           |                               |
| -------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------- |
| **Risque identifié**       | **Mesures techniques et organisationnelles mises en œuvre**                                                                                                                                                                                                                                                                                                                                                                                               | **Niveau de risque résiduel** |
| **Accès non autorisé**     | • Chiffrement fort des données au repos (AES-256) et en transit (TLS 1.3).<br><br>• Hachage sécurisé des mots de passe (`Argon2id` avec sel et poivre).<br><br>• Authentification à deux facteurs (MFA) obligatoire pour les administrateurs et proposée aux utilisateurs.<br>  <br>• Hébergement auprès d'un prestataire certifié **HDS** (Hébergeur de Données de Santé).<br>  <br>• Journalisation et audits réguliers des accès aux bases de données. | **Faible**                    |
| **Utilisation non prévue** | • Charte informatique interne stricte interdisant tout usage commercial des données de santé.<br><br>• Sensibilisation et formation régulière des collaborateurs au RGPD.<br><br>• Cloisonnement des environnements (pseudonymisation des données en environnement de test/développement).                                                                                                                                                                | **Faible**                    |
| **Perte ou altération**    | • Sauvegardes chiffrées quotidiennes et répliquées sur un site distant.<br><br>• Plan de Continuité d'Activité (PCA) et tests de restauration trimestriels.<br><br>• Contrôles d'intégrité automatisés (sommes de contrôle) lors de la synchronisation mobile-serveur.                                                                                                                                                                                    | **Faible**                    |
| **Profilage excessif**     | • Limitation des algorithmes de recommandation aux seuls paramètres validés par un comité médical.<br><br>• Information claire et transparente sur le fonctionnement des algorithmes de conseils.<br><br>• Option permettant à l'utilisateur d'utiliser l'application comme simple carnet de suivi sans profilage automatisé.                                                                                                                             | **Faible**                    |

### Étape 5 : Conclusion et validation

À l'issue de la mise en œuvre de l'ensemble des mesures techniques et organisationnelles détaillées ci-dessus, **tous les risques résiduels sont ramenés à un niveau faible**. Le traitement est jugé conforme au RGPD et ne nécessite pas de consultation préalable de la CNIL au titre de l'article 36.

- **Avis du DPO :** _Favorable sous réserve de la réalisation des tests de restauration des sauvegardes avant la mise en production._
    
- **Décision de la Direction :** _Traitement validé pour déploiement._