# Opportunités Business — data.gouv.fr x MCP

> Analyse des services monétisables en exploitant les datasets de data.gouv.fr via le MCP datagouv.
> Sources croisées = avantage compétitif. Données publiques = coût d'acquisition quasi nul.

---

## Stack technique

```
data.gouv.fr MCP  →  Claude / LLM  →  Produit (SaaS, API, App)
```

Outils MCP disponibles :
- `search_datasets` / `get_dataset_info` / `query_resource_data`
- `search_dataservices` / `get_dataservice_openapi_spec`
- API SIRENE, DVF, BODACC, Marchés publics, Qualité eau, etc.

---

## 1. Immobilier — Score de quartier en temps réel

**Dataset clé** : DVF (Demandes de Valeurs Foncières) + Cadastre + Permis de construire + Accidents de la route

**Produit** : SaaS B2C ou widget B2B pour agences immobilières
- Prix au m² par rue, pas juste par ville
- Évolution sur 5 ans transaction par transaction
- Croisement : accidents nearby, projets de construction (permis), qualité de l'air, commerces

**Monétisation** :
- Abonnement particulier 9€/mois (acheteur qui cherche)
- Licence agence 99€/mois (widget embeddable)
- Lead gen : mise en relation agent / acheteur ciblé

**Pourquoi sous-estimé** : DVF est accessible à tous mais brut. La valeur est dans la mise en forme + le croisement avec le vécu du quartier.

---

## 2. Vérification Sous-traitants & Fournisseurs

**Dataset clé** : SIRENE + BODACC + Bilans INPI + Marchés publics (DECP)

**Produit** : API / SaaS B2B "Due diligence automatisé"
- Santé financière : capital, date création, procédures collectives (BODACC)
- Activité réelle : SIRET actif ou en cessation ?
- Historique marchés publics remportés (crédibilité)
- Alerte en temps réel si un fournisseur dépose le bilan

**Monétisation** :
- 0,50€ à 2€ par vérification (pay-per-use)
- Abonnement PME 49€/mois (10 vérifications/mois)
- Intégration ERP / comptabilité via API : 299€/mois

**Marché cible** : Directions achats, comptables, DAF de PME

---

## 3. Marchés Publics — Intelligence Commerciale

**Dataset clé** : DECP (Données Essentielles de la Commande Publique) + SIRENE

**Produit** : Veille marché public + détection d'opportunités

- Alertes automatiques sur les AO correspondant au profil d'une entreprise
- Analyse des titulaires habituels (qui gagne quoi, dans quelles collectivités)
- Score de probabilité de succès selon historique et concurrence
- Dépouillement automatique des CCAP / CCTP (si documents joints)

**Monétisation** :
- SaaS 79–199€/mois selon taille entreprise
- Module "prospection collectivités" : cartographie des décideurs + contacts publics
- Consulting + setup : 500€ one-shot

**Pourquoi sous-estimé** : La plupart des outils se limitent aux alertes. L'analyse prédictive + profil de concurrents est un vrai différenciant.

---

## 4. Points d'Eau & Qualité — App Communautaire Sponsorisée

**Dataset clé** : Réseau hydrants (points d'eau défense incendie) + Qualité eau potable (contrôles sanitaires) + Résultats analyses ARS

**Produit** : App mobile "MonEau"
- Carte des points d'eau publics en France (fontaines, bornes, hydrants accessibles)
- Qualité de l'eau par commune (nitrates, pesticides, bactériologie) en temps réel
- Score communautaire : signalement accessibilité, état du point d'eau, photo
- Mode "randonnée" : sources et fontaines potables sur le parcours

**Monétisation** :
- Pub géolocalisée (sponsors : filtres Brita, marques boisson, outdoor gear)
- Freemium : fonctions hors-ligne 2,99€/mois
- B2B : API pour communes qui veulent afficher la qualité de leur eau sur leur site
- Données agrégées revendues à des assureurs / collectivités

**Pourquoi sous-estimé** : Sujet banal en apparence mais forte résonance santé + écologie. Potentiel viral sur les randonneurs, parents, sportifs.

---

## 5. Permis de Construire — Lead Gen Automatisé

**Dataset clé** : Sitadel (base des permis de construire) + SIRENE + DVF

**Produit** : Plateforme de leads pour artisans, architectes, promoteurs

- Détection en temps réel des permis déposés dans une zone
- Profilage du pétitionnaire (particulier vs promoteur)
- Surface, type de travaux, budget estimé (croisement DVF + ratio coûts)
- Contact automatisé ou alerte push à l'artisan ciblé

**Monétisation** :
- Lead vendu à l'unité : 5–25€ selon surface estimée
- Abonnement artisan 39€/mois (zone + corps de métier)
- Partenariat avec plateformes comme Houzz, MeilleursPro, Hellocasa

**Marché cible** : Plombiers, électriciens, menuisiers, paysagistes, architectes d'intérieur

---

## 6. Accidents de la Route — Scoring Assurance & Mobilité

**Dataset clé** : Fichier BAAC (Bulletins d'Analyse des Accidents Corporels) + données météo

**Produit A** : API de score de dangerosité pour GPS / applications mobilité
- Score par tronçon de route, croisé météo + heure
- Intégré dans une app de covoiturage, GPS piéton, livraison à vélo

**Produit B** : Outil pour assureurs / flottes
- Zones à risque élevé pour les conducteurs de flotte
- Rapport "exposition au risque" par commune pour une mutuelle

**Monétisation** :
- API B2B : 0,01€/requête ou 299€/mois forfait
- Rapport PDF à la demande pour courtiers : 29€/rapport
- Licensing données enrichies à des assureurs

---

## 7. Foncier Agricole — Intelligence pour Investisseurs & Coopératives

**Dataset clé** : RPG (Registre Parcellaire Graphique) + DVF foncier + SAFER transactions + données météo DRIAS

**Produit** : Analyse foncière agricole
- Prix à l'hectare par commune, évolution, liquidité
- Culture déclarée par parcelle (céréales, vigne, prairie)
- Indice de vulnérabilité climatique (sécheresse, inondation) par zone
- Détection de friches disponibles

**Monétisation** :
- Rapport à la demande : 49–199€ selon périmètre
- Abonnement gestionnaire foncier : 299€/mois
- B2B coopératives agricoles / SAFER / family offices agricoles

---

## 8. Santé — Désertification Médicale & Accès aux Soins

**Dataset clé** : Annuaire Santé (RPPS) + Zones sous-dotées (DREES) + INSEE population

**Produit A** : Carte de chaleur de l'accès aux soins pour collectivités
- Distance au médecin, délai estimé d'obtention RDV, densité par spécialité
- Rapport automatisé pour Conseil Départemental ou ARS

**Produit B** : App grand public "Mon accès aux soins"
- Trouver le généraliste le + proche qui accepte de nouveaux patients
- Alertes si un cabinet ouvre dans sa commune
- Score de désert médical pour aider les choix de relocation

**Monétisation** :
- Rapport collectivité : 500–2000€
- App freemium + premium 3,99€/mois
- Partenariat Doctolib / Maiia pour l'enrichissement des données

---

## 9. Énergie & DPE — Moteur de Rénovation Énergétique

**Dataset clé** : Base DPE (Diagnostic de Performance Énergétique) ADEME + Permis de construire + DVF + MaPrimeRénov données

**Produit** : Outil "Rénov Score"
- Carte des passoires thermiques par commune / immeuble
- Estimation du gain financier après rénovation (APL, MaPrimeRénov, économie facture)
- Mise en relation avec artisans RGE du secteur
- Priorisation des immeubles pour bailleurs sociaux

**Monétisation** :
- B2C : rapport personnalisé 19€ ou abonnement copropriété 39€/mois
- B2B : syndics de copropriété, bailleurs sociaux, promoteurs (299–999€/mois)
- Commission sur mise en relation artisans RGE (3–5%)

**Pourquoi puissant** : Obligations DPE 2025/2028 créent une demande massive et urgente.

---

## 10. Entreprises en Difficulté — Rachat & Opportunités

**Dataset clé** : BODACC (procédures collectives) + SIRENE + INPI bilans

**Produit** : Alertes et veille pour investisseurs / repreneurs d'entreprises
- Détection des RJ (redressements judiciaires) et liquidations en cours
- Fiche entreprise enrichie : secteur, CA estimé, employés, actifs
- Zone géographique + secteur d'activité ciblables
- Lien vers tribunal de commerce pour procédure

**Monétisation** :
- Abonnement repreneur individuel : 29€/mois
- Forfait cabinet de reprise / M&A : 199€/mois
- Alertes sectorielles temps réel : premium 79€/mois

---

## 11. Urbanisme & Risques — Due Diligence Immobilière

**Dataset clé** : Géorisques (BRGM) + PLU (Géoportail Urbanisme) + PPRI (inondations) + Installations classées ICPE

**Produit** : "DiagUrba" — rapport de risques en 30 secondes via adresse
- Risque inondation, mouvement de terrain, retrait-gonflement argile
- Zonage PLU (constructibilité, hauteur max, COS)
- Proximité ICPE (usine, dépôt carburant, site SEVESO)
- Servitudes aéronautiques, réseaux enterrés

**Monétisation** :
- Rapport unitaire grand public : 9,90€
- Abonnement notaires / agents : 99€/mois (illimité)
- API pour plateformes immobilières (SeLoger, Leboncoin) : 0,05€/appel

---

## 12. Tourisme — Score de Destination Personnalisé

**Dataset clé** : Base Sirtaqui (hébergements, restaurants) + Qualité baignade (eaux de baignade) + Accessibilité handicap + Météo historique

**Produit** : Moteur de recommandation touristique "honnête"
- Qualité de l'eau de baignade par plage et par saison
- Accessibilité réelle (PMR, poussettes) par site touristique
- Fréquentation estimée (croisement données GPS open)
- Météo historique : meilleure semaine pour aller à X

**Monétisation** :
- Affiliation hébergements (Booking, Airbnb)
- App premium 4,99€ (mode hors ligne + alertes)
- API pour TO / agences de voyage : 199€/mois

---

## 13. Collectivités — Dashboard de Pilotage Open Data

**Dataset clé** : Tous datasets INSEE + données locales

**Produit** : SaaS "DataMairie" pour petites communes (< 5 000 hab.)
- Tableau de bord automatisé : population, chômage, niveau de vie, logements vacants
- Alertes sur indicateurs qui se dégradent
- Génération automatique de rapports pour Conseil Municipal
- Comparaison avec communes similaires

**Monétisation** :
- SaaS 49–99€/mois par commune
- Marché : 35 000 communes en France, majorité sans outil de pilotage
- Partenariat AMF (Association des Maires de France)

---

## 14. Formation & Éducation — Carte des Lycées et Réussite

**Dataset clé** : Base Etablissements (DEPP) + Résultats Bac par établissement + Données socio-économiques INSEE

**Produit** : "ChoixLycée" — moteur d'orientation avec données réelles
- Taux de réussite et de mention par lycée, par filière
- Profil socio-économique des élèves (indice de position sociale)
- Distance / transport depuis une adresse
- Classement ajusté (valeur ajoutée de l'établissement)

**Monétisation** :
- Freemium : fonctions basiques gratuites, rapport complet 4,99€
- Partenariat Parcoursup / plateformes d'orientation
- B2B : lycées privés pour benchmarking (99€/mois)

---

## 15. Logement Vacant — Détection pour Investisseurs & Mairies

**Dataset clé** : Fichiers LOVAC (logements vacants) + DVF + Cadastre + DPE

**Produit** : Outil de détection et ciblage de logements vacants
- Cartographie des logements vacants par commune (taxe sur logements vacants)
- Propriétaires identifiables (données cadastre croisées LOVAC)
- Potentiel de réhabilitation estimé (surface, DPE, prix marché)
- Outil pour mairies : contacter les propriétaires et proposer des dispositifs

**Monétisation** :
- SaaS collectivités : 199€/mois
- Outil investisseur : 29€/mois (identifier des opportunités sous-évaluées)
- Partenariat agences spécialisées réhabilitation

---

## Tableau de Synthèse

| # | Service | Cible | Ticket moyen | Complexité | Potentiel |
|---|---------|-------|-------------|-----------|-----------|
| 1 | Score quartier immobilier | B2C / Agences | 9–99€/mois | Moyen | ★★★★☆ |
| 2 | Due diligence fournisseurs | PME / DAF | 49–299€/mois | Faible | ★★★★★ |
| 3 | Intel marchés publics | TPE / PME | 79–199€/mois | Moyen | ★★★★☆ |
| 4 | App eau & hydrants | B2C / Communes | Pub + 3€/mois | Faible | ★★★☆☆ |
| 5 | Lead gen permis construire | Artisans | 5–25€/lead | Faible | ★★★★★ |
| 6 | Scoring accidents route | Assureurs / Flotte | 0,01€/appel | Moyen | ★★★★☆ |
| 7 | Intel foncier agricole | Investisseurs | 49–299€ | Élevé | ★★★☆☆ |
| 8 | Accès aux soins | Collectivités | 500–2000€ | Moyen | ★★★★☆ |
| 9 | DPE & rénovation | Propriétaires / Bailleurs | 19–999€/mois | Moyen | ★★★★★ |
| 10 | Entreprises en difficulté | Repreneurs / M&A | 29–199€/mois | Faible | ★★★★☆ |
| 11 | DiagUrba risques | Notaires / Particuliers | 9,90€/rapport | Faible | ★★★★★ |
| 12 | Tourisme honnête | B2C / TO | Affiliation + 5€/mois | Moyen | ★★★☆☆ |
| 13 | Dashboard communes | Mairies | 49–99€/mois | Moyen | ★★★★☆ |
| 14 | ChoixLycée | Familles | 4,99€/rapport | Faible | ★★★☆☆ |
| 15 | Logements vacants | Mairies / Investisseurs | 29–199€/mois | Moyen | ★★★★☆ |

---

## Les 3 Quick Wins (Time to Market < 3 mois)

### 🥇 Lead Gen Permis de Construire (n°5)
- Données quasi temps réel, marché artisans non servi, modèle pay-per-lead éprouvé
- Stack : MCP datagouv + webhook Sitadel + notif SMS/email artisan

### 🥈 Due Diligence Fournisseurs (n°2)
- SIRENE + BODACC = combo puissant, besoin réel des PME, pas besoin d'interface complexe
- Stack : MCP datagouv + API SIRENE + Stripe + Notion-like frontend

### 🥉 DiagUrba Risques (n°11)
- Une adresse → un PDF en 10 secondes, prix d'appel bas, volume potentiel énorme
- Stack : MCP datagouv + Géorisques API + PDF generator + Stripe

---

## Architecture Technique Recommandée

```
[Frontend / App]
      ↓
[API Gateway (FastAPI / Next.js)]
      ↓
[Claude + datagouv MCP]  ←→  [data.gouv.fr datasets]
      ↓                          (DVF, SIRENE, BODACC,
[Stripe / PayPal]                 Marchés publics, DPE...)
      ↓
[Rapport PDF / Dashboard / Webhook]
```

**Coût infrastructure estimé** : 50–200€/mois pour les premiers 1000 clients (VPS + MCP hosted gratuit)
