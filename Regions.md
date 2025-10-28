[Terug](Home)
# Regions
Om sommige banen werkend te maken moet je custom regions aanmaken. Deze regions kun je dan 'jobs' toewijzen en een value koppelen.
Klik [HIER](https://github.com/GrapJeje/opengrinding/wiki/Regions#jobs-die-een-region-vereisen) voor een lijst met alle banen die een region moeten hebben.

## Commands
Om de regions te beheren hebben wij een commando systeem bedacht. Hier kun je alles aanmaken, verwijderen, aanpassen en zien welke regions je allemaal al hebt.

Het commando is `grindingregion`.

| SubCommand | E.v.t. params | Permission | Beschrijving |
|-|-|-|-|
| help | / | opengrinding.region | Dit toont een help menu met alle subcommands en een uitleg wat elke doet |
| create | name | opengrinding.region | Hier krijg je een selectie tool om een regio aan te maken |
| cancel | / | opengrinding.region | Stop met het aanmaken van een regio |
| delete | name | opengrinding.region | Verwijder een bepaalde regio |
| addjob | name, job | opengrinding.region.jobs | Voeg een bepaalde baan toe aan een regio |
| removejob | name, job | opengrinding.region.jobs | Verwijder een bepaalde baan van een regio |
| setvalue | name, value | opengrinding.region.jobs | Voeg een bepaalde value toe aan een regio |
| removevalue | name | opengrinding.region.jobs | Verwijder de value van een regio |
| list | page | opengrinding.region | Een lijst van alle regio's |

### Params uitleg:
- name -> Naam van de regio
- job -> De opgegeven baan
- value -> De opgegeven value
- page -> Pagina nummer

## Jobs die een region vereisen
| Job | Reden | Value verplicht |
|-|-|-|
| Mining | Om in te stellen waar de speler ores kan hakken | Nee |
| Vissen | Om in te stellen waar de speler mag vissen, en welke loottable hij heeft | Ja  |
| Lumber | Om in te stellen waar de speler hout kan hakken | Nee |
| Mailman | Om in te stellen waar de speler pakketjes kan bezorgen | Ja |