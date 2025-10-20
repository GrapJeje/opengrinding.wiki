[Terug](Home)
# Fishing
Met OpenGrinding breng je een realistische en volledig aanpasbare viservaring naar jouw Minetopia-server. Jij bepaalt welke vissen er gevangen kunnen worden, welke beloningen daaraan gekoppeld zijn en hoe spelers hun winst opbouwen.

## Game Flow

```mermaid
flowchart TD
    A[Start: Koop hengel] --> B[Navigatie naar een visplek]
    B --> C[Speler gooit hengel uit]
    C --> D{Staat speler in visregio met correcte value?}
    D -- Nee --> X[Eindpunt: Geen vis gevangen]
    D -- Ja --> E[Wacht op beet]
    E --> F[Trek hengel binnen]
    F --> G{Minigames ingeschakeld?}
    G -- Ja --> H{Heeft speler de minigame gewonnen?}
    H -- Nee --> X
    H -- Ja --> I[Bepaal vangst via regio value en loottables]
    G -- Nee --> I
    I --> J[Verkoop vis bij NPC of speler shop - afhankelijk van admin instelling]
    I --> K{Breekt de vishengel?}
    K -- Ja --> L[Koop nieuwe hengel bij shop of speler winkel]
    K -- Nee --> M[Doorgaan met vissen]
    J --> M
    L --> M
    M --> B
```

## De job config
Vind de default config [HIER](https://github.com/GrapJeje/opengrinding/blob/main/src/main/resources/default/jobs/fishing.yml)

### 1. Algemene instellingen
| Setting | Waarde | Beschrijving |
|-|-|-|
| enabled | boolean | Zet de job aan of uit |
| enable-games | boolean | Bepaal of de speler een minigame krijg voor de vangst |

### 2. Economy instellingen

#### Verkoop

| Setting | Waarde | Beschrijving |
|-|-|-|
| economy.sell.enabled | boolean | Zet verkopen aan/uit |
| economy.sell.open-buy-shop | boolean | Open de buy-shop automatisch bij /sell commando |

#### Kopen

| Setting | Waarde | Beschrijving |
|-|-|-|
| economy.buy.enabled | boolean | Zet kopen aan/uit |

---

### Fishes

| Fish | Cash | Tokens |
|-|-|-|
|Cod|3.0|0.3|
|Salmon|5.0|0.5|
|Tropical Fish|35.0|3.5|

### Rods
| Rod | Cash | Tokens |
|-|-|-|
|Fishing Rod|200.0|20.0|

---

### Voorbeeld YAML Config
```yaml
enabled: true
enable-games: true

economy:
  sell:
    enabled: true
    open-buy-shop: true
  buy:
    enabled: true

fishes:
  cod:
    sell-price: # Per KG
      cash: 3.0
      tokens: 0.3
  salmon:
    sell-price:
      cash: 5.0
      tokens: 0.5
  tropical_fish:
    sell-price:
      cash: 35.0
      tokens: 3.5

rods:
  fishing_rod:
    price:
      cash: 200.0
      tokens: 20.0
```

