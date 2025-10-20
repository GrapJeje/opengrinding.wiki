[Terug](Home)
# Postbode
Help de lokale postbode met het bezorgen van zijn pakketjes! Krijg x aantal pakketjes per keer en verdien er x aantal geld mee. Leer tevens de map kennen en toch een extra zakcentje te verdienen.

## Game Flow

```mermaid
flowchart TD
    A[Speler praat met NPC om Delivery Job te starten] --> B{Heb je nog een cooldown?}
    B -- Ja --> C[NPC zegt: 'Je moet even wachten voordat je opnieuw kunt beginnen']
    B -- Nee --> D[NPC toont startknop in GUI]
    
    D --> E{Klik je op start?}
    E -- Nee --> F[NPC blijft wachten tot speler start]
    E -- Ja --> G['Kort verhaaltje speelt af, ongeveer 5 seconden']
    
    G --> H['Speler ontvangt pakketjes en lijst van regio''s om te bezorgen']
    H --> I['Speler gaat naar eerste regio']
    
    I --> J{Klikt speler op het juiste afleverpunt?}
    J -- Nee --> I
    J -- Ja --> K['Pakketje bezorgd, ga naar volgende regio']
    
    K --> L{Alle pakketjes afgeleverd?}
    L -- Nee --> I
    L -- Ja --> M['Speler keert terug naar NPC voor beloning']
    
    M --> N['NPC geeft beloning en stelt wachttijd in op basis van level']
    N --> D['Na cooldown kan speler opnieuw starten']

    %% Tijdslimieten en waarschuwingen
    O['15 minuten verstreken zonder afronding'] --> P['Postbode stuurt een boos berichtje dat je haast moet maken']
    Q['20 minuten verstreken zonder afronding'] --> P
    R['30 minuten verstreken zonder afronding'] --> S['Postbode doet het zelf']

    %% Tijdslimieten connecties
    H -->|Tijd loopt| O
    H -->|Tijd loopt| Q
    H -->|Tijd loopt| R
    S --> D
```

## De job config
Vind de default config [HIER](https://github.com/GrapJeje/opengrinding/blob/main/src/main/resources/default/jobs/mailman.yml)

### 1. Algemene instellingen

| Setting | Waarde | Beschrijving |
|-|-|-|
| enabled | boolean | Zet de job aan of uit |
| npc-name | string | De naam van de postbode in de messages |
| whitelist | list<string> | Een lijst van alle toegestaande materialen waar de speler om moet klikken om te bezorgen |

---

### 2. Pakketjes

| Lvl | Cooldown | Cash | Tokens | Min pakketjes | Max pakketjes |
|-|-|--|-|-|-|
|0|30|100.0|0.1|1|3|
|1|20|500.0|0.5|3|5|
|2|10|1000.0|1.0|3|9|

---

### 3. Leveling

| Setting          | Waarde | Beschrijving |
|-----------------|--------|-------------|
| level.max        | int     | Max level dat spelers kunnen bereiken |
| level.formula    | string | Baseline XP per level |
| level.overrides  | List<map<int, int>> | Specifieke XP per level, overschrijft de formule |

- **formula:** bepaalt de benodigde XP voor elk level.  
- **overrides:** gebruik je om specifieke levels exact in te stellen.

---

### Voorbeeld YAML Config
```yaml
enabled: true
npc-name: "<blue> Pieter Post"

whitelist: # Op welke blokken je kunt klikken om je pakketje te bezorgen
  - OAK_DOOR
  - OAK_TRAPDOOR

packages:
  0: # Player level
    wait-time: 30 # Wacht tijd tussen de diensten
    reward:
      cash: 100.0
      tokens: 0.1
    amount:
      min: 1
      max: 3
  1:
    wait-time: 20
    reward:
      cash: 500.0
      tokens: 0.5
    amount:
      min: 3
      max: 5
  2:
    wait-time: 10
    reward:
      cash: 1000.0
      tokens: 1.0
    amount:
      min: 3
      max: 9

level:
  max: 2
  formula: (100 * level) + ((level / 5) * 50)
  overrides:
    0: 0.0
    1: 0.0
    2: 0.0
```
