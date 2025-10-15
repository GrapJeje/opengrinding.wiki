[Terug](Home)
# Lumber
Ga tegen Team Trees werken! Hak hele bossen weg en verdien er geld mee. Bij OpenGrinding hebben wij hout hakken anders laten werken maar niet veel te ver van huis. Zo hak je eerst de schors weg en daarna pas de wood. Als admin kun jij precies alle prijzen en level benodigdheden instellen!

## Game Flow

```mermaid
flowchart TD
    A[Start: Speler kiest Lumber Job] --> B[Koop axe]
    B --> C[Navigatie naar bossen]
    C --> D[Lumbering: hak boom]
    D --> E{Heeft speler genoeg level voor dit type?}
    E -- Nee --> F[Kan niet hakken, boodschap tonen]
    E -- Ja --> G[Ontvang wood head bark_or_wood en XP]
    G --> H{Breekt de axe?}
    H -- Ja --> I[Axe breekt, moet vervangen]
    H -- Nee --> J[Doorgaan met hakken]
    G --> K[Verkoop wood head]
    K --> L[Speler ontvangt geld en tokens]
    L --> C[Terug naar bossen of stop]
```

## De job config
Vind de default config [HIER](https://github.com/GrapJeje/opengrinding/blob/main/src/main/resources/default/jobs/lumber.yml)

### 1. Algemene instellingen

| Setting | Waarde | Beschrijving |
|-|-|-|
| enabled | true | Zet de job aan of uit |

### 2. Economy instellingen

#### Verkoop

| Setting              | Waarde | Beschrijving |
|---------------------|--------|-------------|
| economy.sell.enabled | true   | Zet verkopen aan/uit |
| economy.sell.open-buy-shop | true | Open de buy-shop automatisch bij /sell commando |

#### Kopen

| Setting | Waarde | Beschrijving |
|-|-|-|
| economy.buy.enabled | true | Zet kopen aan/uit |

---

### 3. Wood

| Wood|Points|BarkCash|BarkTokens|BarkUnlock|WoodCash|WoodTokens|WoodUnlock|
|-|-|-|-|-|-|-|-|
| Oak|1|6.0|0.6|0|8.0|0.8|2|
| Spruce|2|8.0|0.8|5|10.0|1.0|7|
| Birch|2|10.0|1.0|10|12.0|1.2|12|
| Jungle|3|12.0|1.2|15|14.0|1.4|17|
| Acacia|3|15.0|1.5|20|18.0|1.8|22|
| Dark_Oak|4|18.0|1.8|25|21.0|2.1|27|
| Mangrove|4|22.0|2.2|30|26.0|2.6|32|
| Cherry|5|25.0|2.5|35|30.0|3.0|37|
| Crimson|6|30.0|3.0|40|36.0|3.6|42|
| Warped|6|30.0|3.0|45|36.0|3.6|47|
| Pale_Oak|7|35.0|3.5|50|42.0|4.2|52|

---

### 4. axes

| Axe|Cash|Tokens|UnlockLevel|
|-|-|-|-|
| Stone|25.0|2.5|0|
| Iron|60.0|6.0|5|
| Diamond|180.0|18.0|20|
| Netherite|550.0|55.0|35|

---

### 5. Leveling

| Setting          | Waarde | Beschrijving |
|-----------------|--------|-------------|
| level.max        | 40     | Max level dat spelers kunnen bereiken |
| level.formula    | (100 * level) + ((level / 5) * 50) | Baseline XP per level |
| level.overrides  | 0:0, 1:0, 2:0, 10:5000 | Specifieke XP per level, overschrijft de formule |

- **formula:** bepaalt de benodigde XP voor elk level.  
- **overrides:** gebruik je om specifieke levels exact in te stellen.

---

### Voorbeeld YAML Config
```yaml
enabled: true

economy:
  sell:
    enabled: true
    open-buy-shop: true
  buy:
    enabled: true

woods:
  oak:
    sell-price:
      bark:
        cash: 6.0
        tokens: 0.6
      wood:
        cash: 8.0
        tokens: 0.8
    points: 1
    bark:
      unlock-level: 0
    wood:
      unlock-level: 2
  spruce:
    sell-price:
      bark:
        cash: 8.0
        tokens: 0.8
      wood:
        cash: 10.0
        tokens: 1.0
    points: 2
    bark:
      unlock-level: 5
    wood:
      unlock-level: 7
  birch:
    sell-price:
      bark:
        cash: 10.0
        tokens: 1.0
      wood:
        cash: 12.0
        tokens: 1.2
    points: 2
    bark:
      unlock-level: 10
    wood:
      unlock-level: 12
  jungle:
    sell-price:
      bark:
        cash: 12.0
        tokens: 1.2
      wood:
        cash: 14.0
        tokens: 1.4
    points: 3
    bark:
      unlock-level: 15
    wood:
      unlock-level: 17
  acacia:
    sell-price:
      bark:
        cash: 15.0
        tokens: 1.5
      wood:
        cash: 18.0
        tokens: 1.8
    points: 3
    bark:
      unlock-level: 20
    wood:
      unlock-level: 22
  dark_oak:
    sell-price:
      bark:
        cash: 18.0
        tokens: 1.8
      wood:
        cash: 21.0
        tokens: 2.1
    points: 4
    bark:
      unlock-level: 25
    wood:
      unlock-level: 27
  mangrove:
    sell-price:
      bark:
        cash: 22.0
        tokens: 2.2
      wood:
        cash: 26.0
        tokens: 2.6
    points: 4
    bark:
      unlock-level: 30
    wood:
      unlock-level: 32
  cherry:
    sell-price:
      bark:
        cash: 25.0
        tokens: 2.5
      wood:
        cash: 30.0
        tokens: 3.0
    points: 5
    bark:
      unlock-level: 35
    wood:
      unlock-level: 37
  crimson:
    sell-price:
      bark:
        cash: 30.0
        tokens: 3.0
      wood:
        cash: 36.0
        tokens: 3.6
    points: 6
    bark:
      unlock-level: 40
    wood:
      unlock-level: 42
  warped:
    sell-price:
      bark:
        cash: 30.0
        tokens: 3.0
      wood:
        cash: 36.0
        tokens: 3.6
    points: 6
    bark:
      unlock-level: 45
    wood:
      unlock-level: 47
  pale_oak:
    sell-price:
      bark:
        cash: 35.0
        tokens: 3.5
      wood:
        cash: 42.0
        tokens: 4.2
    points: 7
    bark:
      unlock-level: 50
    wood:
      unlock-level: 52

axes:
  stone:
    price:
      cash: 25.0
      tokens: 2.5
    unlock-level: 0
  iron:
    price:
      cash: 60.0
      tokens: 6.0
    unlock-level: 5
  diamond:
    price:
      cash: 180.0
      tokens: 18.0
    unlock-level: 20
  netherite:
    price:
      cash: 550.0
      tokens: 55.0
    unlock-level: 35

level:
  max: 50
  formula: (100 * level) + ((level / 5) * 50)
  overrides:
    '0': 0
    '1': 0
```