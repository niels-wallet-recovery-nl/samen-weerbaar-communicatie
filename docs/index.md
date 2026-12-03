# Samen Weerbaar - Communicatie

## Waarom deze site?

Deze website heeft als doel om als draaiboek (template) te functioneren voor het opzetten van communicatie rond het Samen Weerbaar-project in jouw gemeente en wijk. De informatie die we hier delen is een voorbeeld van hoe we de communicatie in de gemeente Wageningen willen opzetten.

Het doel van deze webpagina is om praktische informatie te delen en te voorkomen dat elke gemeente en wijk het wiel opnieuw uitvindt. Dit document kun je opsplitsen in drie onderdelen:

1. Hoe zet je de communicatiestructuur op in je wijk en gemeente om aan de slag te kunnen (Signal-groepen)?

2. Hoe gebruik je MeshCore om te communiceren in noodgevallen: welke hardware, instellingen, naamconventies en best practices?

3. Wanneer gebruik je Signal-groepen en wanneer MeshCore?

## Wat is Samen Weerbaar ook al weer?

Het project Samen Weerbaar is afkomstig van [Vfonds](https://www.vfonds.nl/samenweerbaar), het nationale fonds voor vrede, vrijheid en veteranenzorg. Vanuit dit initiatief kunnen straten, clubs en gemeenschappen een subsidie aanvragen van €500 tot €7.500 om zich samen voor te bereiden op noodsituaties zoals stroomuitval, wateroverlast of het wegvallen van communicatie. Het doel is een weerbare samenleving die begint bij de basis: met een buurtnoodplan, oefendagen of wijkambassadeurs die zorgen dat mensen weten wie wat doet wanneer het erop aankomt. Zo vergroot lokale voorbereiding de veiligheid, draagt het bij aan sociale stabiliteit en beschermt het onze vrijheid en democratie. Het Samen Weerbaar-project wordt mede mogelijk gemaakt door subsidie van Vfonds en het Ministerie van Sociale Zaken en Werkgelegenheid.

## Samen Weerbaar: drie thema's

Binnen Samen Weerbaar zijn er drie thema's waar je je op kunt focussen binnen je wijk, maar waar je natuurlijk ook graag met anderen binnen de gemeente over wilt praten en informatie wilt delen. De drie thema's zijn:

1. **Communicatie:** *"Deze groep zet de communicatie op touw voor a) contact van en naar de gemeente en b) communicatie binnen de wijk voor noodgevallen. Hiervoor gebruiken we Signal, maar in noodgevallen MeshCore."*

2. **Voedsel & water:** *"Deze groep overlegt hoe in de gemeente en op wijkniveau ervoor gezorgd kan worden dat er voldoende noodvoorraden voor water en voedsel zijn."*

3. **Zorg:** *"Deze groep denkt na over hoe zorg voor wijkbewoners — en met name kwetsbare wijkbewoners — kan worden geboden in een noodsituatie."*

### Drie Signal-groepen, gemeentebreed

Voor elk van de drie thema's richten we een eigen chatgroep op. Wij raden hiervoor **Signal** aan, maar je kunt ook minder veilige alternatieven zoals Telegram of WhatsApp gebruiken. Niet alleen jouw wijk, maar ook jouw gemeente moet communicatiekanalen opzetten. In Wageningen zijn we begonnen met de volgende drie kanalen:

- Communicatie SamenWeerbaar [Wag]
- Zorg SamenWeerbaar [Wag]
- Voedsel-Water SamenWeerbaar [Wag]

Is je wijk actief genoeg, dan kun je voor alle drie de thema's een Signal-groep op wijkniveau opzetten. Zijn er maar een paar actieve leden, dan is waarschijnlijk één Signal-groep voor de wijk genoeg. Je kunt eventueel per bericht een # toevoegen, zodat mensen in je wijk weten of de informatie voor hen bedoeld is, bijvoorbeeld:

`#zorg #voedsel-water #communicatie`

### Maatschappelijke organisaties

Elke gemeente heeft een groot aantal maatschappelijke organisaties, zoals zorginstellingen, de bibliotheek en vrijwilligersverenigingen. Het is belangrijk dat de gemeente met deze organisaties communiceert en dat deze organisaties hun informatie delen in de specifieke groepen. Belangrijke informatie vanuit de drie subgroepen kan worden gedeeld tijdens wijkbijeenkomsten.

### Gebruik bestaande communicatiestructuren

Binnen Wageningen valt op dat wijken die al een buurt-app en groepsstructuur hebben het veel makkelijker vinden om **Samen Weerbaar** in hun wijk op te zetten. De reden is logisch. Als je in je wijk bestaande structuren hebt, dan:

1. Heb je **bestaande communicatiekanalen** om veel meer mensen in de wijk te bereiken. Gebruik deze bestaande structuren om mensen binnen te halen.

2. Heeft een wijk die al samenkomt — digitaal of fysiek — veel **meer cohesie** en hoeft dus niet bij nul te beginnen met het opzetten van sociale media en communicatiestructuren.

Organisaties zoals [LSA](https://www.lsabewoners.nl/) kunnen helpen om cohesie en buurtcirkels op te zetten in jouw wijk en geven veel andere nuttige cursussen.

## Projectvoorbeelden voor financiering

Niet alles hoeft gefinancierd te worden, maar hierbij wat voorbeelden van projecten die mensen hebben opgezet en waarvoor zij financiering hebben aangevraagd:

- [Vfonds | Samen Weerbaar Deurne Sint-Jozefparochie](https://www.vfonds.nl/nieuws/samen-weerbaar-deurne-sint-jozefparochie)
- [Vfonds | Samen Weerbaar Renkum Oefening](https://www.vfonds.nl/nieuws/samen-weerbaar-renkum-oefening)
- [Vfonds | Samen Weerbaar Westerhoven Noodsteunpunt](https://www.vfonds.nl/nieuws/samen-weerbaar-westerhoven-noodsteunpunt)
- [Vfonds | Praat met je straat: gewoon beginnen](https://www.vfonds.nl/nieuws/praat-met-je-straat-gewoon-beginnen)
- [Vfonds | Praat met je straat: keukentafels als motor](https://www.vfonds.nl/nieuws/praat-met-je-straat-keukentafels-als-motor)
- [Vfonds | Praat met je straat: betrek de hele buurt](https://www.vfonds.nl/nieuws/praat-met-je-straat-betrek-de-hele-buurt)



# MeshCore Handleiding

## Waarom MeshCore?

MeshCore is decentraal: er is geen provider, abonnement of centraal punt dat het netwerk kan uitvallen of blokkeren. De opzet is slim gecombineerd: gewone nodes praten rechtstreeks met elkaar, terwijl repeaters als centrale versterkers het berichtenverkeer overbruggen. Dat geeft een groot bereik en een stabiel netwerk tegelijk — valt een node weg, dan routen de berichten gewoon via andere repeaters; valt een repeater weg, dan zoeken pakketten automatisch een ander pad. Het netwerk is dus onafhankelijk van internet, bestand tegen uitval van individuele stations, en blijft werken waar mobiele infrastructuur het laat afweten.

Korte gids voor de officiële MeshCore-app (v1.50.0, sept. 2026, companion-firmware 1.18): verbinden, instellen, contacten, kanalen en repeaters. Gebaseerd op [nodakmesh.org/blog/meshcore-app-guide](https://nodakmesh.org/blog/meshcore-app-guide) en [localmesh.nl/meshcore-instellen](https://www.localmesh.nl/meshcore-instellen/) (NL-specifiek).

## 0. Benodigdheden (NL-installatie)

- **LoRa-radio apparaat** — MeshCore-compatibel, ter grootte van een luciferdoosje; vanaf ± €50 (AliExpress). Check vooraf of een USB-C-kabel wordt meegeleverd.
- **Smartphone** met Bluetooth (Android werkt het beste, iOS ook met enkele beperkingen). Internet is alleen nodig voor de app-download en firmware-updates.
- **USB-kabel + oplader/powerbank** — powerbank is handig voor onderweg of bij stroomuitval.
- **10–15 minuten** voor de eerste configuratie (daarna ± 5 minuten); opladen duurt 2–3 uur en kan tijdens andere stappen.

**Hoeveel apparaten?**

- **1:** genoeg om te starten — BLE companion aan je telefoon, peer-to-peer met anderen in de buurt.
- **2:** direct peer-to-peer óf één companion + één repeater voor vergroot bereik.
- **3+:** extra apparaten als repeater of room server; meer repeaters = groter en betrouwbaarder netwerk.

Begin met één apparaat, breid later uit met een repeater als je verder wilt reiken.

**Kosten:** firmware (companion, repeater, room server) is gratis en open source; de smartphone-app is gratis. Eén betaalde optie in de officiële app: **Remote Management** (± $8) — haalt de wachttimer weg bij beheer van repeaters via de radio. Desktop-builds zijn volledig unlocked.

## 1. Waar te krijgen

- **Mobiel:** gratis op Android (Google Play) en iOS/iPadOS (App Store).
- **Desktop:** macOS, Windows, Linux (volledig unlocked).
- **Web:** app.meshcore.nz (Chrome/Edge).
- De officiële app is closed source; de community-app **MeshCore Open** is het open-source alternatief.

## 2. Juiste firmware vooraf

De app praat alleen met **companion-firmware**. Repeater- en roomserver-firmware accepteren geen Bluetooth-verbinding met je telefoon.

Kies de companion-variant die past bij je verbinding:

- **BLE** — telefoon/tablet
- **USB** — computer of webapp via kabel
- **Wi-Fi** — op boards die dat ondersteunen (verbinding via TCP, poort 5000)

## 3. Verbinden met je node

1. Apparaat volledig opladen (LED geeft laadstatus), inschakelen; welkomstscherm/basismenu verschijnt.
2. App openen — zoekt automatisch naar apparaten in de buurt.
3. BLE-tab: kies je node in de lijst.
4. PIN invoeren als je telefoon erom vraagt.
5. USB of Wi-Fi: zelfde scherm, andere tab. Firmware ≥ 1.18 kan op sommige boards (o.a. Heltec V3/V4) Bluetooth én Wi-Fi tegelijk; app ≥ 1.50 heeft een Wi-Fi-instellingenscherm.

## 4. Eerste configuratie

1. Welkomstscherm → volgenden.
2. **Naam invoeren** — dit is publiek op de mesh: gebruik nooit je echte naam of adres.
3. **Radio-preset kiezen.** Nodes horen elkaar alleen op dezelfde combinatie van frequentie/bandwidth/spreading factor:

| Regio          | Preset                  | Instellingen                                        |
| -------------- | ----------------------- | --------------------------------------------------- |
| **Nederland**  | "Nederland" (in de app) | zie.LocalMesh-parameterdetails                      |
| VS             | USA                     | 910.525 MHz, 62.5 kHz, SF7, CR5                     |
| Canada         | Canada                  | 910.525 MHz, 62.5 kHz, SF7, CR5, 3-byte path hashes |
| Meeste EU + VK | EU/UK (Narrow)          | 869.618 MHz, 62.5 kHz, SF8, CR8                     |

> **Belangrijk (NL):** kies in de app de preset **"Nederland"** — verkeerde preset is dé #1 beginnersfout en betekent dat je niemand ziet. Let op: de presets EU/UK Narrow en "Nederland" verschillen tussen bronnen (nodakmesh noemt SF8/CR8 voor EU; LocalMesh noemt SF7/CR5 voor haar NL-configuratie). Twijfel je, match dan expliciet met wat je lokale repeaters voeren.

Via *Show Advanced Settings* handmatig invoeren. Kernparameters voor NL, automatisch goed gezet door de NL-preset:

- **BW (bandwidth):** 62.5 — smallere band geeft beter bereik, lagere datasnelheid.
- **SF (spreading factor):** hogere SF = verder bereik maar langzamer.
- **CR (coding rate):** hogere CR = betere foutcorrectie, meer overhead.

## 5. Adverts: vindbaar worden

Nodes kondigen zich niet constant aan; ze sturen een **advert** (naam + public key). Via het signaal-icoon bovenaan:

- **Advert • Zero Hop** — alleen nodes in direct bereik.
- **Advert • Flood Routed** — via repeaters over de hele mesh.
- **Advert • To Clipboard** — kopieert je advert om direct te delen.

Na eerste configuratie: stuur een flood advert zodat de mesh je kent. Repeaters zenden hun adverts (naam, locatie, publieke sleutel) automatisch uit.

## 6. Contacten

Tabbladen onderaan: **Contacts, Channels, Map**. Instellingen via het tandwiel; de rest staat achter ⋮ (*Disconnect, Add Contact, Add Channel, Discover Contacts, My Contact Code, Internet Map, Tools, About*).

- Elk gehoord advert kan een contact worden; vier typen: companion, repeater (toren-icoon), room server, sensor.
- Per contact zie je tijdstip van laatste advert en of die via flood kwam.
- **Discover Contacts** toont recente adverts om handmatig toe te voegen.
- Na installatie kom je automatisch in het **Public-kanaal** terecht, waar je andere gebruikers ziet.

## 7. Kanalen

Drie soorten — let op privacy:

- **Public** — standaardkanaal, vaste gepubliceerde key, iedereen kan meelezen.
- **Hashtag** (`#naam`) — key afgeleid van de naam; wie de naam kent kan meelezen. Voor communities, niet voor geheimen.
- **Private** — random secret key (slot-icoon); leesbaar alleen voor wie de key/QR-code krijgt.

Toetreden: menu → **Add Channel** → naam (hashtag) of key invoeren.

Kanaalberichten flooden altijd over de hele mesh; de app toont hoe vaak je bericht is herhaald, met resend-knop bij nul herhalingen.

## 8. Directe berichten

End-to-end versleuteld tussen twee nodes, en zuiniger met luchttijd:

1. Eerste bericht floodeert de mesh om de bestemming te vinden.
2. De delivery report bevat het gevolgde pad.
3. Verdere berichten gaan **direct** over dat pad (veel minder airtime).

Opties: lang-drukken op *Send* kiest direct/flood per bericht; de automatische flood-fallback bij mislukking is aan te zetten/uit. Blijft het misgaan met één contact: **pad resetten** in de contactinstellingen.

Berichtlimiet: 150 tekens.

## 9. Repeaters en room servers beheren

Beheer gaat via de app **door je companion heen, over de radio** — open het repeater-contact en log in:

- **Admin-login:** volledige controle. Standaard wachtwoord: `password` — direct wijzigen op elke node die je neerzet.
- **Room server guest-login:** lezen + posten voor leden. Standaard: `hello`.

Inlogknop toont de methode (bijv. *Log In • Flood*); lang-drukken schakelt tussen flood en direct — handig voor nodes verder weg. Wachtwoorden: max 15 tekens, onthouden mogelijk.

Na login drie tabs: **Status, Command Line, Settings**. Zonder Remote Management-koop zit er een korte wachttijd per sessie.

Met companion-firmware ≥ 1.18 heeft je eigen companion ook een command line (onder Settings) en kan een contact Remote-CLI-recht krijgen — verleen dat alleen aan mensen die je volledig vertrouwt: zij kunnen je radio-instellingen wijzigen en je node herstarten.

Repeater-doorsturen regelt MeshCore automatisch; er is op de repeaterpagina geen aparte doorstuurinstelling nodig.

## 10. Instellingen die ertoe doen

- **Path hash-grootte:** 1 byte houden tot de meeste repeaters in de buurt firmware ≥ 1.14 draaien; grotere hashes (2–3 byte) zijn voor grote meshes, maar oudere repeaters laten die pakketten geruisloos vallen.
- **Zendvermogen:** instelbaar in de app; sommige boards (Heltec V4, Station G2) hebben eigen limieten — check eerst je board.
- **Telemetry/machtigingen:** bepaal welke contacten je batterij, locatie en sensorgegevens mogen opvragen.
- **Backups:** *Export Config* bewaart identity key, contacten en kanalen; *Import Config* herstelt ze. Altijd exporteren **vóór** reflashing. Het bestand bevat je private key — behandel het als een wachtwoord.

## 11. Tips voor beginners (NL)

- **Laad volledig op** — de eerste keer loopt de batterij sneller leeg.
- **Test buiten** — LoRa werkt het best buiten; muren en metaal verzwakken het signaal aanzienlijk.
- **Check de kaart** — de LocalMesh-kaart toont waar gebruikers en repeaters in je buurt zitten.
- **Join de community** — de LocalMesh-Discord voor hulp, tips en vragen.
- **Gebruik standaardinstellingen** — die werken in 99% van de gevallen.
- **Update regelmatig** — check af en toe op firmware-updates.

## 12. Veelgemaakte fouten

- ❌ **Verkeerde preset** — je moet "Nederland" kiezen, anders zit je op het verkeerde netwerk. #1 beginnersfout.
- ❌ **Binnen testen** — ga naar buiten, bij voorkeur op een hoge plek.
- Zie je niemand? Dan zit je mogelijk te ver van andere gebruikers: check de kaart, ga naar buiten, of plaats zelf een repeater.

## 13. Veelvoorkomende problemen

| Probleem                                 | Oplossing                                                                                                                         |
| ---------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| Niemand in Contacts                      | Preset matcht lokaal? Flood advert sturen; rustige meshes doen er tijd over doen; verkeerde node-klok blokkeert ook zichtbaarheid |
| Kan repeater niet via Bluetooth bereiken | Normaal: repeater-firmware praat niet met telefoons; log in via een companion                                                     |
| Nieuwe mensen kunnen mij niet bereiken   | Contactenlijst zit vol: oude contacten verwijderen of auto-add beperken                                                           |
| Berichten naar één persoon falen steeds  | Pad van dat contact resetten en opnieuw sturen                                                                                    |
| Geen andere gebruikers gezien (NL)       | Check de LocalMesh-kaart, ga naar buiten (hoog), of plaats een repeater voor meer bereik                                          |
