# Eigen entity-ID's aanpassen aan jouw eigen Home Assistant-installatie

## Waarom dit hoofdstuk belangrijk is

De voorbeelden in deze repository zijn ontwikkeld en getest in mijn eigen Home Assistant-installatie. Daardoor bevatten ze entity-ID's die specifiek zijn voor mijn omgeving.
Wanneer je een script, automatisering of blueprint uit deze repository overneemt, zul je vrijwel altijd een aantal entity-ID's moeten aanpassen voordat alles correct werkt.
Veel problemen ontstaan niet doordat een script fout is, maar doordat Home Assistant een opgegeven entiteit simpelweg niet kan vinden.

Een voorbeeld:

```yaml
person.henk
```

Bestaat deze entiteit niet in jouw installatie, dan zal de configuratie niet werken zoals bedoeld. Je zult deze entity moeten vervangen door de overeenkomstige entity uit jouw eigen Home Assistant-omgeving, bijvoorbeeld:

```yaml
person.jan
```

Dit hoofdstuk legt uit wat entity-ID's zijn, hoe Home Assistant ze gebruikt, hoe je jouw eigen entity-ID's kunt vinden en wat er veranderd is in Home Assistant 2026.11.

---

# Wat is een entity?

Home Assistant werkt vrijwel volledig met entiteiten (entities).
Een entity vertegenwoordigt een afzonderlijke functie, meetwaarde of bediening binnen Home Assistant.
Een fysiek apparaat kan meerdere entities bevatten.
Een slimme stekker kan bijvoorbeeld beschikken over:

- Een schakelaar om het apparaat in of uit te schakelen.
- Een vermogenssensor die het actuele vermogen meet.
- Een energiesensor die het energieverbruik registreert.
- Een spanningssensor.
- Een stroomsensor.

Andere voorbeelden van entities zijn:

- Een bewegingssensor.
- Een deurcontact.
- Een thermometer.
- Een slimme lamp.
- Een persoonsentiteit.
- Een batterijsensor.
- Een helper.

Iedere entity heeft een eigen entity-ID. Daarnaast kan de entity een eigen naam en actuele status hebben.

Voorbeeld:

| Zichtbare naam | Entity-ID |
|---|---|
| Voordeur | `binary_sensor.voordeur` |
| Buitentemperatuur | `sensor.buiten_temperatuur` |
| Jan | `person.jan` |
| Pauzeknop | `input_boolean.bewaking_pauze` |

Home Assistant gebruikt in automatiseringen, scripts en dashboards voornamelijk de entity-ID om de juiste entiteit te herkennen.
Je kunt de entity-ID vergelijken met het kenteken van een auto. De zichtbare naam kan veranderen, maar de technische identificatie blijft hetzelfde zolang je de entity-ID niet zelf wijzigt.

---

# Hoe is een entity-ID opgebouwd?

Een entity-ID bestaat uit twee delen:

```text
domein.naam
```

Voorbeeld:

```yaml
binary_sensor.voordeur
```

Hierbij is:

- `binary_sensor` het domein.
- `voordeur` het specifieke identificerende gedeelte.

Nog een voorbeeld:

```yaml
person.henk
```

Waarbij:

- `person` het domein is.
- `henk` het specifieke identificerende gedeelte.

Het domein geeft aan wat voor soort entiteit het is.
De entity-ID is de technische verwijzing waarmee Home Assistant de entiteit herkent.
De zichtbare naam en de entity-ID zijn twee verschillende zaken. Wanneer je alleen de zichtbare naam wijzigt, verandert de entity-ID niet automatisch mee.

---

# Veel voorkomende domeinen

Hieronder staan enkele domeinen die je regelmatig in voorbeelden zult tegenkomen.

## Sensor

Geeft meetwaarden weer.

Voorbeelden:

```yaml
sensor.batterij_percentage
sensor.buiten_temperatuur
sensor.zonnepanelen_vermogen
```

Mogelijke waarden:

```text
23
18.4
542
```

## Binary Sensor

Heeft doorgaans twee toestanden:

```text
on
off
```

Voorbeelden:

```yaml
binary_sensor.voordeur
binary_sensor.beweging_gang
binary_sensor.brievenbus
```

## Person

Wordt gebruikt om personen te volgen.

Voorbeelden:

```yaml
person.henk
person.marie
```

Mogelijke statussen:

```text
home
not_home
```

## Device Tracker

Wordt vaak gebruikt voor locatie- en aanwezigheidsdetectie.

Voorbeelden:

```yaml
device_tracker.samsung_s25
device_tracker.iphone_jan
```

## Input Boolean

Een handmatige aan/uit-schakelaar die vaak wordt gebruikt om automatiseringen te activeren of tijdelijk uit te schakelen.

Voorbeelden:

```yaml
input_boolean.vakantie
input_boolean.bewaking_pauze
```

## Input Datetime

Wordt gebruikt om een datum of tijd op te slaan.

Voorbeeld:

```yaml
input_datetime.laatste_bezoek
```

Andere veel voorkomende domeinen zijn onder andere:

- `switch`
- `light`
- `climate`
- `counter`
- `timer`
- `input_number`
- `input_select`
- `weather`

---

# Nieuw in Home Assistant 2026.11: naamgeving van apparaten en entiteiten

Vanaf Home Assistant 2026.11 is de manier waarop Home Assistant namen opbouwt en weergeeft veranderd.
Voorheen werden apparaatnamen en entiteitsnamen regelmatig gecombineerd in één naam. Hierdoor ontstonden soms lange namen of dubbele informatie.
Home Assistant maakt nu duidelijker onderscheid tussen de verschillende onderdelen.

Er zijn vijf belangrijke begrippen:

| Begrip | Betekenis |
|---|---|
| Area | De ruimte waarin een apparaat zich bevindt |
| Device name | De naam van het fysieke apparaat |
| Entity name | De naam van de afzonderlijke functie |
| Entity ID | De technische identificatie van de entiteit |
| Friendly name | Een samengesteld naamattribuut voor oudere toepassingen |

## 1. Area (ruimte)

Een area geeft aan in welke ruimte een apparaat zich bevindt.

Voorbeelden:

```text
Woonkamer
Keuken
Slaapkamer
Garage
```

Een area is dus niet hetzelfde als een apparaatnaam.

## 2. Device name (apparaatnaam)

De device name beschrijft het fysieke apparaat.

Voorbeeld:

```text
Quooker
```

Dit is de naam van de slimme stekker waarmee de Quooker wordt bewaakt.

## 3. Entity name (entiteitsnaam)

De entity name beschrijft de afzonderlijke functie of meetwaarde van het apparaat.

Een slimme stekker kan bijvoorbeeld de volgende entiteiten bevatten:

```text
Schakelaar
Vermogen
Energie
Spanning
Stroom
```

De namen beschrijven dus wat de afzonderlijke entiteiten doen.

## 4. Entity ID

De entity-ID blijft de technische identificatie.

Bijvoorbeeld:

```yaml
switch.quooker
sensor.quooker_vermogen
sensor.quooker_energie
```

Deze ID's worden gebruikt in automations, scripts, templates en dashboards.

## 5. Friendly name

De friendly name is een attribuut dat een samengestelde, leesbare naam kan bevatten.

Bijvoorbeeld:

```text
Quooker Vermogen
```

Dit attribuut wordt nog ondersteund voor achterwaartse compatibiliteit, maar Home Assistant is van plan het op termijn uit te faseren.
Daarom is het verstandig om bij nieuwe templates niet onnodig afhankelijk te worden van `friendly_name`.

---

# Praktijkvoorbeeld: een slimme stekker

Stel dat je een slimme stekker gebruikt om het energieverbruik van een Quooker te meten.

De indeling kan er als volgt uitzien:

| Onderdeel | Naam |
|---|---|
| Area | Keuken |
| Device name | Quooker |
| Entity name | Vermogen |
| Entity ID | `sensor.quooker_vermogen` |

Een tweede entiteit van hetzelfde apparaat kan zijn:

| Onderdeel | Naam |
|---|---|
| Area | Keuken |
| Device name | Quooker |
| Entity name | Energie |
| Entity ID | `sensor.quooker_energie` |

Home Assistant kan nu zelf de juiste context toevoegen wanneer dat nodig is.
Op de apparaatpagina kan bijvoorbeeld alleen `Vermogen` worden weergegeven, omdat de apparaatnaam daar al zichtbaar is.
In een algemene entiteitenlijst kan Home Assistant juist `Quooker Vermogen` tonen.
Je hoeft dus niet langer de apparaatnaam steeds opnieuw in iedere entiteitsnaam te verwerken.

## Main entity of the device

Een bijzondere mogelijkheid is het instellen van een hoofdentiteit van een apparaat.
Stel dat een slimme stekker hoofdzakelijk wordt gebruikt om een apparaat aan en uit te schakelen.

Dan kun je de schakelaar instellen als:

```text
Main entity of the device
```

De entiteit krijgt dan de naam van het apparaat.

Bijvoorbeeld:

```text
Quooker
```

In plaats van:

```text
Quooker Schakelaar
```

Dit is vooral handig wanneer een apparaat één belangrijke hoofdfunctie heeft.
Bij een apparaat met meerdere gelijkwaardige meetfuncties, zoals een energiesensor of weerstation, is het doorgaans beter om de afzonderlijke entiteitsnamen te behouden.

---

# Wat verandert er aan mijn bestaande entity-ID's?

Dit is waarschijnlijk de belangrijkste vraag.

**Bestaande entity-ID's blijven behouden bij de overgang naar Home Assistant 2026.11.**

Dat betekent dat bestaande verwijzingen in:

- Automatiseringen.
- Scripts.
- Scenes.
- Dashboards.
- Templates die entity-ID's gebruiken.

in principe gewoon blijven werken.

Stel dat je automatisering gebruikmaakt van:

```yaml
entity_id: sensor.quooker_vermogen
```

Ook wanneer de zichtbare naam van deze sensor verandert, blijft de verwijzing naar dezelfde entity-ID bestaan.
Je hoeft dus niet al je YAML-configuraties opnieuw te schrijven.
Let wel op: wanneer je zelf een entity-ID wijzigt, moeten bestaande verwijzingen naar die ID uiteraard wel worden bijgewerkt.

## Wat gebeurt er met bestaande namen?

Home Assistant voert bij de overgang een migratie uit van eerder aangepaste entiteitsnamen.
Daarbij zijn twee situaties belangrijk.

**Situatie 1: de entiteitsnaam begint met de apparaatnaam.**

Voorheen:

```text
Device name: Quooker
Entity name: Quooker Vermogen
```

Na de migratie wordt de entiteitsnaam:

```text
Vermogen
```

De samengestelde weergave kan vervolgens weer worden:

```text
Quooker Vermogen
```

**Situatie 2: de entiteitsnaam begint niet met de apparaatnaam.**

Voorheen:

```text
Device name: Slimme stekker 3
Entity name: Quooker
```

De entiteitsnaam blijft behouden. Home Assistant kan nu de apparaatnaam als context toevoegen:

```text
Slimme stekker 3 Quooker
```

Dat kan er wat vreemd uitzien.
De oplossing is om het fysieke apparaat de juiste naam te geven en eventueel de hoofdentiteit in te stellen.
Je hoeft overigens niet alle bestaande namen opnieuw in te stellen. Als jouw huidige naamgeving goed werkt, kun je die gewoon behouden.

---

# Hoe vind ik mijn entity-ID's?

## Methode 1: Ontwikkelaarstools (aanbevolen)

Dit is meestal de snelste en meest betrouwbare methode.

Ga naar:

```text
Ontwikkelaarstools → Statussen
```

Bovenaan zie je een zoekveld.

Zoek bijvoorbeeld op:

```text
deur
```

of:

```text
brievenbus
```

of:

```text
batterij
```

Home Assistant toont vervolgens alle entiteiten die overeenkomen.

Bijvoorbeeld:

```yaml
sensor.telefoon_batterij
binary_sensor.brievenbus
person.jan
```

Deze entiteiten kun je gebruiken in YAML-configuraties.

### Extra voordeel

Je ziet hier niet alleen de entity-ID, maar ook direct:

- De huidige status.
- De attributen.
- De zichtbare naam.
- Eventuele foutmeldingen.

Daardoor is dit vaak de beste plek om problemen op te lossen.

## Methode 2: Via Apparaten en diensten

Ga naar:

```text
Instellingen → Apparaten en diensten → Apparaten
```

Open vervolgens het apparaat en selecteer een entiteit.

Je ziet dan onder andere:

```text
Entity-ID:
sensor.quooker_vermogen
```

Deze naam kun je rechtstreeks overnemen in scripts of automatiseringen.

## Methode 3: Via Entiteiten

Ga naar:

```text
Instellingen → Apparaten en diensten → Entiteiten
```

Hier kun je zoeken op naam, domein of entity-ID.
Selecteer de gewenste entiteit om de instellingen te bekijken.

---

# Entity-ID's vervangen in voorbeelden

Stel dat een voorbeeld in deze repository het volgende bevat:

```yaml
entity_id: person.henk
```

Maar jouw persoon heet:

```yaml
person.jan
```

Dan wijzig je dit naar:

```yaml
entity_id: person.jan
```

Nog een voorbeeld.

In de documentatie staat:

```yaml
entity_id: binary_sensor.brievenbus
```

Maar jouw entiteit heet:

```yaml
binary_sensor.postvak
```

Dan wordt dit:

```yaml
entity_id: binary_sensor.postvak
```

De werking van het script blijft hetzelfde.
Alleen de verwijzing naar de juiste entiteit verandert.
Gebruik bij het overnemen van YAML altijd de entity-ID en niet uitsluitend de zichtbare naam.

---

# Let op bij notificaties

Niet alleen entity-ID's verschillen per installatie. Ook notificatieservices hebben vaak andere namen.

Voorbeeld uit mijn installatie:

```yaml
notify.henk
```

Bij jou kan dat bijvoorbeeld zijn:

```yaml
notify.mobile_app_samsung_s25
```

of:

```yaml
notify.mobile_app_iphone_van_jan
```

Controleer daarom altijd of een genoemde notificatieservice daadwerkelijk beschikbaar is.

Ga hiervoor naar:

```text
Ontwikkelaarstools → Acties
```

Zoek vervolgens op:

```text
notify
```

Controleer welke notificatieacties jouw installatie beschikbaar heeft.
In nieuwere Home Assistant-configuraties worden notificaties ook via notify-entiteiten en acties aangeroepen. Neem daarom altijd de volledige actie en het doel over dat bij jouw installatie hoort.

---

# Templates en friendly_name in Home Assistant 2026.11

Een belangrijk aandachtspunt voor bestaande configuraties is het attribuut:

```jinja2
state_attr('sensor.quooker_vermogen', 'friendly_name')
```

Dit kan voorlopig nog werken.
Home Assistant blijft `friendly_name` voorlopig ondersteunen voor achterwaartse compatibiliteit, maar heeft aangekondigd dit attribuut op termijn uit te faseren.
Wanneer je templates gebruikt om namen van apparaten, entiteiten of ruimtes op te halen, zijn er nieuwe functies beschikbaar.

| Functie | Betekenis |
|---|---|
| `entity_name()` | Haalt de entiteitsnaam op |
| `device_name()` | Haalt de apparaatnaam op |
| `area_name()` | Haalt de ruimtenaam op |

### Voorbeeld 1: Entiteitsnaam ophalen

```jinja2
{{ entity_name('sensor.quooker_vermogen') }}
```

### Voorbeeld 2: Apparaatnaam ophalen

```jinja2
{{ device_name('sensor.quooker_vermogen') }}
```

### Voorbeeld 3: Ruimtenaam ophalen

```jinja2
{{ area_name('sensor.quooker_vermogen') }}
```

De functies geven de afzonderlijke naamonderdelen terug. Daarmee kun je zelf bepalen welke informatie je in een melding of template wilt tonen.
Deze functies zijn vooral nuttig wanneer je bewust een afzonderlijk naamonderdeel nodig hebt. Voor gewone automatiseringen die alleen een sensorwaarde uitlezen, hoef je niets te veranderen.

---

# Dashboardnamen en aangepaste kaarten

In Home Assistant 2026.11 kunnen standaard dashboardkaarten hun naam opbouwen uit verschillende onderdelen.

Denk aan:

- Entiteitsnaam.
- Apparaatnaam.
- Naam van het bovenliggende apparaat.
- Area.
- Floor.

Je kunt zelf bepalen welke onderdelen je wilt weergeven.
Wanneer je op een dashboard een eigen naam hebt ingesteld, blijft deze handmatige naam behouden.

Bijvoorbeeld:

```yaml
type: entity
entity: sensor.quooker_vermogen
name: Actueel vermogen Quooker
```

De naam op deze kaart blijft dus:

```text
Actueel vermogen Quooker
```

Ook wanneer Home Assistant de standaardnaam van de entiteit anders weergeeft.

## Aangepaste kaarten

Sommige custom cards gebruiken nog het attribuut `friendly_name`.
Daardoor kan het voorkomen dat een custom card een andere naam toont dan een standaard Home Assistant-kaart.
Dit betekent niet automatisch dat er iets fout is met je entity-ID.
Controleer in dat geval of de betreffende kaart inmiddels ondersteuning biedt voor de nieuwe naamgevingsstructuur.

---

# Waarom zijn mijn entity-ID's anders?

Iedere Home Assistant-installatie is uniek.
Wanneer een apparaat wordt toegevoegd, maakt Home Assistant automatisch entity-ID's aan.

De opbouw kan onder andere afhankelijk zijn van:

- De naam van de entiteit.
- De naam van het apparaat.
- De bovenliggende apparaatnaam.
- De toegewezen area.
- De ingestelde entity-ID-indeling.
- De naamgevingsvoorkeuren van de integratie.

Sinds Home Assistant 2026.8 kunnen nieuwe entity-ID's standaard ook informatie uit de area en de apparaatstructuur bevatten.

Een voorbeeld:

```yaml
sensor.woonkamer_thermostaat_temperatuur
```

Een andere installatie kan bijvoorbeeld hebben:

```yaml
sensor.thermostaat_temperatuur
```

of:

```yaml
sensor.woonkamer_temperatuur
```

Dit is allemaal mogelijk.
De entity-ID moet uitsluitend overeenkomen met de entiteit die daadwerkelijk in jouw installatie bestaat.

---

# Entity-ID wijzigen of hernoemen

Soms wil je een bestaande entity een duidelijkere technische naam geven.

Dat kan via:

```text
Instellingen → Apparaten en diensten → Entiteiten
```

Open de entiteit en ga naar de instellingen.

Je kunt daar twee verschillende zaken aanpassen:

1. De zichtbare entity name.
2. De technische entity-ID.

Dit onderscheid is belangrijk.

## Alleen de zichtbare naam wijzigen

Stel dat je de naam van een sensor wilt veranderen.

Van:

```text
Vermogen Quooker
```

Naar:

```text
Vermogen
```

De entity-ID blijft bijvoorbeeld:

```yaml
sensor.quooker_vermogen
```

Bestaande automatiseringen en scripts blijven gewoon werken.

## De entity-ID wijzigen

Stel dat je de technische entity-ID wilt aanpassen.

Van:

```yaml
binary_sensor.contactsensor_8374
```

Naar:

```yaml
binary_sensor.voordeur
```

Dan moet je controleren waar de oude entity-ID nog wordt gebruikt.

Denk aan:

- Automatiseringen.
- Scripts.
- Dashboards.
- Templates.
- Scenes.
- Externe toepassingen.

Pas daar de verwijzingen aan.
Wijzig een entity-ID alleen wanneer daar een duidelijke reden voor is. Een goed leesbare entity-ID is prettig, maar onnodig wijzigen kan extra werk veroorzaken.

---

# Mogelijke fouten

## Fout 1: Voorbeeldnamen letterlijk overnemen

Bijvoorbeeld:

```yaml
person.henk
```

Terwijl die entiteit in jouw systeem niet bestaat.
Gebruik altijd de entity-ID uit je eigen installatie.

## Fout 2: De zichtbare naam gebruiken in plaats van de entity-ID

De zichtbare naam kan bijvoorbeeld zijn:

```text
Voordeur
```

Maar de daadwerkelijke entity-ID:

```yaml
binary_sensor.voordeur_contact
```

Gebruik in YAML altijd de juiste entity-ID, tenzij een functie expliciet om een andere naam vraagt.

## Fout 3: Verkeerde notificatieservice gebruiken

Bijvoorbeeld:

```yaml
notify.henk
```

Terwijl jouw telefoon alleen beschikbaar is via:

```yaml
notify.mobile_app_samsung_s25
```

Controleer altijd de beschikbare notificatieacties.

## Fout 4: Denken dat een andere zichtbare naam een andere entity-ID betekent

Een wijziging van de apparaatnaam of entiteitsnaam betekent niet automatisch dat de entity-ID verandert.
Controleer daarom altijd de technische ID voordat je bestaande YAML gaat aanpassen.

## Fout 5: De apparaatnaam in iedere entiteitsnaam herhalen

Bijvoorbeeld:

```text
Device name: Quooker
Entity name: Quooker Vermogen
```

Dat zorgt voor dubbele informatie.

Gebruik liever:

```text
Device name: Quooker
Entity name: Vermogen
```

Home Assistant kan de apparaatnaam zelf toevoegen wanneer dat nodig is.

## Fout 6: Blindelings friendly_name blijven gebruiken

Bestaande templates met `friendly_name` kunnen voorlopig blijven functioneren, maar het is verstandig om bij nieuwe templates de nieuwe naamfuncties te gebruiken wanneer je specifieke naamonderdelen nodig hebt.

---

# Officiële documentatie

Meer informatie over de naamgevingsstructuur en de wijzigingen in Home Assistant 2026.11:

- [Naming things in Home Assistant](https://www.home-assistant.io/blog/2026/11/03/naming-things-in-home-assistant/)
- [Customizing entities](https://www.home-assistant.io/docs/configuration/customizing-entities/)

*Deze handleiding is bijgewerkt vanaf Home Assistant 2026.11.*




