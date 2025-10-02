[Terug](Home)
# Mining
Wel één van de meest bekende grinding methodes van Minetopia. Lekker ores hakken en daarmee geld te verdienen. Bij OpenGrinding is het zo gemaakt dat jij als admin precies kan instellen hoe en wat je wilt.

## Game Flow

# Mining
Wel één van de meest bekende grinding methodes van Minetopia. Lekker ores hakken en daarmee geld verdienen. Bij OpenGrinding is het zo gemaakt dat jij als admin precies kan instellen hoe en wat je wilt.

## Game Flow

```mermaid
flowchart TD
    A[Start: Speler kiest Mining Job] --> B[Koop pickaxe]
    B --> C[Navigatie naar de mines]
    C --> D[Mining: hak ore]
    D --> E{Heeft speler genoeg level?}
    E -- Nee --> F[Kan niet minen, boodschap tonen]
    E -- Ja --> G[Ore head ontvangen + XP]
    G --> H{Breekt de pickaxe?}
    H -- Nee --> I[Pickaxe breekt, moet vervangen]
    H -- Ja --> J[Doorgaan met minen]
    G --> K[Verkoop ore head]
    K --> L[Speler ontvangt geld]
    L --> C[Terug naar mines of stop]
```

## De job config
Vind de default config [HIER](https://github.com/GrapJeje/opengrinding/blob/main/src/main/resources/default/mining.yml)

### 1. Algemene instellingen

| Setting  | Waarde | Beschrijving                     |
|----------|--------|---------------------------------|
| enabled  | true   | Zet de job aan of uit           |

---

### 2. Economy instellingen

#### Verkoop

| Setting              | Waarde | Beschrijving |
|---------------------|--------|-------------|
| economy.sell.enabled | true   | Zet verkopen aan/uit |
| economy.sell.open-buy-shop | true | Open de buy-shop automatisch bij /sell commando |

#### Kopen

| Setting              | Waarde | Beschrijving |
|---------------------|--------|-------------|
| economy.buy.enabled | true   | Zet kopen aan/uit |

---

### 3. Ores

| Ore       | Sell Price | Points | Unlock Level | Beschrijving |
|-----------|------------|--------|--------------|-------------|
| Coal      | 5.0        | 1      | 0            | Basisoer, altijd beschikbaar |
| Iron      | 10.0       | 2      | 5            | Voor gevorderde spelers |
| Copper    | 8.0        | 3      | 10           | Medium difficulty |
| Gold      | 15.0       | 3      | 15           | Waardevoller dan Iron |
| Redstone  | 12.0       | 4      | 20           | Goede XP |
| Lapis     | 12.0       | 4      | 25           | XP en verkoopwaarde |
| Diamond   | 25.0       | 5      | 30           | Zeldzaam en waardevol |
| Emerald   | 30.0       | 6      | 35           | Hoogste waarde en XP |

---

### 4. Pickaxes

| Pickaxe   | Price  | Unlock Level | Beschrijving |
|-----------|--------|--------------|-------------|
| Stone     | 20.0   | 0            | Eerste pickaxe |
| Iron      | 50.0   | 5            | Betere durability |
| Diamond   | 150.0  | 20           | Sneller en sterker |
| Netherite | 500.0  | 35           | Hoogste tier pickaxe |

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

#### Voorbeeld YAML Config
```yaml
enabled: true

economy:
  sell:
    enabled: true
    open-buy-shop: true
  buy:
    enabled: true

ores:
  coal:
    sell-price: 5.0
    points: 1
    unlock-level: 0
  iron:
    sell-price: 10.0
    points: 2
    unlock-level: 5
  copper:
    sell-price: 8.0
    points: 3
    unlock-level: 10
  gold:
    sell-price: 15.0
    points: 3
    unlock-level: 15
  redstone:
    sell-price: 12.0
    points: 4
    unlock-level: 20
  lapis:
    sell-price: 12.0
    points: 4
    unlock-level: 25
  diamond:
    sell-price: 25.0
    points: 5
    unlock-level: 30
  emerald:
    sell-price: 30.0
    points: 6
    unlock-level: 35

pickaxes:
  stone:
    price: 20.0
    unlock-level: 0
  iron:
    price: 50.0
    unlock-level: 5
  diamond:
    price: 150.0
    unlock-level: 20
  netherite:
    price: 500.0
    unlock-level: 35

level:
  max: 40
  formula: (100 * level) + ((level / 5) * 50)
  overrides:
    0: 0
    1: 0
    2: 0
    10: 5000
