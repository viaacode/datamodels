# Briefing voor veld- en recordtypemapping

Gebruik deze briefing om de Mediahaven-configuratie te herzien en een RDF-export naar KG te voorzien. Veldnamen, recordtypen en RDF-resources beschrijven verschillende lagen: een hernoeming alleen volstaat niet voor een correcte export.

## Leeswijzer

| Bestand | Gebruik |
| --- | --- |
| [FieldTypes.csv](FieldTypes.csv) | 50 velddefinities binnen aangepaste veldtypen, met voorgestelde namen, typen en exportinstructies. |
| [RecordTypes.csv](RecordTypes.csv) | 66 bronvelden en één voorgestelde aanvullende eigenaarregel voor Carrier, met de bijbehorende gesuggereerde recordtypes per rij. Configureer die aanvullende regel vóór gebruik; ze bewijst geen bestaande eigenaarsdata. |
| [RecordTypeMappings.csv](RecordTypeMappings.csv) | 13 recordtypemappings. Kies voorwaardelijke bestemmingen op basis van de inhoud en betekenis van het record. |
| [NativeFieldtypes.csv](NativeFieldtypes.csv) | Inventaris van native veldtypen; deze lijst is niet volledig. Zie R12 voor ontbrekende typen. |

| Kolom | Betekenis |
| --- | --- |
| `RecordType` | Oorspronkelijke recordtypes waarop de velddefinitie is gebaseerd, met behoud van de oorspronkelijke rijgroepering. |
| `SuggestedCustomFieldType` | Voorgestelde aanpassing van het veldtype. |
| `SuggestedField` | Voorgestelde Mediahaven-veldnaam. Aangepaste recordvelden hanteren uitsluitend `Dynamic.ha_`, ook bij RDF-doelpredicaten in `premis:` of `odrl:`; `TargetTerm` bepaalt het RDF-predicaat. |
| `SuggestedFieldType` | Voorgesteld veldtype. Definieer nieuwe typen vóór gebruik. Een leeg relationeel type vereist de native relatieconfiguratie. |
| `SuggestedRecordType` | Voorgestelde implementatietypes; dit zijn geen RDF-klasse-IRI’s. In RecordTypes.csv scheidt een komma de unieke gesuggereerde types voor de brontypes in die rij. In RecordTypeMappings.csv scheidt een `\|` voorwaardelijke alternatieven voor één brontype. |
| `TargetTerm` | Exact RDF-doelpredicaat, of `rdf:langString` voor taalsleutels. Een lege cel geeft geen rechtstreeks ondersteunde mapping aan. |
| `RenameStatus` | `KEEP`: behoud de naam. `RENAME`: hernoem het veld of type. `CHANGE`: pas ook structuur, waarden, datatype, onderwerp of configuratie aan. `REVIEW`: los de vermelde onzekerheid op vóór automatische omzetting. |
| `ReportRefs` | Verwijzingen naar de onderwerpen R01–R12. De configuratiewijzigingen staan in het eerste deel; de bijbehorende RDF-exportregels in het tweede deel. |
| `MigrationNotes`, `RecordTypeMappingNotes` | Handelingen, voorwaarden en uitzonderingen per rij. |
| `Opmerking`, `Opmerkingen` | Bronnotities. Bij afwijkingen van het doelmodel gelden de expliciete exportinstructies; zie bijvoorbeeld de verplichte eenheidcode in R05. |

De kolom SuggestedRecordType volgt RecordTypeMappings.csv en bundelt de bijbehorende types binnen de bestaande rijgroepering. Kies voor ieder record het type op basis van het oorspronkelijke recordtype en de voorwaarden in RecordTypeMappingNotes, ook voor de alternatieven bij Image en specifiekere inhouds- en dragerrepresentatietypen. De broncontext bepaalt de toepasselijkheid van een veld: een hoofdstuknummer blijft bijvoorbeeld verbonden met een als dvd-chapter geclassificeerde opname. Verschillende bronvelden die naar hetzelfde doelveld verwijzen, behouden hun afzonderlijke definities en exportregels.

## Wijzigingen aan fieldtypes en Mediahaven-configuratie

Dit deel beschrijft veldnamen, opslagtypen, recordtypen en cardinaliteiten in Mediahaven. De verwijzingen R01–R12 verbinden deze configuratie met de afzonderlijke exportregels verderop. Een configuratiewijziging voert de RDF-omzetting niet automatisch uit.

### Veld- en recordtypen

| Referentie | Configuratie |
| --- | --- |
| R01 | Pas de voorgestelde recordtypen toe volgens `SuggestedRecordType` en de voorwaarden in RecordTypeMappings.csv. Gebruik het gereserveerde recordtype Media voor bestanden. Configureer de aanvullende eigenaarregel voor Carrier met cardinaliteit `0..*`. |
| R02 | Behoud IdentifierField voor gestructureerde lokale identificaties. Behoud EnumField, de bestaande codes en cardinaliteit `1..1` voor de toekennende organisatie en identificatiestatus. |
| R03 | Behoud ThingField voor algemene vermeldingen, persoonsnamen en -datums, `broadcastingOrganization` en de beheerder. Gebruik bij de omroep ThingField in plaats van de foutieve OrganizationField-verwijzing. Gebruik AgentField of gelijkwaardige contextuele export voor rolwaarden, eigenaars, rechthebbenden en licentieverdelers. Definieer CastMemberEntryField of gelijkwaardige contextuele export voor castvermeldingen. |
| R04 | Behoud PhysicalCarrierField als gedeeld opslagtype voor AudiovisualCarrier, SoundReel, ImageReel en PhysicalCarrier. Gebruik EnumField voor `audioNoiseReduction`. |
| R05 | Behoud DoubleField als voorgesteld opslagtype voor meetwaarden. Controleer vóór acceptatie dat de export de vastgelegde precisie en het vereiste datatype bewaart. |
| R06 | Behoud LangTextField. Gebruik LangTextField of gelijkwaardige taalbewuste verwerking voor gewone TextField-namen en -beschrijvingen in ThingField, CollectionField en PhysicalCarrierField en voor synopsis. Behoud familienamen en voornamen als gewone strings. Controleer de feitelijke EDTFField-uitvoer volgens R06. |
| R07 | Behoud het native `ComplexListField<PositionField>` en cardinaliteit `0..*`. PositionField is een MapField-specialisatie; Location gebruikt GeoCoordinateField en Address bevat een geformatteerd adres. Hernoem het veld naar `Dynamic.ha_hasSpatial`. |
| R08 | Hernoem CaptioningField naar SubtitlingField. Controleer dat `Dynamic.ha_caption` tekst bevat vóór vervanging van het niet-gedefinieerde CaptionField door TextField. |
| R09 | Behoud RightsStatementField als implementatienaam voor de recordspecifieke rechtenstatus. Hernoem `value` naar `basis`. Behoud cardinaliteit `1..1` voor het rechtenveld en TextField met cardinaliteit `0..1` voor de opmerking. |
| R10 | Behoud het native ListField voor motivatiecodes. Behoud TextField en maximaal één notitie voor ProhibitionField.note. |
| R11 | Hernoem kopierelaties volgens de CSV-suggesties. Hernoem DigitalReproduction.hasRoot naar `ha:hasRenderingRoot` en DigitalReproduction.hasSource naar `ha:hasDerivationSource`; behoud voor beide cardinaliteit `0..1`. Configureer `ha:isTranscriptionRepresentationOf` als optionele enkelvoudige relatie (`0..1`) van DigitalReproduction naar de intellectuele entiteit. Gebruik TextField voor `issueNumber` en LongField in plaats van DoubleField voor hoofdstuknummers, na validatie van de bronwaarden. |

### Relatieconfiguratie en cardinaliteiten — R03, R11

- Configureer doelklassen voor relationele velden met een leeg FieldType. Laat het opslagtype leeg waar het native relatiesysteem geen aangepast veldtype nodig heeft.
- Bepaal ontbrekende cardinaliteiten voor executor, producer, rightsHolder, PhysicalCarrierField.coloringType en de SubtitlingField-leden op basis van model en brondata. Een lege cel betekent niet automatisch `0..1` of `0..*`.
- Stem de verplichte roltypeselectie af op het optionele modelroltype. Controleer de broncardinaliteit `0..1` voor aanmaakdatums tegenover de verplichte waarde in de werkvorm.
- Onderscheid bewust strengere implementatievereisten, zoals Nederlandse tekst of verplichte cast, van modelvereisten. Registreer ontbrekende waarden in plaats van gegevens te verzinnen of records te verwijderen.

### Typeregister — R12

- NativeFieldtypes.csv bevat ComplexListField, DoubleField, EDTFField, EnumField, LongField, MapField, TextField, ThesaurusField, BooleanField en PositionField; EDTFField staat er tweemaal in. ListField en GeoCoordinateField ontbreken in deze inventaris, maar zijn native typen. Behoud ze in de configuratie.
- Controleer de native typen en hun configuratie aan de hand van [Complex Fields](https://mediahaven.atlassian.net/wiki/spaces/CS/pages/2988474391), [Simple Fields](https://mediahaven.atlassian.net/wiki/spaces/CS/pages/2978250852) en de [Position-definitie](https://mediahaven.atlassian.net/wiki/spaces/CS/pages/6244892685/Metadata+26.4#Position).
- Definieer onderstaande typen vóór ingebruikname of implementeer gelijkwaardige contextuele export met dezelfde identiteiten en RDF-structuur.

| Voorgesteld type | Minimale functie |
| --- | --- |
| `AgentField` | ThingField-specialisatie met aantoonbare Person- of Organization-typering en Agent als terugvaltype. |
| `CastMemberEntryField` | Castvermelding met uitvoerder onder `rdf:value`, optionele personagenaam en positie. |
| `BrandField` | Selectie of identificatie van een merkresource vanuit de bestaande tekstwaarde. |

## Instructies voor het voorzien van een RDF-export

De export vertrekt van de gesuggereerde configuratie: `SuggestedRecordType`, `SuggestedField` en `SuggestedFieldType` in [RecordTypes.csv](RecordTypes.csv), en `SuggestedCustomFieldType`, `SuggestedField` en `SuggestedFieldType` in [FieldTypes.csv](FieldTypes.csv). De recordtypes volgen [RecordTypeMappings.csv](RecordTypeMappings.csv), met behoud van de daar vastgelegde voorwaarden. Lees de recordgebonden velddefinities bij het gekozen nieuwe recordtype. Voorwaardelijke typekeuzes en veldsplitsingen zijn bij de configuratie toegepast; de export gebruikt de resulterende types en waarden.

Gebruik `TargetTerm` voor het exacte RDF-predicaat of de aangegeven taalgetagde tekst. De naam van een implementatietype is geen klasse-IRI. Ook de plaats van een veld in Mediahaven bepaalt niet automatisch het RDF-onderwerp: onderstaande regels bepalen onder meer welk werk, welke representatie of welk bestand de eigenschap krijgt. De R01–R12-verwijzingen blijven behouden.

### R01 — Scheid inhoud, representatie en fysieke drager

Exporteer het gekozen gesuggereerde recordtype met de volgende RDF-typering:

| Gesuggereerd recordtype | RDF-klasse |
| --- | --- |
| `IntellectualEntity` | `premis:IntellectualEntity` |
| `IntellectualEntity.Recording` | `ha:Recording` |
| `IntellectualEntity.WrittenWork` | `ha:WrittenWork` |
| `DigitalRepresentation` | `ha:DigitalRepresentation` |
| `CarrierRepresentation` | `ha:CarrierRepresentation` |
| `FilmCarrierRepresentation` | `ha:FilmCarrierRepresentation` |
| `AudiovisualAndPhotoCarrierRepresentation` | `ha:AudiovisualAndPhotoCarrierRepresentation` |
| `WrittenWorkCarrierRepresentation` | `ha:WrittenWorkCarrierRepresentation` |
| `Media` (gereserveerd recordtype) | `premis:File` |
| `Collection.Series.Newspaper` | `ha:Newspaper` voor de afzonderlijke krantenreeks, zoals aangegeven in RecordTypeMappingNotes. |

- Behoud de identiteit van iedere beschreven resource. Exporteer intellectuele inhoud, digitale representaties, dragerrepresentaties, bestanden en geneste PhysicalCarrierField-resources als afzonderlijke resources. Typeer de fysieke dragers volgens R04.
- Exporteer de geselecteerde concept-IRI’s uit `Dynamic.ha_classifiesAs` via `ha:classifiesAs`. Behoud de bij de configuratie vastgelegde onderscheidingen, zoals video, audio, film-content, dvd-content, dvd-chapter, still-image, newspaper-issue, newspaper-issue-page, material-artwork en de twee- of driedimensionale classificatie. Het samengevoegde recordtype alleen bevat die onderscheidingen niet.
- Gebruik voor objecttypeclassificaties het schema `https://data.hetarchief.be/id/object-type`, met `skos:inScheme`. Vorm nieuwe concept-IRI’s als schema-IRI plus `/` en concept-ID; hergebruik bestaande concepten waar ze de betekenis volledig dekken. Behoud labels, definities en meertalige formuleringen.
- Plaats inhoudsclassificaties op de intellectuele entiteit en classificaties van kunstvorm of aanvullende artistieke details op de dragerrepresentatie. Voeg waarden samen zonder bestaande classificaties te overschrijven. Exporteer `Dynamic.ha_hasMaterial` op de fysieke drager. Gebruik de vastgelegde betekenis en relatiecontext om het onderwerp te bepalen; registreer ontbrekende context als uitzondering.
- Exporteer `Dynamic.ha_hasObjectType` afzonderlijk als `ha:hasObjectType` met een stringwaarde. Gebruik `ha:hasFormat` uitsluitend voor een relatie van `premis:File` naar `ha:FileFormat`.
- Exporteer fysieke afmetingen uit `Dynamic.ha_hasWidth`, `Dynamic.ha_hasHeight` en `Dynamic.ha_hasDepth` op de `ha:PhysicalCarrier` die via `premis:storedAt` met de dragerrepresentatie is verbonden, ook als het invoerveld bij een intellectuele entiteit staat. Gebruik de meetstructuur uit R05.
- Exporteer `Dynamic.ha_hasOwner` op de intellectuele entiteit of dragerrepresentatie waarvoor de eigenaar is vastgelegd. De aanvullende eigenaarregel voor CarrierRepresentation beschrijft de dragerrepresentatie, afzonderlijk van de fysieke drager. Houd `Dynamic.ha_hasRightsHolder` en de bijbehorende agenten afzonderlijk.

### R02 — Exporteer identificaties en lokale metadata

| Gesuggereerd veld | RDF-uitvoer |
| --- | --- |
| `Administrative.ExternalId` | De exacte string onder `ha:hasIdentifier` op de beschreven archiefresource. |
| `Dynamic.ha_hasLocalIdentifier` | `ha:hasLocalIdentifier` naar een afzonderlijke `ha:LocalIdentifier`-resource per IdentifierField. |
| `Dynamic.ha_hasPrimaryLocalIdentifier` | `ha:hasPrimaryLocalIdentifier` naar de expliciet geselecteerde IdentifierField-resource, naast de algemene `ha:hasLocalIdentifier`-relatie. |
| `IdentifierField.type` | De geselecteerde klasse-IRI onder `rdf:type`, naast expliciete `ha:LocalIdentifier`-typering voor afnemers zonder inferentie. Lever voor de geselecteerde klasse een definitie met `rdfs:subClassOf ha:LocalIdentifier`. |
| `IdentifierField.value` | De exacte `xsd:string` onder `rdf:value`. |
| `IdentifierField.hasAssigningOrganization` | `ha:hasAssigningOrganization` naar de organisatie-IRI: code `local` verwijst naar de betrokken contentpartner, `meemoo` naar meemoo. Bewaar de codes in de herkomstgegevens; registreer ontbrekende partnercontext als uitzondering. |
| `IdentifierField.hasIdentifierStatus` | `ha:hasIdentifierStatus` als `xsd:string`: `active`, `inactive` of `deprecated`. Deze betekenen respectievelijk actief, tijdelijk niet gebruikt en niet meer gebruiken. |
| `ThingField.hasIdentifier`, `CollectionField.hasIdentifier`, `PhysicalCarrierField.hasIdentifier` | De exacte string onder `ha:hasIdentifier` op de betrokken resource. |

- Behoud identificatieresources, klasse-IRI’s, geselecteerde primaire status en alle strings, inclusief voorloopnullen. Overeenkomende strings bewijzen geen gedeelde identiteit of primaire status. Vervang bestaande identificaties niet door nieuw gegenereerde waarden.
- Houd identificaties van MediahavenRecord en MediahavenFragment afzonderlijk van die van de beschreven archiefresource.
- `ha:hasAssigningOrganization` is een voorgestelde modeluitbreiding en nog niet gedeclareerd. Definieer deze objecteigenschap met domein `ha:LocalIdentifier` en bereik `ha:Organization` en voeg een SHACL-controle op organisatie-IRI’s toe vóór acceptatie van deze export.
- Voor `hasIdentifierStatus` is de implementatiecardinaliteit `1..1` strenger dan SHACL, dat nul of één waarde toestaat. Behoud de vastgelegde codes en registreer ontbrekende verplichte invoer.
- Beide lokale-identificatiepredicaten zijn subeigenschappen van `premis:identifier`. Pas querypaden aan of materialiseer die superrelatie voor afnemers die uitsluitend expliciete triples lezen.

### R03 — Exporteer agenten, rollen en castvermeldingen

- Exporteer de RoleField-waarden van `Dynamic.ha_hasCreator`, `Dynamic.ha_hasContributor`, `Dynamic.ha_hasExecutor`, `Dynamic.ha_hasProducer` en `Dynamic.ha_hasPublisher` als afzonderlijke `ha:Role`-resources via het overeenkomstige `ha:`-predicaat. Exporteer `RoleField.value` als `rdf:value` naar de AgentField-resource. Behoud de rolidentiteit en controleer het domein van ieder inkomend predicaat.
- Exporteer `RoleField.hasRoleType`, indien aanwezig, als `ha:hasRoleType`: behoud concept-IRI’s met type `ha:RoleType` en bestaande strings. Het model laat een ontbrekend roltype toe; de geïnventariseerde cardinaliteit `1..1` is strenger.
- Exporteer AgentField-waarden voor rollen, `Dynamic.ha_hasOwner`, `Dynamic.ha_hasRightsHolder` en `Dynamic.ha_hasLicenseDistributor` als aantoonbare `ha:Person` of `ha:Organization`; gebruik anders `ha:Agent`. Behoud de agentidentiteiten.
- Exporteer `Dynamic.ha_mentions` naar de ThingField-resources. Vertaal `ThingField.type` naar de klasse-IRI `ha:Person` of `ha:Organization` wanneer die selectie onderbouwd is. Gebruik bij ontbrekend type `ha:Thing` voor algemene vermeldingen en `ha:Agent` in een agentcontext.
- Exporteer `ThingField.hasFamilyName`, `hasGivenName`, `hasBirthDate` en `hasDeathDate` uitsluitend op personen, onder de overeenkomstige `ha:`-predicaten. Voorkom onbedoelde persoonstypering van organisaties door domeininferentie. Zie R06 voor datatypes.
- Exporteer `Dynamic.ha_hasCastMember` op `IntellectualEntity.Recording` via `ha:hasCastMember` naar een `ha:CastMemberEntry` per CastMemberEntryField. Koppel de uitvoerder via `rdf:value` en behoud positie en personagenaam onder `ha:hasPosition` en `ha:hasCharacterName`. Verzin geen vermeldingen om `1..*` te vullen; registreer andere recordtypecontexten als uitzondering.
- Exporteer `Dynamic.ha_hasBroadcastingOrganization` op `IntellectualEntity.Recording` als `ha:hasBroadcastingOrganization` naar de geselecteerde ThingField-resource, getypeerd als `ha:Organization`.
- Exporteer `Dynamic.ha_hasMaintainer` als `ha:hasMaintainer` naar de geselecteerde ThingField-resource. RDFS geeft `ha:Organization` als bereik; de intellectuele-entiteitsvorm in SHACL vereist precies één `ha:ContentPartner`. Gebruik aantoonbare ContentPartner-typering en registreer afwijkingen zonder partnerstatus te veronderstellen.

### R04 — Exporteer dragerinstellingen op het juiste RDF-type

Exporteer `CarrierRepresentation` en de gekozen subtypen als dragerrepresentaties volgens R01. Exporteer ieder PhysicalCarrierField onder `Dynamic.ha_storedAt` als een afzonderlijke fysieke drager, met een `premis:storedAt`-relatie van de dragerrepresentatie naar die drager. Het gedeelde veldtype laat verschillende fysieke RDF-typen toe; controleer de eigenschappen per resource.

| Gesuggereerd veld | RDF-uitvoer |
| --- | --- |
| `PhysicalCarrierField.type` | `rdf:type` met klasse-IRI: ImageReel → `ha:ImageReel`; SoundReel → `ha:SoundReel`; AudiovisualCarrier → `ha:AudiovisualCarrier`; PhotoCarrier → `ha:PhysicalCarrier`. Bewaar de selectie in de herkomstgegevens. |
| `PhysicalCarrierField.hasIEC60094Type`, `hasAudioRecordingSpeed` | De overeenkomstige `ha:`-relaties naar concept-IRI’s, uitsluitend op `ha:AudiovisualCarrier`. Behoud snelheidsconcepten en hun eenheden volgens R05. |
| `PhysicalCarrierField.hasAudioNoiseReduction` | `ha:hasAudioNoiseReduction` als gecontroleerde string op `ha:AudiovisualCarrier`: DBX of de vastgelegde Dolby-waarde. De EnumField-waarde wordt als string geëxporteerd. |
| `PhysicalCarrierField.hasFilmColorType` | `ha:hasFilmColorType` naar de geselecteerde concept-IRI’s, uitsluitend op `ha:ImageReel`. |
| `PhysicalCarrierField.hasBrand` | `ha:hasBrand` naar de via BrandField geïdentificeerde `ha:Brand`-resource. Gebruik een aantoonbare identiteit of een gedocumenteerde regel voor stabiele lokale resources; behoud de bronbenaming. |
| `PhysicalCarrierField.medium` | `premis:medium` naar het bestaande dragertypeconcept. Gebruik voor een fysieke DVD `https://data.hetarchief.be/id/carrier-type/dvd`. |
| `PhysicalCarrierField.classifiesAs` | `ha:classifiesAs` op de bijbehorende dragerrepresentatie. Behoud Stereo Negative en Negative als onderscheiden SKOS-concepten en voeg ze toe aan bestaande classificaties. |
| `PhysicalCarrierField.hasPreservationProblem` | `ha:hasPreservationProblem` naar de concept-IRI’s op de fysieke drager. |
| `PhysicalCarrierField.hasMaterialExtent`, `hasMaterial` | De overeenkomstige `ha:`-predicaten met tekstwaarden op de fysieke drager. |
| `PhysicalCarrierField.hasSubtitling` | `ha:hasSubtitling` op `ha:ImageReel` of het aantoonbaar bijbehorende bestand, volgens R08. |
| `Dynamic.ha_hasProductionMethod` | `ha:hasProductionMethod` op de dragerrepresentatie. Behoud de concept-IRI’s voor handgeschreven, getypt en gedrukt en typeer ze expliciet als `ha:ProductionMethod`. |

- `ha:AudiovisualCarrier` is disjunct met `ha:ImageReel` en `ha:SoundReel`. Een gedeeld PhysicalCarrierField-opslagtype bewijst geen geldige RDF-combinatie. Bewaar niet-ondersteunde waarden in de herkomstgegevens en registreer een uitzondering.
- Exporteer `Dynamic.ha_hasNumberOfReels`, `Dynamic.ha_hasNumberOfMissingSoundReels` en `Dynamic.ha_hasNumberOfMissingImageReels` als `xsd:integer` op `FilmCarrierRepresentation`; exporteer `Dynamic.ha_hasMissingSoundReels` en `Dynamic.ha_hasMissingImageReels` daar als `xsd:boolean`.
- Exporteer `Dynamic.ha_hasNumberOfAudioTracks` als `xsd:integer` op `FilmCarrierRepresentation` of `AudiovisualAndPhotoCarrierRepresentation`, volgens het gekozen subtype.

### R05 — Exporteer meetresources met decimale waarden

- Exporteer ieder QuantitativeValueField als een `ha:QuantitativeValue`-resource. Koppel `hasWidth`, `hasHeight` en `hasDepth` via de overeenkomstige `ha:`-predicaten aan de fysieke drager, zoals bepaald in R01. Behoud de meetidentiteit, eenheden en vastgelegde precisie.
- Exporteer `QuantitativeValueField.hasMeasurementValue` als `ha:hasMeasurementValue` met datatype `xsd:decimal`, ook al is het gesuggereerde opslagtype DoubleField. Behoud geldige decimale schrijfwijzen. Werk eindige exponentnotatie uit met decimale rekenkunde, zonder binaire afronding of herberekening van vastgelegde benaderingen zoals `33.33`.
- Exporteer `QuantitativeValueField.hasUnitCode` en `hasUnitText` onder `ha:hasUnitCode` en `ha:hasUnitText`. De eenheidcode is verplicht volgens de huidige vorm; de bronnotitie dat eenheidtekst volstaat, conflicteert daarmee. Behoud beide wanneer aanwezig.
- Bewaar niet-eindige en andere niet-converteerbare waarden in de herkomstgegevens en registreer een exportuitzondering. Pas dezelfde decimale regel toe op mee overgenomen meetwaarden die nog als float of double zijn getypeerd, volgens M05.
- Laad bij `PhysicalCarrierField.hasAudioRecordingSpeed` de gegevens uit het [rotatiesnelheidsvocabularium](../terms/rotational-speed.skos.ttl). Vereis voor elk van de tien numerieke concepten precies één decimale meetwaarde. De generieke vorm staat een ontbrekende meetwaarde toe; voor variabele snelheid blijft dat geldig. Behoud RPM- en lineaire-snelheidseenheden en alle concept-IRI’s.

### R06 — Exporteer taalgetagde teksten, taalcodes en datums

- Exporteer LangTextField als taalgetagde literals onder het predicaat uit `TargetTerm`. Behandel `en` en `nl` als taalsleutels en behoud ook andere aanwezige talen. De taalsleutels worden geen afzonderlijke RDF-predicaten.
- Pas dit toe op `Dynamic.ha_hasName`, `Dynamic.ha_hasAlternateName`, `Dynamic.ha_hasAbstract`, `Dynamic.ha_hasDescription`, `Dynamic.ha_hasSynopsis`, `Dynamic.ha_hasGenre`, `Dynamic.ha_hasKeywords` en `Dynamic.ha_hasTemporal`, en op `hasName` en `hasDescription` binnen ThingField, CollectionField en PhysicalCarrierField. Exporteer de tekst op de resource die het veld beschrijft en behoud alle tekstwaarden en talen.
- Voeg taaltags alleen toe op basis van broninformatie of gedocumenteerde context. Bewaar tekst met onbekende taal in de herkomstgegevens. Leid taal niet af uit nationaliteit of interfacetaal en vul geen Nederlandse tekst in om de implementatiecardinaliteit te halen. De beperkte taalstandaard voor rechtennotities staat in R09 en R10.
- Exporteer `ThingField.hasFamilyName` en `hasGivenName` als `xsd:string` op personen.
- Valideer de codes in `Dynamic.ha_hasLanguage` en `SubtitlingField.hasLanguage` en exporteer ze als `xsd:language` via `ha:hasLanguage`. Behoud meerdere waarden waar toegestaan en gebruik het ondersteunde onderwerp: intellectuele inhoud, digitale representatie of ondertiteling.
- Exporteer `Dynamic.ha_hasCreationDate`, `Dynamic.ha_hasPublicationDate`, `ThingField.hasBirthDate` en `ThingField.hasDeathDate` onder de overeenkomstige `ha:`-predicaten met datatype `edtf:EDTF`. Controleer de feitelijke EDTFField-uitvoer en behoud precisie, intervallen, onzekerheid en tijdzone-informatie.
- Exporteer de eerste publicatie- of uitzenddatum op `IntellectualEntity.WrittenWork`, `IntellectualEntity.Recording` of `DigitalRepresentation`. Registreer een datum op een generieke `IntellectualEntity` zonder aantoonbaar ondersteund subtype als uitzondering. Controleer ook het doeldomein van aanmaakdatums en persoonsdatums.

### R07 — Exporteer groepering, structuur en plaatsen

- Exporteer iedere CollectionField als een afzonderlijke groeperingsresource. Vertaal `CollectionField.type` naar klasse-IRI’s: Series → `ha:Series`, Season → `ha:Season`, Episode → `ha:Episode`, Collection → `ha:Collection` en Archive → `ha:ArchiveComponent`. Typeer bovenliggende groeperingen zonder vastgesteld type expliciet als `ha:Collection`.
- Exporteer `Dynamic.ha_isPartOf` en `CollectionField.isPartOf` als `ha:isPartOf`, met de beschreven resource als lid en de groepering als bovenliggende resource. Gebruik de dragerrepresentatie als lid wanneer de groepering de fysieke verschijningsvorm betreft. Behoud richting en identiteit.
- Exporteer `CollectionField.hasPosition` als een gehele rangpositie onder `ha:hasPosition`. Gebruik `ha:hasSeasonNumber` alleen voor een aantoonbaar seizoensnummer. Exporteer `Dynamic.ha_immediatelyFollows` met de richting latere resource → onmiddellijk voorafgaande resource.
- Voeg `ha:hasStructuralPart` en `ha:isStructuralPartOf` toe voor aantoonbare aflevering–pagina- en DVD–hoofdstukparen binnen dezelfde PREMIS-categorie. Gebruik de classificaties en vastgelegde relaties van de nieuwe `IntellectualEntity.WrittenWork`- en `IntellectualEntity.Recording`-records. Leid geen ouderrelatie af uit alleen een volgnummer; de veldinventaris bevat hiervoor geen afzonderlijke velden.
- Exporteer `Dynamic.ha_hasEdition` en `Dynamic.ha_hasIssuance` op de betreffende `IntellectualEntity.WrittenWork` als `ha:hasEdition` en `ha:hasIssuance`, met behoud van de editie- en verschijningsfrequentieconcept-IRI’s en hun SKOS-gegevens. Gebruik geen `ha:Issuance`-concept voor een frequentie.

Voor `Dynamic.ha_hasSpatial` met type `ComplexListField<PositionField>`:

- Exporteer ieder item via `ha:hasSpatial` naar een `ha:Place`-resource. Een Position-map of coördinatenstring is geen geldig vervangend RDF-object.
- Hergebruik een aantoonbare plaatsidentiteit of maak een stabiele lokale Place-resource. Identieke coördinaten of adressen alleen bewijzen geen gedeelde identiteit.
- Lever minstens één taalgetagde `ha:hasName`, met maximaal één naam per taal. Gebruik onderbouwde plaatsbeschrijvingen of een gedocumenteerde adreslabel- en taalregel. Registreer ontbrekende identiteit of taal als uitzondering; de Nederlandse standaard voor rechtennotities geldt hier niet.
- Bewaar Location, Address, Country, Area, SubArea, Postal, Locality, SubLocality, Street en Number, inclusief hun aangeleverde of systeemgegenereerde herkomst. Behoud de coördinatenvolgorde **breedtegraad,lengtegraad**, bijvoorbeeld `51.001139,4.51515`.
- Bewaar Location in native metadata en herkomstgegevens totdat een expliciete RDF-coördinatenmapping is vastgesteld. RDFS declareert `ha:GeoCoordinates`, maar bevat geen coördinatenrelatie of breedte- en lengtegraadpredicaten; bijbehorende SHACL-controles ontbreken.
- Behoud adrescomponenten. Bestaande adrespredicaten horen bij `ha:PostalAddress` en mogen niet rechtstreeks op Place worden gezet. Los Country op naar een aantoonbaar land; verzin geen geografische hiërarchie uit onopgeloste labels.

### R08 — Exporteer ondertiteling, bijschrifttekst en transcript

- Exporteer `PhysicalCarrierField.hasSubtitling` via `ha:hasSubtitling` naar de SubtitlingField-resource. Vertaal `SubtitlingField.type` naar klasse-IRI’s: open → `ha:OpenSubtitling`, closed → `ha:ClosedSubtitling` en onbekende presentatie → `ha:Subtitling`. Behoud objectidentiteit en bekende presentatie, ook bij gekoppelde bestandsobjecten zonder bekende ondertitelingsrol.
- Exporteer `SubtitlingField.hasLanguage` als `ha:hasLanguage` met datatype `xsd:language`. Gebruik voor de inkomende ondertitelingsrelatie een ondersteunde `ha:ImageReel` of het aantoonbaar bijbehorende `premis:File` als onderwerp.
- Exporteer de ongewijzigde TextField-waarde van `Dynamic.ha_hasCaptionText` als `xsd:string` onder `ha:hasCaptionText` op het bijbehorende `premis:File`. Het veld staat in de gesuggereerde configuratie bij `DigitalRepresentation`; het RDF-onderwerp is het bestand.
- Maak voor bijschrifttekst een nieuw `premis:File` als het bestand onbekend is, volgens M08. Registreer ontbrekende verplichte aanmaakdatum, MIME-type, Mediahaven-herkomst en fragmentmetadata als validatie-uitzonderingen; verzin die gegevens niet.
- Exporteer de ongewijzigde TextField-waarde van `Dynamic.ha_hasTranscript` als `xsd:string` onder `ha:hasTranscript` op het bestand met de getranscribeerde inhoud, met maximaal één transcript per bestand. Ook hier bepaalt het invoerveld bij `DigitalRepresentation` niet het RDF-onderwerp.
- Bewaar de transcriptbewering in de herkomstgegevens en registreer een uitzondering als het bestand onbekend is. Maak hiervoor geen nieuw bestand. Los botsingen op wanneer meerdere representaties tekst aan hetzelfde bestand koppelen. Pas deze onderwerpregel ook toe op mee overgenomen transcripten uit eerdere exports, volgens M08.

### R09 — Exporteer rechtenstatussen, verklaringen en licenties

- Exporteer `Dynamic.ha_rightsStatus` via `premis:rightsStatus` naar een afzonderlijke recordspecifieke RightsStatementField-resource, getypeerd als `premis:RightsStatus`. Exporteer `RightsStatementField.basis` via `premis:basis` naar de geselecteerde verklaring uit onderstaande tabel.
- Gebruik de bestaande concepten en SKOS-gegevens uit [rights-statement.skos.ttl](../terms/rights-statement.skos.ttl), met expliciete `ha:RightsStatement`-typering.

| Code in `RightsStatementField.basis` | Concept-IRI |
| --- | --- |
| `InC-RUU` | `https://rightsstatements.org/vocab/InC-RUU/1.0/` |
| `NoC-CR` | `https://rightsstatements.org/vocab/NoC-CR/1.0/` |
| `CNE` | `https://rightsstatements.org/vocab/CNE/1.0/` |
| `InC-OW-EU` | `https://rightsstatements.org/vocab/InC-OW-EU/1.0/` |
| `InC` | `https://rightsstatements.org/vocab/InC/1.0/` |
| `UND` | `https://rightsstatements.org/vocab/UND/1.0/` |
| `PDM` | `https://creativecommons.org/publicdomain/mark/1.0/` |

- Gebruik de volledige codemapping; het laatste URI-segment `1.0` onderscheidt de verklaringen niet.
- Op `DigitalRepresentation` beschrijft de status de digitale representatie zelf. Exporteer bij intellectuele entiteiten daarnaast `ha:hasRightsStatement` naar dezelfde verklaring. Behoud de implementatiecardinaliteit `1..1` voor het rechtenveld; registreer ontbrekende waarden.
- Behoud bestaande statusidentiteiten. Maak anders een deterministische IRI per vastgelegde bewering; voeg statussen van verschillende records niet samen op basis van gelijke verklaringcodes. Behoud andere bestaande statusbeweringen afzonderlijk.
- Exporteer `RightsStatementField.note` als `premis:note` met datatype `rdf:langString` op de recordspecifieke status, afzonderlijk van het gedeelde verklaringsconcept. Behoud tekst en bestaande taaltags. Gebruik `nl` voor tekst zonder taaltag en leg bronvorm en taalregel vast in de herkomstgegevens.
- Exporteer `Dynamic.ha_hasReuseCondition` als `ha:hasReuseCondition` naar de bestaande `premis:License`-IRI die bij de geselecteerde licentiecode hoort. Behoud de relatie op de intellectuele entiteit of digitale representatie waarvoor de licentie is vastgelegd. Houd licenties, ontsluitingsbeleid en rechtenstatussen afzonderlijk.
- Exporteer vastgelegde publiek-domeinstatussen als `ha:PublicDomainStatus`, met behoud van identiteit en metadata, ook bij uit eerdere migraties overgenomen statussen volgens M17. Gebruik een statusresource met een IRI; hergebruik een aantoonbare bestaande status of maak een deterministische IRI per bewering. Het PDM-concept is niet automatisch dezelfde resource als die status.
- Behoud een beschikbare `premis:basis`. De vorm vereist precies één basis-IRI met type `ha:RightsStatement` of `premis:License`; registreer een ontbrekende basis als validatie-uitzondering en behoud de publiek-domeinstatus.
- Behoud taalgetagde `dct:rights`-tekst, auteursrechtvermeldingen en andere niet rechtstreeks gemapte rechtentekst afzonderlijk wanneer die als aanvullende metadata is overgenomen.

### R10 — Exporteer beleid, toestemmingen en verboden

- Exporteer `Dynamic.ha_hasPolicy` op `DigitalRepresentation` via `odrl:hasPolicy` naar de PolicyField-resource, getypeerd als `odrl:Policy`. Behoud of maak een stabiele beleids-IRI en neem beleidsdoelen, acties en volledige voorwaarden over: linkeroperand, operator en rechteroperand.
- Exporteer iedere code in `PolicyField.permission` als `odrl:permission` naar de bestaande IRI onder `https://data.hetarchief.be/id/permission/`. Gebruik de volledige mapping van de 14 codes en laad de bijbehorende acties en voorwaarden uit het [toestemmingsvocabularium](../terms/permission.skos.ttl).
- Exporteer `PolicyField.prohibition` via `odrl:prohibition` naar de afzonderlijke ProhibitionField-resource, getypeerd als `odrl:Prohibition`, met stabiele identiteit, actie, voorwaarden en motivatie. Leid verboden acties of doelgroepen niet af uit alleen een motivatie.
- Exporteer de zeven codes in `ProhibitionField.isMotivatedBy` via `ha:isMotivatedBy` naar bestaande `ha:Motivation`-IRI’s onder `https://data.hetarchief.be/id/motivation/`, volgens onderstaande tabel. Behoud de codes in de herkomstgegevens.

| Code in `ProhibitionField.isMotivatedBy` | Lokale naam van het doelconcept |
| --- | --- |
| `portrait-right` | `portrait-law` |
| `legally-determined` | `legally-defined` |
| `work-product` | `workproduct` |
| `contractual-agreements`, `gdpr-privacy`, `ethics`, `internal-policy` | Ongewijzigd. |

- Gebruik het [motivatievocabularium](../terms/motivation.skos.ttl); maak geen nieuwe IRI’s op basis van afwijkende codespellingen.
- Exporteer `ProhibitionField.note` als `premis:note` met datatype `rdf:langString`, met maximaal één notitie. Behoud de tekst en bestaande taaltags. Gebruik `nl` voor tekst zonder taaltag en leg de oorspronkelijke tekst en taalregel vast in de herkomstgegevens.
- Pas deze Nederlandse taalstandaard uitsluitend toe op verbodsnotities en de rechtenstatusopmerkingen uit R09.

### R11 — Exporteer relaties en getallen en controleer cardinaliteiten

Gebruik voor de relationele `SuggestedField`-definities de volgende richtingen en doelklassen. Een leeg `SuggestedFieldType` betekent hier een native relatie; exporteer de gekoppelde resource als RDF-object.

| Gesuggereerd veld | RDF-relatie en richting |
| --- | --- |
| `Dynamic.ha_hasCarrierRepresentation` | Intellectuele entiteit → `ha:hasCarrierRepresentation` → dragerrepresentatie; bijbehorende inverse `ha:isCarrierRepresentationOf`. |
| `Dynamic.ha_hasMasterRepresentation` | Intellectuele entiteit → `ha:hasMasterRepresentation` → digitale representatie. |
| `Dynamic.ha_hasMezzanineRepresentation` | Intellectuele entiteit → `ha:hasMezzanineRepresentation` → digitale representatie. |
| `Dynamic.ha_hasTranscriptionRepresentation` | Intellectuele entiteit → `ha:hasTranscriptionRepresentation` → digitale representatie. |
| `Dynamic.ha_isMasterRepresentationOf` | Digitale representatie → `ha:isMasterRepresentationOf` → intellectuele entiteit. |
| `Dynamic.ha_isMezzanineRepresentationOf` | Digitale representatie → `ha:isMezzanineRepresentationOf` → intellectuele entiteit. |
| `Dynamic.ha_isTranscriptionRepresentationOf` | Digitale representatie → `ha:isTranscriptionRepresentationOf` → intellectuele entiteit. |
| `Dynamic.ha_hasRenderingRoot` | Digitale representatie → `ha:hasRenderingRoot` → startbestand (`premis:File`) voor weergave. |
| `Dynamic.ha_hasDerivationSource` | Afgeleide digitale representatie → `ha:hasDerivationSource` → bronrepresentatie. |

- Behoud gekoppelde identiteiten, relatieonderscheidingen en de bijbehorende inverse relaties. Houd `ha:fromMediahavenFragment`-herkomstrelaties afzonderlijk van `ha:hasDerivationSource`.
- Behoud de vastgelegde implementatiecardinaliteiten: `hasCarrierRepresentation` is `0..1`, `hasMasterRepresentation` is `1..*`, `hasMezzanineRepresentation` en `hasTranscriptionRepresentation` zijn `0..*`. De drie omgekeerde digitale relaties, `hasRenderingRoot` en `hasDerivationSource` zijn `0..1`.
- Registreer het cardinaliteitsverschil voor `ha:hasRenderingRoot`: de implementatie laat nul of één startbestand toe; de huidige SHACL vereist precies één startbestand en een `ha:includes`-relatie naar dat bestand. Registreer een ontbrekend startbestand als validatie-uitzondering.
- Exporteer `Dynamic.ha_hasIssueNumber` vanuit TextField als `ha:hasIssueNumber` met datatype `xsd:string` op de betreffende `IntellectualEntity.WrittenWork`. Behoud de volledige afleveringsaanduiding, inclusief voorloopnullen en letters. Ontbrekende informatie door een eerdere numerieke omzetting moet bij de configuratiemigratie uit de bron worden hersteld.
- Exporteer `Dynamic.ha_hasChapterNumber` als `ha:hasChapterNumber` met datatype `xsd:integer` op de als dvd-chapter geclassificeerde `IntellectualEntity.Recording`, en `Dynamic.ha_hasPageNumber` als `ha:hasPageNumber` met datatype `xsd:integer` op de als newspaper-issue-page geclassificeerde `IntellectualEntity.WrittenWork`.
- Exporteer `Dynamic.ha_hasNumberOfPages` als `ha:hasNumberOfPages` met datatype `xsd:integer` op `IntellectualEntity.WrittenWork` of `WrittenWorkCarrierRepresentation`, afhankelijk van wat geteld is.
- Valideer de LongField-waarden voor pagina’s, hoofdstukken, tellingen en rangposities als gehele getallen. Gebruik de bij de configuratiemigratie geëxtraheerde paginanummers; registreer ontbrekende of onduidelijke extractieresultaten en niet-gehele waarden als uitzondering, zonder afronding.
- Controleer de vastgelegde cardinaliteiten voor rollen, rechthebbenden, kleurtypen en SubtitlingField-leden en het verschil tussen optionele aanmaakdatums in de configuratie en verplichte datums in de werkvorm. Verzin geen waarden of resource-typen om validatie te laten slagen.

### R12 — Controleer de RDF-export

Controleer vóór ingebruikname:

- Dekking van alle gesuggereerde recordtypen, veldtypen en velddefinities: iedere toepasselijke rij heeft RDF-uitvoer volgens `TargetTerm` en de contextregels, of een geregistreerde uitzondering. De gekozen recordtypes zijn beschikbaar; oude recordtypen en veldnamen zijn geen invoervereiste voor de export.
- Stabiele identiteiten voor rollen, groeperingen, dragers, identificaties, beleid en verboden; behoud van bestaande resources en vastgelegde volgorde. Herhaalde export van dezelfde invoer levert dezelfde identiteiten op.
- Expliciete klasse-IRI’s voor recordtypen en enumselecties, en correcte resource- versus stringuitvoer voor thesauri, codes en identificaties. Lever de benodigde klasse- en conceptdefinities mee.
- Behoud van taal, datumprecisie, decimale precisie en relationele richting; correcte RDF-onderwerpen voor inhoud, digitale representatie, dragerrepresentatie, fysieke drager en bestand, ook wanneer de invoervelden bij een ander recordtype staan.
- De gemelde modeluitbreiding en verschillen met RDFS of SHACL, waaronder `ha:hasAssigningOrganization`, eenheidcodes, beheerdertypering en startbestandcardinaliteit. Behoud de vastgelegde beslissingen uit migration.md en rapporteer afwijkingen.
- RDF 1.1-stringnormalisatie van data én vormen bij RDFLib-validatie van `sh:in` voor identificatiestatussen; gewone strings en expliciete `xsd:string`-literals moeten gelijkwaardig worden behandeld.
- Representatieve gegevens uit de gesuggereerde configuratie en hun geëxporteerde grafen tegenover het afgesproken acceptatieprofiel. De inventarissen volstaan niet om platformconfiguratie, exporterwerking of productiedata te valideren.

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
