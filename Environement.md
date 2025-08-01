
# Sujet ECF Java

## Partie modélisation à compléter

- Dans le cadre de la mise en œuvre de ce projet, les participants devront également :

    - Compléter un diagramme de classes UML partiellement rempli à partir des spécifications ci-dessus.

    - Compléter un MLD (Modèle Logique de Données) à trous, en respectant les relations, les types et les cardinalités.

    - Créer les classes Java manquantes nécessaires au bon fonctionnement de l'application, en se basant sur les entités décrites et les contraintes métier implicites.

## Chahier des charges utiliser pour crée l'application

* Signaler la présence d’espèces animales ou végétales dans la nature.
* Visualiser les signalements par zone géographique.
* Filtrer les signalements par espèce, date, ou région.
* De **calculer l’empreinte carbone** liée aux déplacements effectués lors de ces observations.

---

### Spécifications fonctionnelles

#### 1. Entités

##### Espèce (`Specie`)

* `id` (Long)
* `commonName` (String)
* `scientificName` (String)
* `category` (Category *enum* )

##### Enum `Category`

```java
public enum Category {
    BIRD, MAMMAL, INSECT, PLANT, OTHER
}
```

##### Observation (`Observation`)

* `id` (Long)
* `specie` (Specie)
* `observerName` (String)
* `location` (String) – ex: "Montpellier", "Forêt de Fontainebleau"
* `latitude` / `longitude` (Double)
* `observationDate` (LocalDate)
* `comment` (String, optional)


Chaque observation est associée à un déplacement.

##### Travellog

* `id` (Long)
* `observation` (Observation) 
* `distanceKm` (Double)
* `mode` (TravelMode *enum* )
* `estimatedCo2Kg` (Double)


##### Enum `TravelMode`

```java
public enum TravelMode {
    WALKING, BIKE, CAR, BUS, TRAIN, PLANE
}
```

#### Logique de calcul CO₂ (estimation standardisée)

| Mode de transport | Émission CO₂ approximative |
| ----------------- | -------------------------- |
| Walking / Bike    | 0 kg/km                    |
| Car               | 0.22 kg/km                 |
| Bus               | 0.11 kg/km                 |
| Train             | 0.03 kg/km                 |
| Plane             | 0.259 kg/km                |

[Calculateur du gouvernement](https://agirpourlatransition.ademe.fr/particuliers/bureau/deplacements/calculer-emissions-carbone-trajets#calcul-empreinte-carbonne)

---

#### 2. Endpoints REST

##### Espèces

* `GET /species` → Liste des espèces connues
* `POST /species` → Ajouter une espèce
* `GET /species/{id}` → Détails d’une espèce

##### Observations

* `GET /observations` → Toutes les observations (avec filtres possibles)
* `POST /observations` → Ajouter une observation
* `GET /observations/{id}` → Voir une observation
* `GET /observations/by-location?location=Paris` → Filtrer par lieu
* `GET /observations/by-species/{speciesId}` → Filtrer par espèce

#####  Déplacement
* `POST /travel-logs`
  Créer un déplacement lié à une observation (inclut le calcul CO₂).
* `GET /travel-logs`
  Liste des déplacements + émissions totales CO₂.
* `GET /travel-logs/stats/{idObservation}`
  Renvoie :

  ```json
  {
    "totalDistanceKm": 45.5,
    "totalEmissionsKg": 8.4,
    "byMode": {
      "CAR": 5.5,
      "TRAIN": 2.9
    }
  }
  ```