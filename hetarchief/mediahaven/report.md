# Mediahaven: briefing voor veld- en recordtypemapping

Gebruik deze briefing om de voorgestelde Mediahaven-configuratie en RDF-export te implementeren. Veldnamen, recordtypen en RDF-resources beschrijven verschillende lagen: een hernoeming alleen volstaat niet voor een correcte export.

## Leeswijzer

| Bestand | Gebruik |
| --- | --- |
| [FieldTypes.csv](FieldTypes.csv) | 50 velddefinities binnen aangepaste veldtypen, met voorgestelde namen, typen en exportinstructies. |
| [RecordTypes.csv](RecordTypes.csv) | 66 bronvelden en één voorgestelde aanvullende eigenaarregel voor Carrier. Configureer die aanvullende regel vóór gebruik; ze bewijst geen bestaande eigenaarsdata. |
| [RecordTypeMappings.csv](RecordTypeMappings.csv) | 13 recordtypemappings. Kies voorwaardelijke bestemmingen op basis van de inhoud en betekenis van het record. |
| [NativeFieldtypes.csv](NativeFieldtypes.csv) | Inventaris van native veldtypen; deze lijst is niet volledig. Zie R12 voor ontbrekende typen. |

| Kolom | Betekenis |
| --- | --- |
| `SuggestedCustomFieldType` | Voorgestelde naam van het omvattende aangepaste veldtype. |
| `SuggestedField` | Voorgestelde Mediahaven-veldnaam. Binnen aangepaste typen staan ongekwalificeerde namen; recordvelden behouden `Dynamic.ha_` of een expliciet extern namespaceprefix. |
| `SuggestedFieldType` | Voorgesteld opslagtype. Definieer nieuwe typen vóór gebruik. Een leeg relationeel type vereist de native relatieconfiguratie. |
| `SuggestedRecordType` | Voorgesteld implementatietype; dit is geen RDF-klasse-IRI. Een `\|` scheidt alternatieven die op basis van de bron gekozen worden. |
| `TargetTerm` | Exact RDF-doelpredicaat, of `rdf:langString` voor taalsleutels. Een lege cel geeft geen rechtstreeks ondersteunde mapping aan. |
| `RenameStatus` | `KEEP`: behoud de naam. `RENAME`: hernoem het veld of type. `CHANGE`: pas ook structuur, waarden, datatype, onderwerp of configuratie aan. `REVIEW`: los de vermelde onzekerheid op vóór automatische omzetting. |
| `ReportRefs` | Verwijzingen naar de uitvoeringsinstructies R01–R12 hieronder. |
| `MigrationNotes`, `RecordTypeMappingNotes` | Handelingen, voorwaarden en uitzonderingen per rij. |
| `Opmerking`, `Opmerkingen` | Bronnotities. Bij afwijkingen van het doelmodel gelden de expliciete exportinstructies; zie bijvoorbeeld de verplichte eenheidcode in R05. |

- Behoud de technische kolommen, codes, resource-identiteiten en rijvolgorde. Pas de voorgestelde configuratie en export afzonderlijk toe.
- Lees met puntkomma’s gescheiden veld- en typesuggesties als splitsingen of alternatieven volgens de notitie, niet als één veldnaam.
- Vergelijk voor spreadsheetopmaak `SuggestedCustomFieldType` met `Kolom 1`, `SuggestedField` met `Veld` en `SuggestedFieldType` met `FieldType`. De CSV-waarden bevatten geen opmaakmarkeringen.
- Behandel ook bij `KEEP` en `RENAME` de recordtypering, RDF-export en bijbehorende controles. Ontbrekende bronwaarden rechtvaardigen geen verzonnen waarden of resource-typen.

## Uitvoeringsinstructies

### R01 — Scheid inhoud, representatie en fysieke drager

| Huidig recordtype | RDF-bestemming en voorwaarde |
| --- | --- |
| `Video`, `Audio`, `Film`, `DVD`, `DVDChapter` | `ha:Recording`, met respectievelijk video-, audio-, film-content-, dvd-content- of dvd-chapter-classificatie. |
| `NewspaperIssue`, `NewspaperIssuePage` | `ha:WrittenWork`, met newspaper-issue- of newspaper-issue-page-classificatie. De krantenreeks blijft `ha:Newspaper`. |
| `Image` | `ha:Recording` voor opgenomen beelden, `ha:WrittenWork` voor passende publicaties, anders `premis:IntellectualEntity`. Behoud still-image-classificatie. |
| `2DArtwork`, `3DArtwork` | Typeer op basis van de inhoud; behoud material-artwork en de twee- of driedimensionale classificatie. Modelleer de fysieke verschijningsvorm afzonderlijk. |
| `DigitalReproduction` | Gebruik `ha:DigitalRepresentation` als het record daadwerkelijk een digitale representatie beschrijft. Houd bestanden en intellectuele inhoud afzonderlijk. |
| `Carrier` | Gebruik `ha:CarrierRepresentation` als het record een dragerrepresentatie beschrijft. Houd geneste `PhysicalCarrierField`-resources afzonderlijk. |
| `File` | Gebruik `premis:File` als het record een bestand beschrijft. |

- Behoud bestaande resource-identiteiten. Maak afzonderlijke resources voor de fysieke verschijningsvorm waar dat nodig is.
- Kies `ha:FilmCarrierRepresentation` voor analoge film, `ha:AudiovisualAndPhotoCarrierRepresentation` voor niet-filmmateriaal met audio, video of foto’s en `ha:WrittenWorkCarrierRepresentation` voor gebonden of ongebonden tekst- of beeldmateriaal. Gebruik de generieke klasse als geen subtype aantoonbaar past.
- Gebruik classificatieconcepten uit het schema `https://data.hetarchief.be/id/object-type`, met `skos:inScheme`. Vorm nieuwe concept-IRI’s als schema-IRI plus `/` en concept-ID; hergebruik bestaande concepten waar ze de betekenis volledig dekken. Behoud oorspronkelijke labels en onderscheidingen.
- Gebruik `Dynamic.ha_format` alleen als onderbouwde aanwijzing voor classificatie. `ha:hasFormat` is uitsluitend een bestand-naar-`ha:FileFormat`-relatie. Behoud `ha:hasObjectType` afzonderlijk als stringeigenschap.
- Zet `artform` om naar SKOS-classificaties op de dragerrepresentatie. Splits `artMedium` in materiaal op de fysieke drager en aanvullende classificaties op de dragerrepresentatie. Behoud meertalige formuleringen en voeg classificaties samen zonder bestaande waarden te overschrijven.
- Plaats fysieke afmetingen op de `ha:PhysicalCarrier` die via `premis:storedAt` met de dragerrepresentatie is verbonden. Behoud pagina-aantallen op het geschreven werk of zijn dragerrepresentatie volgens wat geteld is.
- Behoud omroepen en castvermeldingen op opnamen. Behoud eerste publicatie- of uitzenddatums op geschreven werken, opnamen en digitale representaties. Registreer andere contexten zonder aantoonbaar ondersteund subtype als uitzondering.
- Behoud eigenaars onder `ha:hasOwner` op intellectuele entiteiten én dragerrepresentaties, met behoud van beide onderwerpen. Houd rechthebbenden onder `ha:hasRightsHolder` afzonderlijk.
- Configureer de aanvullende eigenaarregel voor Carrier met cardinaliteit `0..*`. Exporteer die eigenaar op de dragerrepresentatie, afzonderlijk van de fysieke drager.

### R02 — Behoud identificaties en lokale metadata

- Behoud `IdentifierField` voor gestructureerde `ha:LocalIdentifier`-resources. Hernoem de inkomende relatie naar `ha:hasLocalIdentifier` en behoud resource-identiteit, exacte `rdf:value`-string, toekennende organisatie en status.
- Behoud de expliciet geselecteerde primaire resource onder `ha:hasPrimaryLocalIdentifier` én de algemene lokale-identificatierelatie. Overeenkomende strings bewijzen geen gedeelde identiteit of primaire status.
- Behoud gewone identificatiestrings in ThingField, CollectionField en PhysicalCarrierField onder `ha:hasIdentifier`, inclusief voorloopnullen.
- Exporteer de geselecteerde identificatieklasse via `rdf:type`. Lever voor iedere geselecteerde klasse een definitie met `rdfs:subClassOf ha:LocalIdentifier` en behoud de bestaande klasse-IRI. Voeg expliciete `ha:LocalIdentifier`-typering toe voor afnemers zonder inferentie.
- Definieer de voorgestelde `ha:hasAssigningOrganization` als objecteigenschap met domein `ha:LocalIdentifier` en bereik `ha:Organization`. Voeg een SHACL-controle op organisatie-IRI’s toe. Deze eigenschap is nog niet gedeclareerd.
- Map broncode `local` op de organisatie-IRI van de betrokken contentpartner en `meemoo` op die van meemoo. Registreer ontbrekende partnercontext als uitzondering. Behoud EnumField en cardinaliteit `1..1` voor opslag; exporteer organisatie-IRI’s en bewaar de codes in de herkomstgegevens.
- Exporteer `ha:hasIdentifierStatus` als `xsd:string`: `active` betekent actief, `inactive` tijdelijk niet gebruikt en `deprecated` niet meer gebruiken. De eigenschap is gedeclareerd; SHACL staat nul of één waarde toe. Behoud de strengere implementatiecardinaliteit `1..1` en de bestaande codes.
- Behoud `Administrative.ExternalId` als exacte `ha:hasIdentifier` van de beschreven archiefresource. Houd MediahavenRecord- en MediahavenFragment-identificaties afzonderlijk; vervang bestaande identificaties niet door nieuw gegenereerde waarden.
- Beide lokale-identificatiepredicaten zijn subeigenschappen van `premis:identifier`. Pas querypaden aan of materialiseer die superrelatie voor afnemers die uitsluitend expliciete triples lezen.

### R03 — Onderscheid agenten, rollen en castvermeldingen

- Behoud `werk → ha:Role → rdf:value → ha:Agent`. Behoud de rolidentiteit en maak `ha:hasRoleType` optioneel; accepteer bestaande roltypeconcepten en strings. De broncardinaliteit `1..1` voor het roltype is strenger dan het model.
- Behoud ThingField voor algemene vermeldingen. Gebruik AgentField of gelijkwaardige contextuele typering voor rolwaarden, eigenaars, rechthebbenden en licentieverdelers. Gebruik aantoonbare `ha:Person`- of `ha:Organization`-typering; gebruik anders `ha:Agent` in agentcontext en `ha:Thing` elders.
- Behoud het gedeelde ThingField voor persoonsnamen en -datums. Exporteer persoonsgebonden eigenschappen uitsluitend op personen; voorkom onbedoelde persoonstypering van organisaties door domeininferentie.
- Gebruik voor castvermeldingen op `ha:Recording` een `ha:CastMemberEntry` met uitvoerder onder `rdf:value`. Behoud positie en personagenaam. Definieer CastMemberEntryField en verzin geen vermeldingen om `1..*` te vullen.
- Gebruik ThingField voor `broadcastingOrganization`. Exporteer de geselecteerde omroep als `ha:Organization` onder `ha:hasBroadcastingOrganization`, met behoud van identiteit.
- Behoud ThingField voor de beheerder. RDFS geeft `ha:Organization` als bereik van `ha:hasMaintainer`; de intellectuele-entiteitsvorm in SHACL vereist precies één `ha:ContentPartner`. Gebruik aantoonbare ContentPartner-typering en registreer afwijkingen zonder partnerstatus te veronderstellen.

### R04 — Pas dragerinstellingen op het juiste RDF-type toe

PhysicalCarrierField is het gedeelde opslagtype voor AudiovisualCarrier, SoundReel, ImageReel en PhysicalCarrier. Bepaal de toegestane eigenschappen aan de hand van het RDF-type van iedere resource.

| Veld | Exportinstructie |
| --- | --- |
| `type` | Exporteer klasse-IRI’s: ImageReel → `ha:ImageReel`; SoundReel → `ha:SoundReel`; AudiovisualCarrier → `ha:AudiovisualCarrier`; PhotoCarrier → `ha:PhysicalCarrier`. Bewaar de oorspronkelijke selectie. |
| `iec60094Type`, `audioRecordingSpeed` | Exporteer concept-IRI’s uitsluitend op `ha:AudiovisualCarrier`. Behoud snelheidsconcepten en hun eenheden. |
| `audioNoiseReduction` | Exporteer een gecontroleerde string op `ha:AudiovisualCarrier`. Gebruik EnumField en een expliciete mapping van bestaande thesaurusselecties naar DBX- en Dolby-strings. |
| `coloringType` | Exporteer `ha:hasFilmColorType` uitsluitend op `ha:ImageReel`, met behoud van concept-IRI’s. |
| `brand` | Los de bronbenaming op naar een aantoonbare `ha:Brand`-resource of gebruik een gedocumenteerde regel voor stabiele lokale resources. Behoud de tekst en raad geen identiteit. |
| `medium` | Behoud `premis:medium` en de bestaande dragertypeconcept-IRI. Gebruik voor de fysieke DVD `https://data.hetarchief.be/id/carrier-type/dvd`. |
| `category` | Verplaats naar `ha:classifiesAs` op de dragerrepresentatie. Behoud Stereo Negative en Negative als onderscheiden SKOS-concepten en voeg ze toe aan bestaande classificaties. |
| `storedAt` | Exporteer van dragerrepresentatie naar afzonderlijke fysieke dragers via `premis:storedAt`. |

- `ha:AudiovisualCarrier` is disjunct met `ha:ImageReel` en `ha:SoundReel`. Controleer geëxporteerde eigenschappen per resource; een gedeeld opslagtype bewijst geen geldige RDF-combinatie.
- Houd rollentellingen en ontbrekende-rollen-vlaggen op `ha:FilmCarrierRepresentation`. Audiotracktellingen mogen ook op `ha:AudiovisualAndPhotoCarrierRepresentation`.
- Gebruik `ha:hasSubtitling` in deze dragercontext uitsluitend op beeldrollen volgens R08.

### R05 — Behoud meetprecisie en exporteer decimalen

- Behoud meetresources, eenheden en vastgelegde precisie. `unitCode` is verplicht volgens de huidige vorm; de bronnotitie dat unitText volstaat, conflicteert daarmee. Behoud beide wanneer aanwezig.
- Exporteer `ha:hasMeasurementValue` als `xsd:decimal`, ook bij eerder gemigreerde float- of doublewaarden. Dit datatype stemt overeen met RDFS en SHACL.
- Behoud geldige decimale schrijfwijzen. Werk eindige exponentnotatie uit met decimale rekenkunde, zonder binaire afronding of herberekening van vastgelegde benaderingen zoals `33.33`.
- Bewaar niet-eindige en andere niet-converteerbare waarden in de herkomstgegevens en registreer een migratie-uitzondering.
- Behoud DoubleField als voorgesteld opslagtype, maar controleer vóór acceptatie dat de export precisie en datatype bewaart.
- Vereis voor elk van de tien numerieke concepten in het [rotatiesnelheidsvocabularium](../terms/rotational-speed.skos.ttl) precies één decimale meetwaarde. De generieke vorm staat een ontbrekende meetwaarde toe; voor variabele snelheid blijft dat geldig. Behoud RPM- en lineaire-snelheidseenheden en alle concept-IRI’s.
- Laat afmetingen op de fysieke drager staan waar dat al het onderwerp is; verplaats fysieke werkafmetingen volgens R01.

### R06 — Exporteer talen en datums expliciet

- Behoud LangTextField. Behandel `en` en `nl` als taalsleutels en exporteer hun tekst als taalgetagde literals. Behoud ook andere aanwezige talen.
- Gebruik LangTextField of gelijkwaardige taalbewuste verwerking voor gewone TextField-namen en -beschrijvingen in ThingField, CollectionField en PhysicalCarrierField en voor synopsis.
- Voeg taaltags alleen toe op basis van broninformatie of gedocumenteerde context. Bewaar tekst met onbekende taal in de herkomstgegevens. Leid taal niet af uit nationaliteit of interfacetaal en vul geen Nederlandse tekst in om de broncardinaliteit te halen.
- Behoud familienamen en voornamen als ondersteunde gewone strings.
- Valideer taalcodes en exporteer `ha:hasLanguage` als `xsd:language` op het oorspronkelijke ondersteunde onderwerp: werk, digitale representatie of ondertiteling.
- Valideer aanmaak-, publicatie-, geboorte- en sterfdatums als `edtf:EDTF`. Behoud precisie, intervallen, onzekerheid en tijdzone-informatie. Controleer de feitelijke EDTFField-uitvoer en het doeldomein per datum.

### R07 — Behoud groepering, structuur en plaatsgegevens

- Exporteer klasse-IRI’s voor CollectionField: Series → `ha:Series`, Season → `ha:Season`, Episode → `ha:Episode`, Collection → `ha:Collection` en Archive → `ha:ArchiveComponent`.
- Behoud generieke `ha:isPartOf`-relaties, hun richting en de identiteit van groeperingen. Typeer bovenliggende groeperingen zonder vastgesteld type expliciet als `ha:Collection`.
- Gebruik de dragerrepresentatie als lid wanneer de groepering de fysieke verschijningsvorm betreft.
- Voeg `ha:hasStructuralPart` en `ha:isStructuralPartOf` toe voor aantoonbare aflevering–pagina- en DVD–hoofdstukparen binnen dezelfde PREMIS-categorie. De inventaris bevat hiervoor geen afzonderlijke velden. Leid geen ouderrelatie af uit alleen een volgnummer.
- Behoud `ha:hasPosition` als gehele rangpositie. Behoud bij `ha:immediatelyFollows` de richting: latere resource → onmiddellijk voorafgaande resource.

Voor geografische gegevens:

- Behoud het native `ComplexListField<PositionField>` en cardinaliteit `0..*`. PositionField is een MapField-specialisatie; Location gebruikt GeoCoordinateField en Address bevat een geformatteerd adres.
- Bewaar coördinaten in volgorde **breedtegraad,lengtegraad**, bijvoorbeeld `51.001139,4.51515`. Behoud Location, Address, Country, Area, SubArea, Postal, Locality, SubLocality, Street en Number, inclusief hun aangeleverde of systeemgegenereerde herkomst.
- Hernoem het veld naar `Dynamic.ha_hasSpatial`. Exporteer een relatie naar een `ha:Place`-resource; een Position-map of coördinatenstring is geen geldig vervangend RDF-object.
- Hergebruik een aantoonbare plaatsidentiteit of maak een stabiele lokale Place-resource. Identieke coördinaten of adressen alleen bewijzen geen gedeelde identiteit.
- Lever minstens één taalgetagde `ha:hasName`, met maximaal één naam per taal. Gebruik onderbouwde plaatsbeschrijvingen of een gedocumenteerde adreslabel- en taalregel. Registreer ontbrekende identiteit of taal als uitzondering; de Nederlandse standaard voor rechtennotities geldt hier niet.
- Bewaar Location in native metadata en herkomstgegevens totdat een expliciete RDF-coördinatenmapping is vastgesteld. RDFS declareert `ha:GeoCoordinates`, maar bevat geen coördinatenrelatie of breedte- en lengtegraadpredicaten; bijbehorende SHACL-controles ontbreken.
- Behoud adrescomponenten. Bestaande adrespredicaten horen bij `ha:PostalAddress` en mogen niet rechtstreeks op Place worden gezet. Los Country op naar een aantoonbaar land; verzin geen geografische hiërarchie uit onopgeloste labels.

### R08 — Scheid ondertiteling, bijschrifttekst en transcript

- Hernoem CaptioningField naar SubtitlingField en gebruik `ha:hasSubtitling`. Behoud objectidentiteit; exporteer open → `ha:OpenSubtitling`, closed → `ha:ClosedSubtitling` en onbekende presentatie → `ha:Subtitling`, ook bij gekoppelde bestandsobjecten zonder bekende ondertitelingsrol.
- Valideer ondertitelingstalen als `xsd:language`. Behoud de relatie op een ondersteunde beeldrol of verplaats die naar het aantoonbaar bijbehorende bestand.
- Controleer dat `Dynamic.ha_caption` tekst bevat en vervang CaptionField door TextField. Verplaats de ongewijzigde string van de digitale representatie naar het bijbehorende `premis:File` onder `ha:hasCaptionText`.
- Maak voor bijschrifttekst een nieuw `premis:File` als het bestand onbekend is. Registreer ontbrekende verplichte aanmaakdatum, MIME-type, Mediahaven-herkomst en fragmentmetadata als validatie-uitzonderingen; verzin die gegevens niet.
- Verplaats `Dynamic.ha_transcript`, inclusief eerder op representaties geëxporteerde transcripten, naar het bestand met de getranscribeerde inhoud onder `ha:hasTranscript`. Behoud de `xsd:string` en maximaal één transcript per bestand.
- Bewaar de bronuitspraak en registreer een uitzondering als het transcriptbestand onbekend is. Maak hiervoor geen nieuw bestand. Los botsingen op wanneer meerdere representaties tekst aan hetzelfde bestand koppelen.

### R09 — Scheid rechtenverklaringen, licenties en rechtenstatussen

Gebruik de bestaande concepten uit [rights-statement.skos.ttl](../terms/rights-statement.skos.ttl):

| Code | Concept-IRI |
| --- | --- |
| `InC-RUU` | `https://rightsstatements.org/vocab/InC-RUU/1.0/` |
| `NoC-CR` | `https://rightsstatements.org/vocab/NoC-CR/1.0/` |
| `CNE` | `https://rightsstatements.org/vocab/CNE/1.0/` |
| `InC-OW-EU` | `https://rightsstatements.org/vocab/InC-OW-EU/1.0/` |
| `InC` | `https://rightsstatements.org/vocab/InC/1.0/` |
| `UND` | `https://rightsstatements.org/vocab/UND/1.0/` |
| `PDM` | `https://creativecommons.org/publicdomain/mark/1.0/` |

- Gebruik de volledige codemapping; het laatste URI-segment `1.0` onderscheidt de verklaringen niet.
- Behoud RightsStatementField als implementatienaam voor de recordspecifieke rechtenstatus. Hernoem `value` naar `basis`, met predicaat `premis:basis`.
- Exporteer `record → premis:rightsStatus → recordspecifieke premis:RightsStatus → premis:basis → geselecteerde verklaring`. Behoud de implementatiecardinaliteit `1..1` voor het rechtenveld.
- De status op DigitalReproduction beschrijft de digitale representatie zelf. Behoud bij intellectuele entiteiten daarnaast `ha:hasRightsStatement` naar dezelfde verklaring. Behoud de SKOS-gegevens van de verklaring en expliciete `ha:RightsStatement`-typering.
- Behoud bestaande statusidentiteiten. Maak anders een deterministische IRI per bronbewering; voeg statussen van verschillende records niet samen op basis van gelijke verklaringcodes. Behoud andere bestaande statusbeweringen afzonderlijk.
- Exporteer de optionele opmerking op de status onder `premis:note` als `rdf:langString`, afzonderlijk van het gedeelde verklaringsconcept. Behoud TextField, de tekst, cardinaliteit `0..1` en bestaande taaltags. Gebruik `nl` voor tekst zonder taaltag en leg bronvorm en taalregel vast in de herkomstgegevens.
- Map licentiecodes naar bestaande `premis:License`-IRI’s onder `ha:hasReuseCondition` op het oorspronkelijke werk of de digitale representatie. Houd licenties, ontsluitingsbeleid en rechtenstatussen afzonderlijk.
- Zet publiek-domeinstatussen met bronklasse `copyrightStatus:pub` om naar `ha:PublicDomainStatus`, met behoud van identiteit en metadata. Vervang ook een directe `premis:rightsStatus`-waarde `copyrightStatus:pub` door een verwijzing naar zo’n statusresource; hergebruik een aantoonbare bestaande status of maak een deterministische IRI.
- Behoud een beschikbare `premis:basis`. De vorm vereist precies één basis-IRI met type `ha:RightsStatement` of `premis:License`; registreer een ontbrekende basis als validatie-uitzondering en behoud de publiek-domeinstatus. Het PDM-concept is niet automatisch dezelfde resource als die status.
- Behoud taalgetagde `dct:rights`-tekst, auteursrechtvermeldingen en andere niet rechtstreeks gemapte rechtentekst afzonderlijk.

### R10 — Zet beleidscodes om en behoud ODRL-structuur

- Gebruik `odrl:hasPolicy`, `odrl:permission` en `odrl:prohibition` voor de beleidsrelaties.
- Behoud of maak stabiele beleids- en verbodsidentiteiten. Neem beleidsdoelen, acties en volledige voorwaarden over: linkeroperand, operator en rechteroperand. Leid verboden acties of doelgroepen niet af uit alleen een motivatie.
- Zet de 14 toestemmingscodes om naar bestaande IRI’s onder `https://data.hetarchief.be/id/permission/` en laad de bijbehorende acties en voorwaarden uit het [toestemmingsvocabularium](../terms/permission.skos.ttl).
- Zet de zeven motivatiecodes om naar bestaande `ha:Motivation`-IRI’s onder `https://data.hetarchief.be/id/motivation/`, volgens onderstaande tabel. Behoud de broncodes in de herkomstgegevens en gebruik het native ListField.

| Broncode | Lokale naam van het doelconcept |
| --- | --- |
| `portrait-right` | `portrait-law` |
| `legally-determined` | `legally-defined` |
| `work-product` | `workproduct` |
| `contractual-agreements`, `gdpr-privacy`, `ethics`, `internal-policy` | Ongewijzigd. |

- Gebruik het [motivatievocabularium](../terms/motivation.skos.ttl); maak geen nieuwe IRI’s op basis van afwijkende bronspellingen.
- Exporteer ProhibitionField.note als `premis:note` met datatype `rdf:langString`. Behoud TextField, de broninhoud, maximaal één notitie en bestaande taaltags. Gebruik `nl` voor tekst zonder taaltag en leg de oorspronkelijke tekst en taalregel vast in de herkomstgegevens.
- Pas deze Nederlandse taalstandaard uitsluitend toe op verbodsnotities en de rechtenstatusopmerkingen uit R09.

### R11 — Configureer relaties, getallen en cardinaliteiten

- Hernoem kopierelaties volgens de CSV-doelpredicaten en behoud richting, identiteit en de bijbehorende inverse relatie. Digitale kopierelaties lopen van intellectuele entiteit naar `ha:DigitalRepresentation`; dragerkopierelaties naar `ha:CarrierRepresentation`. Omgekeerde relaties wijzen naar de intellectuele entiteit.
- Configureer doelklassen voor relationele velden met een leeg FieldType. Laat het opslagtype leeg waar het native relatiesysteem geen aangepast veldtype nodig heeft.
- Hernoem DigitalReproduction.hasRoot naar `ha:hasRenderingRoot`: digitale representatie → startbestand (`premis:File`) voor weergave. Behoud bestandsidentiteit en cardinaliteit `0..1`.
- Registreer het cardinaliteitsverschil voor `ha:hasRenderingRoot`: de huidige SHACL vereist precies één startbestand en een `ha:includes`-relatie naar dat bestand. Behoud de broncardinaliteit en registreer een ontbrekend startbestand als validatie-uitzondering.
- Hernoem DigitalReproduction.hasSource naar `ha:hasDerivationSource`: afgeleide digitale representatie → bronrepresentatie. Behoud beide identiteiten en cardinaliteit `0..1`. Houd `ha:fromMediahavenFragment`-herkomstrelaties afzonderlijk.
- Configureer `ha:isTranscriptionRepresentationOf` als optionele enkelvoudige relatie (`0..1`) van DigitalReproduction naar de intellectuele entiteit, met behoud van richting en identiteit.
- Gebruik TextField voor `issueNumber` en herstel de oorspronkelijke string uit de bron, inclusief voorloopnullen en letters. Een al numeriek omgezette waarde kan die informatie niet terugleveren.
- Valideer hoofdstuknummers vóór omzetting van DoubleField naar LongField. Implementeer paginanummerextractie; valideer pagina-, hoofdstuk- en andere tellingen en rangposities als gehele getallen. Bewaar onduidelijke of niet-gehele bronwaarden zonder afronding als uitzondering.
- Bepaal ontbrekende cardinaliteiten voor executor, producer, rightsHolder, PhysicalCarrierField.coloringType en de SubtitlingField-leden op basis van model en brondata. Een lege cel betekent niet automatisch `0..1` of `0..*`.
- Stem de verplichte roltypeselectie af op het optionele modelroltype. Controleer de broncardinaliteit `0..1` voor aanmaakdatums tegenover de verplichte waarde in de werkvorm.
- Onderscheid bewust strengere implementatievereisten, zoals Nederlandse tekst of verplichte cast, van modelvereisten. Registreer ontbrekende waarden in plaats van gegevens te verzinnen of records te verwijderen.

### R12 — Vervolledig typeregister en exportcontroles

- NativeFieldtypes.csv bevat ComplexListField, DoubleField, EDTFField, EnumField, LongField, MapField, TextField, ThesaurusField, BooleanField en PositionField; EDTFField staat er tweemaal in. ListField en GeoCoordinateField ontbreken in deze inventaris, maar zijn native typen. Behoud ze in de configuratie.
- Controleer de native typen en hun configuratie aan de hand van [Complex Fields](https://mediahaven.atlassian.net/wiki/spaces/CS/pages/2988474391), [Simple Fields](https://mediahaven.atlassian.net/wiki/spaces/CS/pages/2978250852) en de [Position-definitie](https://mediahaven.atlassian.net/wiki/spaces/CS/pages/6244892685/Metadata+26.4#Position).
- Gebruik ThingField voor de foutieve OrganizationField-verwijzing bij de omroep en voor de beheerder. Behoud LangTextField en IdentifierField. Controleer de payload van het niet-gedefinieerde CaptionField vóór vervanging door TextField.
- Definieer onderstaande typen vóór ingebruikname of implementeer gelijkwaardige contextuele export met dezelfde identiteiten en RDF-structuur.

| Voorgesteld type | Minimale functie |
| --- | --- |
| `AgentField` | ThingField-specialisatie met aantoonbare Person- of Organization-typering en Agent als terugvaltype. |
| `CastMemberEntryField` | Castvermelding met uitvoerder onder `rdf:value`, optionele personagenaam en positie. |
| `BrandField` | Selectie of identificatie van een merkresource vanuit de bestaande tekstwaarde. |

Controleer vóór ingebruikname:

- Stabiele identiteiten voor rollen, groeperingen, dragers, identificaties, beleid en verboden; behoud van bestaande resources en volgorde.
- Expliciete klasse-IRI’s voor enumselecties en correcte resource- versus stringuitvoer voor thesauri, codes en identificaties.
- Behoud van taal, datumprecisie, decimale precisie, relationele richting en de gescheiden onderwerpen voor werk, representatie en fysieke drager.
- RDF 1.1-stringnormalisatie van data én vormen bij RDFLib-validatie van `sh:in` voor identificatiestatussen; gewone strings en expliciete `xsd:string`-literals moeten gelijkwaardig worden behandeld.
- Representatieve bronwaarden en geëxporteerde grafen tegenover het afgesproken acceptatieprofiel. De inventarissen volstaan niet om platformconfiguratie, exporterwerking of productiedata te valideren.

## Proces, bronnen en eerdere controles

### Beslisbasis

De vastgelegde beslissingen in [migration.md](../migration.md) blijven leidend. De verwijzingen hieronder geven de herkomst van de instructies; ze vervangen de zelfstandige instructies hierboven niet. Gebruik de huidige [RDFS](../model.rdfs.ttl), [SHACL](../model.shacl.ttl), imports en lokale vocabularia om actuele modelcontroles te bepalen.

| Onderdeel | Beslisreferenties |
| --- | --- |
| R01 — Inhoud en dragers | M03, M18 |
| R02 — Identificaties | M01 |
| R03 — Agenten en rollen | M02 |
| R04 — Dragerinstellingen | M05, M08, M18 |
| R05 — Metingen | M05, M18 |
| R06 — Talen en datums | M06, M07 |
| R07 — Groepering en plaatsen | M10, M12, M18 |
| R08 — Ondertiteling en tekst | M08 |
| R09 — Rechten | M14, M17 |
| R10 — ODRL | M07, M17 |
| R11 — Relaties en cardinaliteiten | M02, M10, M13, M16, M18 |
| R12 — Typeregister en export | De bijbehorende besluiten M01–M18 en de platformdocumentatie. |

### Samengevatte procesgeschiedenis

- De oorspronkelijke inventaris omvatte 116 rijen. Eén voorgestelde eigenaarregel voor Carrier is toegevoegd; eigendom en rechthebbendheid zijn afzonderlijk behouden.
- Eerdere voorstellen voor aangepaste PlaceField- en GeoCoordinatesField-typen, zes bijbehorende leden en extra coördinatenpredicaten zijn ingetrokken. Native PositionField blijft behouden.
- De voorgestelde hernoemingen LangTextField → LangStringField en IdentifierField → LocalIdentifierField zijn vervallen. Opmaakmarkeringen en de extra kolom voor gewijzigde suggesties zijn verwijderd; spreadsheetopmaak gebeurt buiten de CSV’s.
- De decimale meetwaardebeslissing is verwerkt in M05, RDFS, SHACL en het rotatiesnelheidsvocabularium. De eigenschap ha:hasIdentifierStatus is afzonderlijk toegevoegd aan RDFS en SHACL. De voorgestelde ha:hasAssigningOrganization-uitbreiding moet nog worden geïmplementeerd.
- Eerdere REVIEW-rijen hebben een mappingbeslissing of concreet implementatievoorstel gekregen. CHANGE blijft aanvullende configuratie of omzetting aanduiden; het is geen bewijs van een reeds uitgevoerde implementatie.
- Bronnotities zijn behouden, met vertaling van Engelse tekst. Toegevoegde toelichtingen en dit rapport zijn herschreven als Nederlandse briefing; mappings en technische kolommen zijn behouden.

### Eerder gerapporteerde controles en beperkingen

- De oorspronkelijke controle omvatte alle 116 bronrijen, behoud van broncellen en volgorde, consistente typeverwijzingen en CSV-herinlezing met meerregelige waarden. Voorgestelde predicaten en typen zijn toen vergeleken met modeldeclaraties; toestemmings- en motivatiecodes met de lokale vocabularia.
- Bij de identificatiestatusuitbreiding zijn Turtle-parsing, SHACL-metavalidatie en elf gerichte statusgevallen gerapporteerd. De gevallen omvatten ontbrekende en toegestane statussen, ongeldige waarden, hoofdletters, taaltags, datatypen, resourcewaarden en meerdere statussen. Data en vormen zijn daarbij naar RDF 1.1-stringtypering genormaliseerd; een graafvergelijking bevestigde behoud van bestaande triples, waaronder ha:wasAssignedBy.
- Veertien eerdere Place-gevallen controleerden RDF-labels, beschrijvingen, hiërarchie en ongeldige waarden. Zij valideerden geen native PositionField-serialisatie. De opslagdefinitie is afzonderlijk met de platformdocumentatie vergeleken; er is geen native exportadapter of nieuwe coördinatenvalidatie geïmplementeerd.
- De huidige SHACL bevat al veel aanpassingen die migration.md nog als uit te voeren beschrijft, waaronder rollen, datums, taalcodes, synopsis, groepering, ondertiteling, bestandsteksten en representatierelaties. Die oudere procesnotities zijn geen zelfstandig bewijs van een actueel modeldefect; de vastgelegde beslissingen blijven behouden.
- Deze eerdere controles vormen geen productiedatavalidatie of datamigratie. Productiewaarden, de Mediahaven-configuratie, de exporter en een live toepassing waren niet beschikbaar voor die verificatie.
