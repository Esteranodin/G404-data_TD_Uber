# Synthèse — Uber en Inde en 2024

**Dataset CSV** — 150 000 réservations  
**uniquement sur Delhi-NCR** (PAS national, juste région de la capitale)

⚠️ le CSV permettra de vérifier finement une seule ville-région, pas de valider les tendances nationales.

---

## Constats

### Contexte
- PIB/habitant modeste (~2 711 $ nominal) mais fort volume de population et de trajets courts, dans un pays où les travaux publics (routes, aéroports) emploient plus de 30 millions de personnes — infrastructure en pleine expansion.
- Encadrement de l'information limité (159e/180 pour la liberté de la presse), donc les chiffres officiels d'Uber sont une source majeure faute d'enquêtes indépendantes disponibles.

### Usage en essor mais fragile
- 9,2 milliards de km parcourus en 2024, réservations plus que doublées vs. années précédentes.
- **Uber Auto** (pousse-pousse) devance **Uber Go** — signe d'un marché tiré par la **micro-mobilité bon marché**, pas par la voiture individuelle classique.
- Sur le CSV Delhi-NCR (150k lignes) : **Auto est bien le véhicule le plus réservé** (37 419), suivi de Go Mini (29 806) et Go Sedan (27 141) — cohérent avec le constat national.

### Un taux d'échec de trajet important
Sur le CSV :
| Statut | Volume | Part |
|---|---|---|
| Completed | 93 000 | 62 % |
| Cancelled by Driver | 27 000 | 18 % |
| No Driver Found | 10 500 | 7 % |
| Cancelled by Customer | 10 500 | 7 % |
| Incomplete | 9 000 | 6 % |

**Près de 38 % des réservations n'aboutissent pas à un trajet complété.** 
==> Problématique Eddy


### Saisonnalité forte, culturelle et non économique
- Pic absolu le 9 octobre lors de Durga Puja (principales fêtes hindouistes, mais surtout à l'est du pays) comprise dans les fêtes Navratri ==> durant neuf nuits et dix jours diverses formes de la Shakti, l'Énergie féminine divine, en 2024 du 9 au 13 octobre  
pic mensuel en décembre.
- Vendredi = jour le plus réservé ; créneau 18h-19h = heure de pointe.
- Vérifier fête de l'Aïd 16/17 juin 2024
- Multiples fêtes religieuses régionales (Holi, Aïd, Rakhi, Ganesh Chaturthi/Onam) suggèrent une **demande fragmentée par communauté et par région**, pas un calendrier national uniforme.

### Concurrence sur le pricing, pas sur le produit
- Uber Flex (tarif choisi par le passager, avec plancher) répond directement au concurrent inDrive, qui autorise une négociation libre jugée risquée pour les chauffeurs.
- La bataille se joue sur la **flexibilité tarifaire perçue comme équitable**, plus que sur la qualité de service.

### Uber Intercity, pari sur un usage hybride
- Lancé fin 2023, jusqu'à 5 jours, réservable 90 jours à l'avance.
- Cible potentiellement floue : tourisme (Agra/Taj Mahal en tête), pèlerinage, visites familiales, ou déplacements professionnels.

---

## Problématique

> **Dans un marché où près de 4 réservations sur 10 échouent (annulation ou trajet incomplet), la croissance d'Uber en Inde repose-t-elle sur un modèle réellement fiable, ou sur un volume brut qui masque une fragilité opérationnelle et une adaptation encore incomplète aux réalités locales ?**

---

## Hypothèses

1. **Fiabilité inégale selon le type de véhicule.**  
Les véhicules "low-cost" (Auto, eBike/Bike) auraient un taux d'annulation par le chauffeur plus élevé que les véhicules premium (Sedan), les chauffeurs préférant refuser les courses peu rentables.

2. **Fiabilité inégale selon la localisation.**  
Certaines zones de prise en charge (Pickup Location) concentreraient disproportionnellement les "No Driver Found" — signe d'une offre de chauffeurs mal répartie géographiquement.

3. **Saisonnalité et échec de trajet liés.**  
Les pics de demande (Durga Puja, décembre, vendredis 18h-19h) coïncideraient avec des taux d'annulation plus élevés, la demande dépassant l'offre de chauffeurs disponibles à ces moments précis.

4. **Le mode de paiement influence le comportement d'annulation.**  
Le paiement en cash (25 367 cas) serait associé à plus d'annulations par les chauffeurs que les paiements digitaux (UPI, cartes), par crainte d'impayé ou de manque de monnaie.  
Intestable car on n'a pas de moyen de paiement quand la course est annulée.  
*Mais on peut tester est-ce que le mode de paiement influence sur course complète/incomplète*

5. **Satisfaction et fiabilité vont de pair.**  
Les trajets avec une durée d'attente (VTAT) élevée auraient des notes clients plus basses. Un VTAT plus long augmente-t-il le risque d'annulation par le client ?

---

## Sous-problématiques

- **Concurrentielle** : Uber Flex peut-il vraiment concurrencer inDrive sans reproduire les mêmes risques pour les chauffeurs ?
- **Sociale/culturelle** : comment un acteur centralisé (algorithme de pricing unique) s'adapte-t-il à un pays fragmenté en dizaines de calendriers religieux et de pratiques de mobilité locales (rickshaws, vélos-taxis) ?
- **Infrastructurelle** : le développement des autoroutes nationales profite-t-il davantage aux trajets urbains courts (Auto/Go) ou aux trajets Intercity longue distance ?
- **Écologique** : avec seulement 170 millions de km sur 9,2 milliards parcourus en véhicules électriques (moins de 2 %), la trajectoire de transition électrique d'Uber en Inde est-elle crédible à moyen terme ?

---