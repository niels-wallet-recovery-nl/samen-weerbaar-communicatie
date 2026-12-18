# Samen Weerbaar - Communicatie

## Waarom deze site?

Deze website heeft als doel om als draaiboek te dienen voor het opzetten van communicatie rond het Samen Weerbaar-project. De informatie die we hier delen is een voorbeeld van hoe we de communicatie in de gemeente Wageningen willen opzetten en in de verschillende wijken.
Alles op deze website mag gebruikt en gedeeld worden zonder beperkingen (Apache V2 license).

Het doel is om praktische informatie te delen en te voorkomen dat elke gemeente en wijk het wiel opnieuw moet uitvinden. De opzet van dit document is als volgt: 

1. Communicatiestructuur opzetten ***gemeente breed*** en op ***wijk niveau*** met (Signal > Telegram > WhatsApp) groepen.

2. Communicatie opzetten voor noodgevallen met MeshCore: *hoe begin je, welke hardware, instellingen, naamconventies, #channels en groepen*?

3. Wanneer gebruik je Signal-groepen en wanneer MeshCore?

## Wat is Samen Weerbaar?

Het project Samen Weerbaar is afkomstig van [Vfonds](https://www.vfonds.nl/samenweerbaar), het nationale fonds voor vrede, vrijheid en veteranenzorg. Vanuit dit initiatief kunnen straten, clubs en gemeenschappen een subsidie aanvragen van €500 tot €7.500 om zich samen voor te bereiden op noodsituaties zoals stroomuitval, wateroverlast of het wegvallen van communicatie. Het doel is een weerbare samenleving die begint bij de basis: met een buurtnoodplan, oefendagen of wijkambassadeurs die zorgen dat mensen weten wie wat doet wanneer het erop aankomt. Zo vergroot lokale voorbereiding de veiligheid, draagt het bij aan sociale stabiliteit en beschermt het onze vrijheid en democratie. Het Samen Weerbaar-project wordt mede mogelijk gemaakt door subsidie van Vfonds en het Ministerie van Sociale Zaken en Werkgelegenheid.  
Het doel is dus dat burgers "bottom-up" weerbaarheid opzetten in de wijk. Echter, informatie van de gemeente en het delen van kennis betekent dat er ook een "top-down" structuur moet bestaan om informatie te delen tussen buurten en vanuit de gemeente.

## Samen Weerbaar: drie thema's

Binnen Samen Weerbaar zijn er drie thema's waar jij je binnen je wijk op kan focussen. Echter, je wil natuurlijk ook graag met anderen binnen de gemeente over deze onderwerpen praten en informatie delen. De drie thema's zijn:

1. **Communicatie:** *"Deze groep zet de communicatie op touw voor a) contact van en naar de gemeente en b) communicatie binnen de wijk voor noodgevallen. Hiervoor gebruiken we Signal, maar in noodgevallen MeshCore."*

2. **Voedsel & water:** *"Deze groep overlegt hoe in de gemeente en op wijkniveau ervoor gezorgd kan worden dat er voldoende noodvoorraden voor water en voedsel zijn."*

3. **Zorg:** *"Deze groep denkt na over hoe zorg voor wijkbewoners — en met name kwetsbare wijkbewoners — kan worden geboden in een noodsituatie."*

### Drie Signal-groepen, gemeentebreed

Voor elk van de drie thema's richten we een eigen chatgroep op gemeentebreed niveau. 

- Communicatie SamenWeerbaar [Wag]
- Zorg SamenWeerbaar [Wag]
- Voedsel-Water SamenWeerbaar [Wag]

Is je wijk actief genoeg, dan kun je voor elk thema ook een Signal-groep op wijkniveau opzetten en aparte bijeenkomsten organiseren. Zijn er maar een paar actieve leden, dan is waarschijnlijk één Signal-groep voor de wijk genoeg. Je kunt eventueel per bericht een #`onderwerp` toevoegen, zodat mensen in je wijk weten of de informatie bij hun specifieke interesse aansluit:
`#zorg #voedsel-water #communicatie`

![Illustratie hoe mesh core werkt](img/communicatie-gemeente-wijk-niveau.png)

### Gebruik Maatschappelijke organisaties!

Elke gemeente heeft een groot aantal maatschappelijke organisaties, zoals zorginstellingen, de bibliotheek en vrijwilligersverenigingen. Het is belangrijk dat de gemeente met deze organisaties communiceert en dat deze organisaties hun informatie delen in de specifieke groepen. Belangrijke informatie vanuit de drie subgroepen kan worden gedeeld tijdens wijkbijeenkomsten.

### Gebruik bestaande communicatiestructuren

Binnen Wageningen valt op dat wijken die al een buurt-app en groepsstructuur hebben het veel makkelijker vinden om **Samen Weerbaar** in hun wijk op te zetten. De reden is logisch. Als je in je wijk bestaande structuren hebt, dan:

1. Heb je **bestaande communicatiekanalen** om veel meer mensen in de wijk te bereiken. Gebruik deze bestaande structuren om mensen te bereiken.

2. Een wijk die al met regelmaat samenkomt — digitaal of fysiek — heeft **meer cohesie**. Als je dit niet hebt moet er dus eerst cohesie worden gecreëerd.
   Organisaties zoals [LSA](https://www.lsabewoners.nl/) en [Solidez](https://solidez.nl/) kunnen helpen om cohesie en buurtcirkels op te zetten in jouw wijk. Ze geven nuttige cursussen en delen hun ervaring.

## Projectvoorbeelden voor financiering

Niet alles hoeft gefinancierd te worden, maar hierbij wat voorbeelden van projecten die mensen hebben opgezet en waarvoor zij financiering hebben aangevraagd:

- [Vfonds | Samen Weerbaar Deurne Sint-Jozefparochie](https://www.vfonds.nl/nieuws/samen-weerbaar-deurne-sint-jozefparochie)
- [Vfonds | Samen Weerbaar Renkum Oefening](https://www.vfonds.nl/nieuws/samen-weerbaar-renkum-oefening)
- [Vfonds | Samen Weerbaar Westerhoven Noodsteunpunt](https://www.vfonds.nl/nieuws/samen-weerbaar-westerhoven-noodsteunpunt)
- [Vfonds | Praat met je straat: gewoon beginnen](https://www.vfonds.nl/nieuws/praat-met-je-straat-gewoon-beginnen)
- [Vfonds | Praat met je straat: keukentafels als motor](https://www.vfonds.nl/nieuws/praat-met-je-straat-keukentafels-als-motor)
- [Vfonds | Praat met je straat: betrek de hele buurt](https://www.vfonds.nl/nieuws/praat-met-je-straat-betrek-de-hele-buurt)

## MeshCore Handleiding

[Link to English manual](https://files.liamcottle.net/MeshCore/Documentation/MeshCore_Quick_Start_Guide.pdf) For Dutch, continue reading.

### Wat is MeshCore?

Een decentraal communicatienetwerk op basis van het LoRa-radioprotocol (Long Range). Het verzendt korte tekstberichten via de 868 MHz-band, geen foto's, video of spraak, over lange afstanden met zeer laag stroomverbruik. Het netwerk is zelforganiserend: berichten hoppen van node naar node. Er zijn drie rollen:

* Companions: gewone nodes die rechtstreeks met elkaar praten
* Repeaters: versterkers die berichten over grotere afstanden doorgeven
* Room servers: nodes voor groepschats

![Illustratie hoe mesh core werkt](img/mesh-core-illustration.png)

### Waarom MeshCore?

* Censuur- en storingsbestendig: geen provider, geen centraal punt om te blokkeren of plat te leggen
* Stabiel en robuust: vallen nodes weg, dan worden berichten automatisch via andere nodes verstuurd
* Bereik: direct bereik tot 7 kilometer zonder obstakels, via repeaters (hops) kun je vele honderden kilometers overbruggen

Hoe je een room server voor jouw wijk opzet, behandelen we later.

### Hoe begin je met MeshCore?

- Een **LoRa-radio apparaat** 📟: een MeshCore-compatibel apparaatje genaamd een "**companion**" dat over Bluetooth kan praten met je mobiele telefoon. Deze kosten €50 tot €100, afhankelijk van het model.
- **Smartphone** :iphone: met Bluetooth (Android werkt het beste, iOS met enkele beperkingen). Vergeet niet alvast de "**MeshCore App**" te downloaden in de App Store van je telefoon. Internet is alleen nodig voor de app-download en firmware-updates.
- **USB-kabel + oplader/powerbank**. Een powerbank is handig voor onderweg of bij stroomuitval.
- Je hebt **10–15 minuten** tijd nodig voor de eerste configuratie; opladen duurt 2–3 uur. Je kunt ook een kant-en-klare companion node bestellen die al goed is ingesteld; scroll omlaag naar de hardware-adviezen.

Wij adviseren om simpel te beginnen met één apparaat; breid later uit met een repeater als je het bereik in jouw wijk of stad wil verbeteren. Kijk eerst of er niet al genoeg repeaters zijn.

### Hardware-advies: drie companions

Alle onderstaande apparaten draaien op de Nordic nRF52840-chip. Die trekt bij het
luisteren een fractie van de stroom van een ESP32 (bv. Heltec V4): verwacht
dagen tot weken batterijduur tegenover ongeveer één dag. Alle drie werken ze
direct als companion via Bluetooth met de MeshCore-app.

⚠️**Koop altijd de 868 MHz-versie** — de 915 MHz-variant (VS) mag in Europa niet gebruikt worden.  

1. **Seeed Wio Tracker L1 Pro** — de alleskunner.
   nRF52840, ingebouwde accu van 2000 mAh, GPS, OLED-scherm en joystick.
   Complete, kant-en-klare companion die kant-en-klaar uit de doos komt.
   [Koop hier](https://shopiot.eu/products/seeed-studio-wio-tracker-l1-pro-meshtastic-oled-casing)


2. **Seeed SenseCAP Card Tracker T1000-E** — de paspoortbroekjes-versie.
   Creditcardformaat, waterdicht (IP65), GPS, kant-en-klaar en goedkoopst van
   de drie. Officieel verkrijgbaar als MeshCore-editie.
   [Koop hier](https://www.seeedstudio.com/SenseCAP-Card-Tracker-T1000-E-for-MeshCore-p-7048.html)
   
3. **LILYGO T-Echo Plus** — de marathonloper.
   nRF52840 met e-paperscherm (verbruikt bijna geen stroom), GPS, bewegingssensor
   en een accu van 2400 mAh. Ideaal als je een node dagenlang in je tas wil
   meedragen zonder opladen.
   [Koop hier](https://www.berrybase.de/lilygo-t-echo-plus-lora-868mhz-nrf52840-l76k-gnss-bewegungssensor-e-paper-1-54-zoll-2400mah)

Twijfel je? Begin met de Wio Tracker L1 Pro: beste balans tussen prijs,
accucapaciteit en gebruiksgemak. Voor kinderen of niet-technische buren is de
T1000-E de laagste drempel.
![Hardware advies beste mesh core companion nodes](img/mesh-core-hardware-advies.png)

#### 1. Hoe verbind je met je Mesh Core companion?

- **Mobiel:** gratis op Android (Google Play) en iOS/iPadOS (App Store).
- **Desktop:** macOS, Windows, Linux (volledig unlocked).
- **Web:** app.meshcore.nz (Chrome/Edge).
- De officiële app is closed source; de community-app **MeshCore Open** is het open-source alternatief. Moet je nog firmware op je companion node zetten, dan kan dat via de [MeshCore flasher](https://meshcore.io/flasher).


1. Apparaat volledig opladen (LED geeft laadstatus), inschakelen; welkomsscherm/basismenu verschijnt.
2. App openen — zoekt automatisch naar apparaten in de buurt.
3. BLE-tab: kies je node in de lijst.
4. PIN invoeren als je telefoon erom vraagt.
5. USB of Wi-Fi: zelfde scherm, andere tab.

#### 2. Configuratie

1. Welkomstscherm → volgende.
2. **Naam invoeren** — dit is publiek op de mesh: gebruik nooit je echte naam of adres. Een goed voorbeeld van een naam om je locatie ongeveer herkenbaar te maken LAND-STAd-WIJK-Naam, e.g. `NL-WAG-KO-Alice`
3. **Radio-preset kiezen.** Nodes horen elkaar alleen op dezelfde combinatie van frequentie/bandwidth/spreading factor:

| Regio                                            | Preset                               | Instellingen                                        |
| ------------------------------------------------ | ------------------------------------ | --------------------------------------------------- |
| <mark>Nederland, meeste EU-landen en VK </mark>  | <mark>"Nederland" (in de app)</mark> | <mark>869.618 MHz, 62.5 kHz, SF8, CR8</mark>        |
| VS                                               | USA                                  | 910.525 MHz, 62.5 kHz, SF7, CR5                     |
| Canada                                           | Canada                               | 910.525 MHz, 62.5 kHz, SF7, CR5, 3-byte path hashes |

> **Belangrijk (NL):** kies in de app de preset **"Nederland"** — verkeerde preset is dé #1 beginnersfout en betekent dat je niemand ziet!

Via *Show Advanced Settings* handmatig invoeren. Parameters voor NL, automatisch goed gezet door de NL-preset:

- **BW (bandwidth):** 62.5 — smallere band geeft beter bereik, lagere datasnelheid.
- **SF (spreading factor):** hogere SF = verder bereik maar langzamer.
- **CR (coding rate):** hogere CR = betere foutcorrectie, meer overhead.

#### 3. Adverts: vindbaar worden
Meestal kondigt een node zich na instellen aan. Dat werkt zo.
Nodes kondigen zich niet constant aan; ze sturen een **advert** (naam + public key). Via het signaal-icoon bovenaan:

- **Advert • Zero Hop** — alleen nodes in direct bereik.
- **Advert • Flood Routed** — via repeaters over de hele mesh.
- **Advert • To Clipboard** — kopieert je advert om direct te delen.

Na de eerste configuratie wordt automatisch een flood advert verstuurd, zodat de mesh jouw companion node leert kennen. Repeaters zenden hun adverts (naam, locatie, publieke sleutel) automatisch uit.

#### 3. Contacten

Tabbladen onderaan: **Contacts, Channels, Map**. Instellingen via het tandwiel; de rest staat achter ⋮ (*Disconnect, Add Contact, Add Channel, Discover Contacts, My Contact Code, Internet Map, Tools, About*).

- Elk gehoord advert kan een contact worden; vier typen: companion, repeater (toren-icoon), room server, sensor.
- Per contact zie je het tijdstip van de laatste advert en of die via flood kwam.
- **Discover Contacts** toont recente adverts om handmatig toe te voegen.
- Na installatie kom je automatisch in het **Public-kanaal** terecht, waar je andere gebruikers ziet.

#### 4. Kanalen

Drie soorten — let op privacy:

- **Public** — standaardkanaal, vaste gepubliceerde key, iedereen kan meelezen. Alleen handig om even te testen of je companion node het doet. Als je openbare groepen in jouw gemeente ziet: het standaardwachtwoord om bij een openbare groep te komen is `hello`🙂.
- **Hashtag** (`#naam`) — key afgeleid van de naam; wie de naam kent kan meelezen. Voor communities, niet voor geheimen. Belangrijke hashtagkanalen om toe te voegen zijn `#` en `#wageningen`.
- **Private** — random secret key (slot-icoon); leesbaar alleen voor wie de key/QR-code krijgt.

Toetreden: menu → **Add Channel** → naam (hashtag) of key invoeren.

Kanaalberichten flooden altijd over de hele mesh; de app toont hoe vaak je bericht is herhaald, met resend-knop bij nul herhalingen.

#### 5. Directe berichten

End-to-end versleuteld tussen twee nodes:

1. Eerste bericht `flood`t de mesh om de bestemming te vinden.
2. De delivery report bevat het gevolgde pad.
3. Verdere berichten gaan **direct** over dat pad (veel minder airtime).

Opties: lang-drukken op *Send* kiest direct/flood per bericht; de automatische flood-fallback bij mislukking is aan te zetten/uit. Blijft het misgaan met één contact: **pad resetten** in de contactinstellingen.

Berichtlimiet: 150 tekens.

#### 6. Repeaters en room servers beheren

Beheer gaat via de app **door je companion heen, over de radio** — open het repeater-contact en log in:

- **Admin-login:** volledige controle. Standaardwachtwoord: `password` — direct wijzigen op elke node die je neerzet.
- **Room server guest-login:** lezen + posten voor leden. Standaard: `hello`.

Inlogknop toont de methode (bijv. *Log In • Flood*); lang-drukken schakelt tussen flood en direct — handig voor nodes die verder weg zijn. Wachtwoorden: max 15 tekens, automatisch onthouden mogelijk.

Na login drie tabs: **Status, Command Line, Settings**. Zonder Remote Management-knoop zit er een korte wachttijd per sessie.

Met companion-firmware ≥ 1.18 heeft je eigen companion ook een command line (onder Settings) en kan een contact Remote-CLI-recht krijgen — verleen deze rechten alleen aan mensen die je volledig vertrouwt: zij kunnen je radio-instellingen wijzigen en je node herstarten.

Repeater-doorsturen regelt MeshCore automatisch; er is op de repeaterpagina geen aparte doorstuurinstelling nodig.

#### 7 Instellingen die ertoe doen

- **Path hash-grootte:** 1 byte houden tot de meeste repeaters in de buurt firmware ≥ 1.14 draaien; grotere hashes (2–3 byte) zijn voor grote meshes, maar oudere repeaters laten die pakketten geruisloos vallen.
- **Zendvermogen:** instelbaar in de app; sommige boards (Heltec V4, Station G2) hebben eigen limieten — check eerst je board.
- **Telemetry/machtigingen:** bepaal welke contacten je batterij, locatie en sensorgegevens mogen opvragen.
- **Backups:** *Export Config* bewaart identity key, contacten en kanalen; *Import Config* herstelt ze. Altijd exporteren **vóór** reflashing. Het bestand bevat je private key — behandel het als een wachtwoord.

#### 8. Tips

- **Laad volledig op** — de eerste keer loopt de batterij sneller leeg.
- **Test buiten** — LoRa werkt het best buiten; muren en metaal verzwakken het signaal aanzienlijk.
- **Check de kaart** — de LocalMesh-kaart toont waar gebruikers en repeaters in je buurt zitten.
- **Join de community** — de LocalMesh-Discord voor hulp, tips en vragen.
- **Gebruik standaardinstellingen** — die werken in 99% van de gevallen.
- **Update regelmatig** — check af en toe op firmware-updates.

#### 9. Veelgemaakte fouten

- ❌ **Verkeerde preset** — je moet "Nederland" kiezen, anders zit je op het verkeerde netwerk. #1 beginnersfout.
- ❌ **Binnen testen** — ga naar buiten, bij voorkeur op een hoge plek.
- Zie je niemand? Dan zit je mogelijk te ver van andere gebruikers: check de kaart, ga naar buiten, of plaats zelf een repeater.


| Probleem                                                                                                                                                        | Oplossing                                                                                                                         |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| Niemand in Contacts                                                                                                                                             | Preset matcht lokaal? Flood advert sturen; rustige meshes doen er langer over; verkeerde node-klok blokkeert ook zichtbaarheid     |
| Kan repeater niet via Bluetooth bereiken                                                                                                                        | Normaal: repeater-firmware praat niet met telefoons; log in via een companion                                                     |
| Nieuwe mensen kunnen mij niet bereiken                                                                                                                          | Contactenlijst zit vol: oude contacten verwijderen of auto-add beperken                                                           |
| Berichten naar één persoon falen steeds                                                                                                                         | Pad van dat contact resetten en opnieuw sturen                                                                                    |
| Geen andere gebruikers gezien (NL)                                                                                                                              | Check de LocalMesh-kaart, ga naar buiten (hoog), of plaats een repeater voor meer bereik                                          |

## Wanneer gebruik je Signal en wanneer MeshCore?

Voor de dagelijkse gang van zaken kan je gewoon de chatgroep gebruiken:
leren van elkaar, workshops delen, mededelingen doen. Ook voor een "droge oefening" volstaan de chatgroep en gewone telefoons.

Wil je een "natte oefening" doen, dus een noodsituatie echt simuleren zonder stroom en zonder mobiel netwerk, dan oefen je met de MeshCore
companion nodes. Zo ervaren deelnemers hoe het is om berichten te sturen zonder internet of bereik. Dit kan je oefenen door de mobiele telefoons op "vliegtuig mode" te zetten, dan handmatig bluetooth aan te zetten. Dan heb je goede simulatie.

Vergeet niet om vooraf een room server op te zetten, of om elkaars contactgegevens te delen!
