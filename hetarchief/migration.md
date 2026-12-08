# Migration legacy ontologies to the new hetarchief model

Prepared from the workspace sources on 24 November 2026. Updated on 27 November 2026 with the migration decisions, on 30 November 2026 with the representation predicate renames and object classification changes, and on 2 December 2026 with the file format, carrier, rights basis and artwork model changes (M03, M05, M17 and M18).

The 3 December 2026 update covers the media fragment predicate rename, file fragment constraints, file-level transcripts, the media-file typing discrepancy, and the decision to use `xsd:decimal` for measurement values (M04, M05, M08 and M09).

The 4 December 2026 review records the implemented SHACL fixes for roles and post holders, carrier settings, dates, multilingual text and language codes, subtitling and file-level text, membership, production methods, places, Mediahaven provenance, representation paths and event messages. Remaining acceptance gaps are identified separately below; the maintainer's migration decisions are unchanged.

The 8 December 2026 update replaces the IIIF digital-representation mapping with an IIIF manifest and its file derivation source (M16). The RDFS predicate pair and corresponding SHACL paths, value class and manifest checks are implemented.

Most used terms have a clear destination in the consolidated `ha:` namespace, while PREMIS, PROV and ODRL terms largely retain their external IRIs. A complete migration cannot be implemented as a namespace replacement: several properties change their value structure or meaning, and some target declarations conflict with the source shapes. The tables below distinguish direct mappings, required transformations and unresolved decisions.

## Scope and evidence

The inventory starts with active `sh:targetClass`, `sh:class` and `sh:path` statements in the source shapes, including nested `sh:or` alternatives and reusable property shapes. It also includes the resource IRIs in `sh:in` lists, because those values must migrate with their properties. Comments, unused prefix declarations, SHACL machinery and ontology-document metadata are excluded. A term occurring in several files has one crosswalk entry. Datatypes retain their IRIs unless a specific conversion is identified below.

| Code | Source shape file | Distinct classes used | Distinct properties used |
| --- | --- | ---: | ---: |
| D | `description/description.shacl.ttl` | 49 | 105 |
| E | `events/events.shacl.ttl` | 9 | 18 |
| O | `objects/objects.shacl.ttl` | 16 | 50 |
| G | `organizations/organizations.shacl.ttl` | 18 | 42 |
| R | `rights/rights.shacl.ttl` | 16 | 17 |

The five source files contain **90 distinct classes and 211 distinct properties**. Counts overlap between source files and must not be summed.

Destinations were checked against `hetarchief/model.rdfs.ttl` and its three imported extracts: `hetarchief/external/premis.rdfs.ttl`, `hetarchief/external/prov.rdfs.ttl` and `hetarchief/external/odrl.rdfs.ttl`. Legacy RDFS definitions in the five source directories and `ontologies/` clarify meaning where necessary; selected local SKOS files clarify enumerated values. Terms defined only in legacy RDFS, but never used by the source shapes, are outside this crosswalk. In particular, no `haEvt:` classes or properties occur in the event shapes.

The crosswalk uses the RDFS model and the target vocabularies in `hetarchief/terms/` to determine target mappings. The target shape file `hetarchief/model.shacl.ttl` parses as Turtle and implements the fixes recorded in the 4 December review and the 8 December IIIF update. Complete the remaining acceptance checks for numeric speed measurements, ODRL numeric datatypes, unsupported carrier subjects and files without required metadata before accepting migrated data. Regenerate `hetarchief/model.linkml.yaml` from the aligned model and shapes. Production data profiling is part of the execution plan.

An explicit `owl:equivalentClass` or `owl:equivalentProperty` is stronger evidence than `rdfs:seeAlso`. The latter helps identify a candidate but does not assert equivalence. Local renames were checked against definitions and comments. RDFS domain/range statements imply types; they are not validation constraints. Conflicting declarations below therefore identify both semantic risks and decisions needed before a migration validation profile can be written.

## Rules for Naming and labels

| Source construct | Target convention | Example |
| --- | --- | --- |
| Class | Singular `PascalCase` | `ha:DigitalRepresentation` |
| Direct property | Active third-person `lowerCamelCase` | `ha:creates` |
| Existing reverse property | Configured reverse name in `lowerCamelCase` | `ha:isCreatedBy` |
| Possession or part relation | Use `has…` or the configured reverse expression | `ha:hasName`, `ha:hasPart`, `ha:isPartOf` |
| Named shape or ontology | `PascalCase` | `ha:PersonShape`, `ha:PersonHasNameShape` |
| Scheme or Concept | `kebab-case` for new model terms. Preserve existing SKOS concept IRIs. | `ha:available-for-consultation` |
| Boolean property | Express what `true` affirms. Use `is…` for a state or `has…` for presence. Rewrite capability (`can…`) as state or presence. | `ha:isPublic`, `ha:hasMissingAudioReels`, `ha:isReusable` |

- Apply configured acronyms, irregular verbs, per-URI overrides, and names for existing inverse pairs. 
- Keep the source inverse axioms and create no new inverse properties. 
- Align English `rdfs:label` and `sh:name` with the configured label for remapped terms. 
- Preserve Dutch and French text, contextual names and constraints on anonymous shapes, literal lexical forms, and list order. 
- Resolve relative IRIs against the source base and keep blank-node identities scoped to each source file.
- Identify Boolean properties from `rdfs:range xsd:boolean` or `sh:datatype xsd:boolean` and flag conflicting datatype declarations. The current exporter takes property names from its naming configuration. For example, it maps `https://data.hetarchief.be/ns/description/hasMissingAudioReels` to `https://data.hetarchief.be/ns/hasMissingAudioReels` through a configured name.

## Status legend

| Status | Meaning and migration action |
| --- | --- |
| MAP | Destination is sufficiently clear for a direct term replacement in the stated context. Preserve subject/object direction and literal values. |
| KEEP | Keep the same IRI. External or foundational vocabulary remains in use; linked classes and controlled values can still change. |
| CHANGE | Destination is clear, but apply the stated structural or value transformation. |
| REVIEW | **Uncertain mapping, unresolved conversion, or target-model conflict.** The stated destination is a candidate, not an instruction to transform blindly. |
| UNMAPPED | **No adequate supported destination identified.** Retain the original statement in a legacy/provenance graph until a decision is recorded. |

`M01`–`M18` refer to the decisions and transformation rules after the crosswalk. A MAP or KEEP row does not override a linked issue or the cross-cutting checks in the execution plan.

## Namespace key

Prefixes identify exact IRIs; spelling, case, `http`/`https` and trailing separators matter.

The RDFS file opens with a different `ha:` binding and rebinds it to `https://data.hetarchief.be/ns/` before the ontology statements. The parsed model uses the namespace below.

| Prefix | Namespace |
| --- | --- |
| `ha` | `https://data.hetarchief.be/ns/` |
| `haDes` | `https://data.hetarchief.be/ns/description/` |
| `haObj` | `https://data.hetarchief.be/ns/object/` |
| `haOrg` | `https://data.hetarchief.be/ns/organization/` |
| `haRig` | `https://data.hetarchief.be/ns/rights/` |
| `haTer` | `https://data.hetarchief.be/ns/terms/` |
| `iiif` | `http://iiif.io/api/presentation/3#` |
| `mh` | `https://data.hetarchief.be/ns/mediahaven/` |
| `schema` | `https://schema.org/` |
| `premis` | `http://www.loc.gov/premis/rdf/v3/` |
| `prov` | `http://www.w3.org/ns/prov#` |
| `odrl` | `http://www.w3.org/ns/odrl/2/` |
| `org` | `http://www.w3.org/ns/org#` |
| `dct` | `http://purl.org/dc/terms/` |
| `ebucore` | `http://www.ebu.ch/metadata/ontologies/ebucore/ebucore#` |
| `edm` | `http://www.europeana.eu/schemas/edm/` |
| `bf` | `http://id.loc.gov/ontologies/bibframe/` |
| `foaf` | `http://xmlns.com/foaf/0.1/` |
| `rel` | `http://id.loc.gov/vocabulary/preservation/relationshipSubType/` |
| `evtAgRole` | `http://id.loc.gov/vocabulary/preservation/eventRelatedAgentRole/` |
| `evtObjRole` | `http://id.loc.gov/vocabulary/preservation/eventRelatedObjectRole/` |
| `evtOutcome` | `http://id.loc.gov/vocabulary/preservation/eventOutcome/` |
| `copyrightStatus` | `http://id.loc.gov/vocabulary/preservation/copyrightStatus/` |
| `skos` | `http://www.w3.org/2004/02/skos/core#` |
| `rdf` | `http://www.w3.org/1999/02/22-rdf-syntax-ns#` |
| `xsd` | `http://www.w3.org/2001/XMLSchema#` |
| `edtf` | `http://id.loc.gov/datatypes/edtf/` |

## Class crosswalk

These rows cover both shape targets and classes allowed as property values. Replace class IRIs in `rdf:type` assertions and relevant class references; this does not authorize changing resource instance IRIs.

### Legacy description classes

| Source term | Target term / action | Status | Used in | Notes |
| --- | --- | --- | --- | --- |
| `haDes:2DArtwork` | Classify content and carrier separately | **CHANGE** | D | Preserve the two-dimensional distinction as a classification concept (M18). |
| `haDes:3DArtwork` | Classify content and carrier separately | **CHANGE** | D | Preserve the three-dimensional distinction as a classification concept (M18). |
| `haDes:Audio` | `ha:Recording` | **CHANGE** | D | Preserve the audio distinction as a classification concept (M18). |
| `haDes:AudioReel` | `ha:SoundReel` | **MAP** | D | Explicit rename. Review legacy aspect ratios on these reels under M05. |
| `haDes:AudiovisualCarrier` | `ha:AudiovisualCarrier` | **MAP** | D | The target class is disjoint with each of `ha:ImageReel` and `ha:SoundReel`. Review records with overlapping source types (M05). |
| `haDes:AudiovisualCarrierRepresentation` | `ha:AudiovisualAndPhotoCarrierRepresentation` | **CHANGE** | D | For non-film carriers. Classify by actual medium and preserve the former distinction (M18). |
| `haDes:DVD` | `ha:Recording` | **CHANGE** | D | Classify the recorded content and preserve the DVD distinction (M18). |
| `haDes:DVDChapter` | `ha:Recording` | **CHANGE** | D | Preserve the chapter classification, number and structural relationship (M18). |
| `haDes:Film` | `ha:Recording` | **CHANGE** | D | Classify the content and its film carrier representation separately (M18). |
| `haDes:FilmCarrierRepresentation` | `ha:FilmCarrierRepresentation` | **MAP** | D | — |
| `haDes:Image` | `ha:Recording`, `ha:WrittenWork` or `premis:IntellectualEntity` | **CHANGE** | D | Classify by content and preserve the image distinction (M18). |
| `haDes:ImageReel` | `ha:ImageReel` | **MAP** | D | — |
| `haDes:MaterialArtwork` | Classify content and carrier separately | **CHANGE** | D | Preserve the artwork classification (M18). |
| `haDes:NewspaperIssue` | `ha:WrittenWork` | **CHANGE** | D | Preserve the issue classification and its edition, frequency and issue number (M10/M11/M18). |
| `haDes:NewspaperIssuePage` | `ha:WrittenWork` | **CHANGE** | D | Preserve the logical page classification, number and structural relationship (M18). |
| `haDes:RoleName` | `ha:RoleType` | **MAP** | D | Controlled role concept; M02. |
| `haDes:SilentFilm` | `ha:Recording` | **CHANGE** | D | Preserve the silent-film distinction as a classification concept (M18). |
| `haDes:SoundFilm` | `ha:Recording` | **CHANGE** | D | Preserve the sound-film distinction as a classification concept (M18). |
| `haDes:Video` | `ha:Recording` | **CHANGE** | D | Preserve the video distinction as a classification concept (M18). |
| `haDes:WrittenWorkCarrierRepresentation` | `ha:WrittenWorkCarrierRepresentation` | **MAP** | D | — |

### Legacy object classes

| Source term | Target term / action | Status | Used in | Notes |
| --- | --- | --- | --- | --- |
| `haObj:CarrierRepresentation` | `ha:CarrierRepresentation` | **MAP** | D, O | — |
| `haObj:DigitalRepresentation` | `ha:DigitalRepresentation` | **MAP** | D, O, R | — |
| `haObj:FragmentRepresentation` | `ha:MediaFragment` | **MAP** | O | Preserve links to the intellectual entity and source file; M04. |
| `haObj:LocalIdentifier` | `ha:LocalIdentifier` | **MAP** | O | — |
| `haObj:PhysicalCarrier` | `ha:PhysicalCarrier` | **MAP** | D, O | — |
| `mh:Fragment` | `ha:MediahavenFragment` | **MAP** | O | — |
| `mh:Record` | `ha:MediahavenRecord` | **MAP** | O | — |

### Legacy organization and rights classes

| Source term | Target term / action | Status | Used in | Notes |
| --- | --- | --- | --- | --- |
| `haOrg:ContentPartner` | `ha:ContentPartner` | **MAP** | D, G | — |
| `haOrg:DigitizationPartner` | `ha:DigitizationPartner` | **MAP** | G | — |
| `haOrg:EducationalPartner` | `ha:EducationalPartner` | **MAP** | G | — |
| `haOrg:Logo` | `ha:Logo` | **MAP** | G | — |
| `haOrg:OrganizationType` | `ha:OrganizationType` | **MAP** | G | — |
| `haOrg:ProjectPartner` | `ha:ProjectPartner` | **MAP** | G | — |
| `haOrg:ServiceConsumer` | `ha:ServiceConsumer` | **MAP** | G | — |
| `haOrg:ServiceProvider` | `ha:ServiceProvider` | **MAP** | G | — |
| `haRig:ContentRange` | `ha:ContentScope` | **MAP** | R | — |
| `haRig:MetadataRange` | `ha:MetadataScope` | **MAP** | R | - |
| `haRig:Motivation` | `ha:Motivation` | **MAP** | R | — |
| `haRig:UserGroup` | `ha:UserGroup` | **MAP** | R | — |

### External descriptive and organization classes

| Source term | Target term / action | Status | Used in | Notes |
| --- | --- | --- | --- | --- |
| `copyrightStatus:pub` | `ha:PublicDomainStatus` | **MAP** | R | Always map the public-domain status. Retype existing instances and convert direct status values to links to typed instances (M17). |
| `dct:FileFormat` | `ha:FileFormat` | **MAP** | O | `ha:FileFormat` is equivalent to `dct:FileFormat` and is a subclass of `skos:Concept` (M03). |
| `dct:RightsStatement` | `ha:RightsStatement` | **MAP** | R | `ha:RightsStatement` is now a subclass of `premis:RightsBasis` (M17). |
| `ebucore:Annotation` | `ha:Annotation` | **MAP** | D | — |
| `ebucore:ClosedCaptions` | `ha:ClosedSubtitling` | **CHANGE** | D | **Maintainer decision.** Map closed captions to general closed subtitles. |
| `ebucore:MediaFragment` | `ha:MediaFragment` | **MAP** | D | Covers spatial and temporal fragments; M04. |
| `ebucore:OpenCaptions` | `ha:OpenSubtitling` | **MAP** | D | **Maintainer decision.** Map open captions to general open subtitles. |
| `ebucore:TextAnnotation` | `ha:TextAnnotation` | **MAP** | D | — |
| `org:Organization` | `ha:Organization` | **MAP** | D, E, G | — |
| `org:OrganizationalUnit` | `ha:OrganizationalUnit` | **MAP** | G | — |
| `org:Post` | `ha:Post` | **MAP** | G | Each post must have at least one holder typed as `ha:Person` (M02). |
| `org:Role` | `ha:RoleType` | **MAP** | G | - |
| `org:Site` | `ha:Site` | **MAP** | G | — |
| `schema:ArchiveComponent` | `ha:ArchiveComponent` | **MAP** | D | — |
| `schema:Brand` | `ha:Brand` | **MAP** | D, E | — |
| `schema:BroadcastEvent` | `ha:BroadcastEvent` | **MAP** | D | — |
| `schema:Collection` | `ha:Collection` | **MAP** | D | The target class is a subclass of `ha:Thing`. |
| `schema:ContactPoint` | `ha:ContactPoint` | **MAP** | G | — |
| `schema:Country` | `ha:Country` | **MAP** | G | The target class is a subclass of `ha:Place` (M12). |
| `schema:CreativeWork` | `premis:IntellectualEntity` or the applicable grouping class | **CHANGE** | D | Type unclassified membership parents as `ha:Collection`. In other contexts, determine whether the resource describes a work or a grouping (M10). |
| `schema:CreativeWorkSeason` | `ha:Season` | **MAP** | D | — |
| `schema:CreativeWorkSeries` | `ha:Series` | **MAP** | D | — |
| `schema:Episode` | `ha:Episode` | **MAP** | D | Subclass of `ha:Thing`. Can be both a member and a parent (M10). |
| `schema:Newspaper` | `ha:Newspaper` | **MAP** | D | — |
| `schema:PerformanceRole` | `ha:CastMemberEntry` | **MAP** | D | Preserve the cast entry and its performer link (M02). |
| `schema:Person` | `ha:Person` | **MAP** | D, E, G | — |
| `schema:Place` | `ha:Place` | **MAP** | D | — |
| `schema:PostalAddress` | `ha:PostalAddress` | **MAP** | G | — |
| `schema:QuantitativeValue` | `ha:QuantitativeValue` | **MAP** | D, O | — |
| `schema:Role` | `ha:Role` | **CHANGE** | D | Preserve role identity and move its agent link to rdf:value; M02. |
| `schema:Thing` | `ha:Thing` by default or the applicable agent class | **CHANGE** | D | Use `ha:Person`, `ha:Organization` or `ha:Agent` in agent contexts under M02. |
| `skos:Concept` | `skos:Concept` | **KEEP** | D, G, R | Used by the target model; preserve concept identities and SKOS descriptions. |

### External classes retained through imports

| Source term | Target term / action | Status | Used in | Notes |
| --- | --- | --- | --- | --- |
| `odrl:Action` | `odrl:Action` | **KEEP** | R | Retained in the imported external ontology. |
| `odrl:Constraint` | `odrl:Constraint` | **KEEP** | R | Retained in the imported external ontology. |
| `odrl:Permission` | `odrl:Permission` | **KEEP** | R | Retained in the imported external ontology. |
| `odrl:Policy` | `odrl:Policy` | **KEEP** | R | Retained in the imported external ontology. |
| `odrl:Prohibition` | `odrl:Prohibition` | **KEEP** | R | Retained in the imported external ontology. |
| `premis:Event` | `premis:Event` | **KEEP** | E | Retained in the imported external ontology. |
| `premis:File` | `premis:File` | **KEEP** | D, O, R | Retained in the imported external ontology. |
| `premis:Fixity` | `premis:Fixity` | **KEEP** | O | Retained in the imported external ontology. |
| `premis:HardwareAgent` | `premis:HardwareAgent` | **KEEP** | E | Preserve the class assertion. The extract has removed the `owl:sameAs` link to `ha:hardwareAgentType` (M13). |
| `premis:IntellectualEntity` | `premis:IntellectualEntity` | **KEEP** | D, O, R | Retained in the imported external ontology. |
| `premis:License` | `premis:License` | **KEEP** | R | The imported PREMIS extract now makes it a subclass of `premis:RightsBasis` (M17). |
| `premis:Object` | `premis:Object` | **KEEP** | E, O | Retained in the imported external ontology. |
| `premis:OutcomeStatus` | `premis:OutcomeStatus` | **KEEP** | E | Retained in the imported external ontology. |
| `premis:Representation` | `premis:Representation` | **KEEP** | D, O | Retained in the imported external ontology. |
| `premis:RightsStatus` | `premis:RightsStatus` | **KEEP** | R | Retained in the imported external ontology. |
| `premis:SoftwareAgent` | `premis:SoftwareAgent` | **KEEP** | E | Retained in the imported external ontology. |
| `premis:StorageLocation` | `premis:StorageLocation` | **KEEP** | O | Retained in the imported external ontology. |
| `premis:StorageMedium` | `premis:StorageMedium` | **KEEP** | O | Retained in the imported external ontology. |
| `prov:Activity` | `prov:Activity` | **KEEP** | E | Retained in the imported external ontology. |

## Property crosswalk

Apply mappings by subject type and graph context. In particular, the same contribution property on a work and on a role wrapper has different migration actions. The source-file column identifies every shape file where the predicate occurs.

### Legacy description properties

| Source term | Target term / action | Status | Used in | Notes |
| --- | --- | --- | --- | --- |
| `haDes:aspectRatio` | `ha:hasAspectRatio` on `ha:ImageReel` or `ha:AudiovisualCarrier` | **MAP**| D | Preserve the string on eligible carriers. Review values on legacy audio reels (M05). |
| `haDes:audioNoiseReduction` | `ha:hasAudioNoiseReduction` on `ha:AudiovisualCarrier` | **MAP** | D | Preserve the string. Review other subject types under M05. |
| `haDes:audioRecordingSpeed` | `ha:hasAudioRecordingSpeed` on `ha:AudiovisualCarrier` | **MAP** | D | Preserve all speed concept IRIs. Review other subject types and align numeric speed validation (M05). |
| `haDes:broadcastingOrganization` | `ha:hasBroadcastingOrganization` | **MAP** | D | Keep on the recording (M18). |
| `haDes:chapterNumber` | `ha:hasChapterNumber` | **MAP** | D | Keep the integer on the chapter recording (M18). |
| `haDes:coloringType` | `ha:hasFilmColorType` | **MAP** | D | — |
| `haDes:executor` | `ha:hasExecutor` | **CHANGE** | D | On a work, rename; on a role, move the agent link to rdf:value; M02. |
| `haDes:hasMissingAudioReels` | `ha:hasMissingSoundReels` | **MAP** | D | Preserve `xsd:boolean` on the film carrier representation (M18). |
| `haDes:hasMissingImageReels` | `ha:hasMissingImageReels` | **MAP** | D | Preserve `xsd:boolean` on the film carrier representation (M18). |
| `haDes:iec60094Type` | `ha:hasIEC60094Type` | **MAP** | D | — |
| `haDes:licenseDistributor` | `ha:hasLicenseDistributor` | **CHANGE** | D | Preserve the agent link and apply M02 typing. |
| `haDes:numberOfAudioChannels` | `ha:hasNumberOfAudioChannels` | **MAP** | D | Keep on the film or audiovisual and photo carrier representation (M18). |
| `haDes:numberOfAudioTracks` | `ha:hasNumberOfAudioTracks` | **MAP** | D | Keep on the film or audiovisual and photo carrier representation (M18). |
| `haDes:numberOfMissingAudioReels` | `ha:hasNumberOfMissingSoundReels` | **MAP** | D | Keep on the film carrier representation (M18). |
| `haDes:numberOfMissingImageReels` | `ha:hasNumberOfMissingImageReels` | **MAP** | D | Keep on the film carrier representation (M18). |
| `haDes:numberOfPages` | `ha:hasNumberOfPages` | **CHANGE** | D | Keep on the written work or move to its written-work carrier representation according to what was counted (M18). |
| `haDes:numberOfReels` | `ha:hasNumberOfReels` | **MAP** | D | Keep on the film carrier representation (M18). |
| `haDes:owner` | `ha:hasOwner` or `ha:hasRightsHolder` | **CHANGE** | D | Move ownership of the physical embodiment to the carrier representation. Use the rights-holder predicate for rights in the work and apply M02 agent typing (M18). |
| `haDes:pageNumber` | `ha:hasPageNumber` | **CHANGE** | D | Keep on the logical page and check conversion to `xsd:integer` (M18). |

### Legacy object and Mediahaven properties

| Source term | Target term / action | Status | Used in | Notes |
| --- | --- | --- | --- | --- |
| `haObj:hasAccessCopy` | `ha:hasAccessRepresentation` | **MAP** | O | M16. |
| `haObj:hasCarrierCopy` | `ha:hasCarrierRepresentation` | **MAP** | D, O | — |
| `haObj:hasFragmentRepresentation` | `ha:isRepresentedByMediaFragment` | **MAP** | O | Preserves the direction from the intellectual entity to the `ha:MediaFragment` that represents its content (M04). |
| `haObj:hasIIIFCopy` | `ha:isRepresentedByIIIFManifest` | **CHANGE** | O | Link the intellectual entity to an `iiif:Manifest` with a `premis:File` derivation source; preserve direction (M16). |
| `haObj:hasMasterCopy` | `ha:hasMasterRepresentation` | **MAP** | O | M16. |
| `haObj:hasMezzanineCopy` | `ha:hasMezzanineRepresentation` | **MAP** | O | M16. |
| `haObj:hasTranscriptionCopy` | `ha:hasTranscriptionRepresentation` | **MAP** | O | M16. |
| `haObj:isAccessCopyOf` | `ha:isAccessRepresentationOf` | **MAP** | O | Preserve representation-to-intellectual-entity direction (M16). |
| `haObj:isCarrierCopyOf` | `ha:isCarrierRepresentationOf` | **MAP** | O | — |
| `haObj:isFragmentRepresentationOf` | `ha:isFragmentRepresentationOf` | **MAP** | O | Links the `ha:MediaFragment` to the intellectual entity it represents; M04. |
| `haObj:isIIIFCopyOf` | `ha:isIIIFManifestOf` | **CHANGE** | O | Link the `iiif:Manifest` back to the `premis:IntellectualEntity`; preserve direction and resolve the file derivation source (M16). |
| `haObj:isMasterCopyOf` | `ha:isMasterRepresentationOf` | **MAP** | O | M16. |
| `haObj:isMezzanineCopyOf` | `ha:isMezzanineRepresentationOf` | **MAP** | O | M16. |
| `haObj:isTranscriptionCopyOf` | `ha:isTranscriptionRepresentationOf` | **MAP** | O | M16. |
| `haObj:preservationProblem` | `ha:hasPreservationProblem` | **MAP** | D | — |
| `haObj:primaryIdentifier` | `ha:hasPrimaryLocalIdentifier` | **MAP** | O | Primary identifier node stays distinct from generic identifier links; M01. |
| `mh:record` | `ha:hasRecord` | **MAP** | O | — |
| `mh:tenantName` | `ha:hasTenantName` | **MAP** | G | — |

### Legacy organization and rights properties

| Source term | Target term / action | Status | Used in | Notes |
| --- | --- | --- | --- | --- |
| `haOrg:hasAccountManager` | `ha:hasAccountManager` | **MAP** | G | — |
| `haOrg:hasLogo` | `ha:hasLogo` | **MAP** | G | — |
| `haOrg:hasPreference` | `ha:hasPreference` | **MAP** | G | — |
| `haOrg:isAccountManagerOf` | `ha:isAccountManagerOf` | **MAP** | G | — |
| `haOrg:requestForm` | `ha:hasContentRequestFormTemplate` | **MAP** | G | **Maintainer decision.** Preserve existing templates, including plain URLs. |
| `haOrg:sector` | `ha:hasSector` | **MAP** | G | — |
| `haRig:isMotivatedBy` | `ha:isMotivatedBy` | **MAP** | R | — |

### External organization properties

| Source term | Target term / action | Status | Used in | Notes |
| --- | --- | --- | --- | --- |
| `org:classification` | `ha:classifiesAs` | **MAP** | G | — |
| `org:hasPost` | `ha:hasPost` | **MAP** | G | — |
| `org:hasPrimarySite` | `ha:hasPrimarySite` | **MAP** | G | — |
| `org:hasSite` | `ha:hasSite` | **MAP** | G | — |
| `org:hasUnit` | `ha:hasUnit` | **MAP** | G | — |
| `org:holds` | `ha:holds` | **MAP** | G | Preserve the person-to-post link. Its inverse entails the post's `rdf:value` to that person (M02). |
| `org:identifier` | `ha:hasIdentifier` | **MAP** | G | Preserve the source string (M01). |
| `org:postIn` | `ha:isPostIn` | **MAP** | G | — |
| `org:role` | `ha:hasRoleType` | **MAP** | G | Preserve the optional role-type concept. The holder is required independently (M02). |
| `org:siteAddress` | `ha:hasSiteAddress` | **MAP** | G | — |
| `org:siteOf` | `ha:isSiteOf` | **MAP** | G | — |
| `org:unitOf` | `ha:isUnitOf` | **MAP** | G | — |

### Schema.org properties

| Source term | Target term / action | Status | Used in | Notes |
| --- | --- | --- | --- | --- |
| `schema:about` | `ha:isAbout` | **MAP** | D | — |
| `schema:abstract` | `ha:hasAbstract` | **MAP** | D | Preserve language tags. The target uses `ha:hasDescription` as its superproperty (M07). |
| `schema:actor` | `ha:hasCastMember` | **CHANGE** | D | Link the recording to the cast entry and move the performer link to `rdf:value` (M02/M18). |
| `schema:addressCountry` | `ha:hasAddressCountry` | **CHANGE** | G | Preserve country nodes; resolve literal countries to entities; M12. |
| `schema:addressLocality` | `ha:hasAddressLocality` | **MAP** | G | — |
| `schema:addressRegion` | `ha:hasAddressRegion` | **MAP** | G | — |
| `schema:alternateName` | `ha:hasAlternateName` | **MAP** | D | Preserve language-tagged alternate names on intellectual entities and newspapers (M07). |
| `schema:artMedium` | `ha:hasMaterial` and, where needed, `ha:classifiesAs` | **CHANGE** | D | Record the carrier material and preserve artistic-medium details and language-tagged wording through SKOS (M18). |
| `schema:artform` | `ha:classifiesAs` | **CHANGE** | D | Use a SKOS concept on the carrier representation and preserve the wording and language tags (M18). |
| `schema:birthDate` | `ha:hasBirthDate` | **CHANGE** | G | Validate and retype the EDTF literal while preserving its lexical form (M06). |
| `schema:birthPlace` | `ha:hasBirthPlace` | **CHANGE** | G | Target now uses `ha:Place`. Source literal must become a resolved place entity (M12). |
| `schema:brand` | `ha:hasBrand` | **MAP** | D, E | — |
| `schema:caption` | `ha:hasCaptionText` | **CHANGE** | D | Move the caption from its digital representation to the corresponding `premis:File` (M08). |
| `schema:characterName` | `ha:hasCharacterName` | **MAP** | D | — |
| `schema:collectionSize` | `ha:hasCollectionSize` | **CHANGE** | D | Require nonnegative values; retype valid integers to xsd:nonNegativeInteger. |
| `schema:contactPoint` | `ha:hasContactPoint` | **MAP** | G | — |
| `schema:contactType` | `ha:hasContactType` | **MAP** | G | — |
| `schema:containedInPlace` | `ha:isContainedInPlace` | **MAP** | D | — |
| `schema:contributor` | `ha:hasContributor` | **CHANGE** | D | On a work, rename; on a role, move the agent link to rdf:value; M02. |
| `schema:copyrightHolder` | `ha:hasRightsHolder` | **CHANGE** | D | Preserve the rights-holder link and apply M02 typing, with `ha:Agent` as the fallback. |
| `schema:copyrightNotice` | No exact target | **UNMAPPED** | D | No dedicated notice predicate as no longer relevant. Replaced by broader rights classes. |
| `schema:copyrightYear` | Preserve the legacy year in provenance | **UNMAPPED** | D | A year alone cannot supply the `xsd:dateTime` expected by `ha:hasCopyrightDate` (M06). |
| `schema:creator` | `ha:hasCreator` | **CHANGE** | D, O | Rename work-to-role links and use `rdf:value` for role-to-agent links (M02). On `premis:Fixity`, resolve every creator string to an `ha:Agent` resource (M13). |
| `schema:creditText` | `ha:hasCreditText` | **MAP** | D | Preserve language tags; target range now agrees; M07. |
| `schema:dateCreated` | `ha:hasCreationDate` | **CHANGE** | D, O | Normalize to `edtf:EDTF` where lossless. Keep dates on their original subjects, including files and Mediahaven fragments (M06). |
| `schema:dateDeleted` | `ha:hasDeletionDate` | **MAP** | O | Mediahaven fragment deletion timestamp; preserve xsd:dateTime. |
| `schema:dateModified` | `ha:hasModificationDate` | **MAP** | O | Mediahaven fragment modification timestamp; preserve xsd:dateTime. |
| `schema:datePublished` | `ha:hasPublicationDate` | **CHANGE** | D | Normalize level-specific literals to `edtf:EDTF` on written works, recordings and digital representations (M06/M18). |
| `schema:deathDate` | `ha:hasDeathDate` | **CHANGE** | G | Validate and retype the EDTF literal while preserving its lexical form (M06). |
| `schema:deathPlace` | `ha:hasDeathPlace` | **CHANGE** | G | Source literal must become a resolved place entity; M12. |
| `schema:depth` | `ha:hasDepth` | **CHANGE** | D | Record the physical measurement on the physical carrier (M05/M18). |
| `schema:description` | `ha:hasDescription` | **MAP** | D | Preserve language-tagged descriptions on the original subjects, including physical carriers, files, representations and collections (M07). |
| `schema:duration` | `ha:hasDuration` | **MAP** | D, O | Preserve `xsd:duration` on recordings, files and media fragments (M04/M18). |
| `schema:email` | `ha:hasEmail` | **MAP** | G | — |
| `schema:endDate` | `ha:hasEndDate` | **MAP** | D | Preserve `xsd:dateTime` on newspapers (M06). |
| `schema:endTime` | `ha:hasEndOffset` | **CHANGE** | D, O | Convert confirmed media-relative offsets to `xsd:decimal` seconds (M04). |
| `schema:familyName` | `ha:hasFamilyName` | **MAP** | G | — |
| `schema:genre` | `ha:hasGenre` | **MAP** | D | Preserve language tags; target range now agrees; M07. |
| `schema:givenName` | `ha:hasGivenName` | **MAP** | G | — |
| `schema:hasPart` | `ha:hasPart` | **CHANGE** | D | For collection or episode membership concerning a physical embodiment, use the carrier representation as the member. Apply the collection fallback to unclassified parents (M10/M18). |
| `schema:height` | `ha:hasHeight` | **CHANGE** | D, O | Preserve measurement nodes on files and media fragments. Record physical carrier measurements on the carrier (M05/M18). |
| `schema:identifier` | `ha:hasIdentifier` | **MAP** | D, O | Preserve the source string, including leading zeroes and both Mediahaven identifier contexts (M01). |
| `schema:inLanguage` | `ha:hasLanguage` | **CHANGE** | D | Keep each code on its mapped subject and retype it as `xsd:language` after validation (M07/M08). |
| `schema:instrument` | `ha:hasInstrument` | **MAP** | E | — |
| `schema:isPartOf` | `ha:isPartOf` | **CHANGE** | D | Use the same member types as `ha:hasPart` and preserve the member-to-parent direction. Type unclassified parents as `ha:Collection` (M10/M18). |
| `schema:issueNumber` | `ha:hasIssueNumber` | **MAP** | D | Preserve the exact `xsd:string` designation on the mapped newspaper issue (M10). |
| `schema:keywords` | `ha:hasKeywords` | **MAP** | D | Preserve language tags; target range now agrees; M07. |
| `schema:license` | `ha:hasReuseCondition` | **MAP** | D | Preserve license IRIs and use the target license vocabulary (M17). |
| `schema:locationCreated` | `ha:hasCreationPlace` | **MAP** | D | The collection domain covers newspapers. Preserve the place IRI and apply the `ha:Place` class mapping (M12). |
| `schema:logo` | `ha:hasLogo` | **MAP** | G | — |
| `schema:maintainer` | `ha:hasMaintainer` | **MAP** | D | — |
| `schema:material` | `ha:hasMaterial` | **MAP** | D | — |
| `schema:materialExtent` | `ha:hasMaterialExtent` | **MAP** | D | — |
| `schema:mentions` | `ha:mentions` | **MAP** | D | — |
| `schema:model` | `ha:hasModel` | **MAP** | E | Preserve `xsd:string` values on hardware and software agents (M13). |
| `schema:name` | `ha:hasName` | **CHANGE** | D, E, G | Preserve language-tagged names, including on physical carriers and PREMIS hardware and software agents. Tag plain-string country names with `nl` (M07). |
| `schema:position` | `ha:hasPosition` | **MAP** | D | Preserve `xsd:integer`. The collection domain covers the mapped series (M10). |
| `schema:postOfficeBoxNumber` | `ha:hasPostOfficeBoxNumber` | **MAP** | G | — |
| `schema:postalCode` | `ha:hasPostalCode` | **MAP** | G | — |
| `schema:producer` | `ha:hasProducer` | **CHANGE** | D | Rename work links and move role-to-agent links to `rdf:value` (M02). |
| `schema:publisher` | `ha:hasPublisher` | **CHANGE** | D | Rename links on written works, recordings and newspaper series. Move role-to-agent links to `rdf:value` (M02/M18). |
| `schema:roleName` | `ha:hasRoleType` | **MAP** | D | Preserve `xsd:string` names and concept IRIs when present. Apply the `ha:RoleType` class mapping to concepts (M02). |
| `schema:seasonNumber` | `ha:hasSeasonNumber` | **MAP** | D | Preserve `xsd:integer` on the mapped `ha:Season` (M10). |
| `schema:serialNumber` | `ha:hasSerialNumber` | **MAP** | E | Preserve the string under the dedicated serial-number predicate (M01). |
| `schema:spatial` | `ha:hasSpatial` | **MAP** | D | Keep the place IRI and apply the `ha:Place` class mapping (M12). |
| `schema:startDate` | `ha:hasStartDate` | **MAP** | D | Preserve `xsd:dateTime` on newspapers (M06). |
| `schema:startTime` | `ha:hasStartOffset` | **CHANGE** | D, O | Convert confirmed media-relative offsets to `xsd:decimal` seconds (M04). |
| `schema:streetAddress` | `ha:hasStreetAddress` | **MAP** | G | — |
| `schema:telephone` | `ha:hasTelephone` | **MAP** | G | — |
| `schema:temporal` | `ha:hasTemporal` | **MAP** | D | Preserve language tags. The coverage superproperty now accommodates `rdf:langString` (M07). |
| `schema:thumbnailUrl` | `ha:hasThumbnailURL` | **MAP** | D | Preserve the source IRI (M07). |
| `schema:transcript` | `ha:hasTranscript` | **CHANGE** | D | Move the transcript string from the digital representation to the corresponding `premis:File` (M08). |
| `schema:unitCode` | `ha:hasUnitCode` | **MAP** | D | — |
| `schema:unitText` | `ha:hasUnitText` | **MAP** | D | — |
| `schema:value` | `ha:hasMeasurementValue` | **CHANGE** | D | Only quantitative measurements map here; convert numeric literals to `xsd:decimal`, preserving recorded precision and units (M05). |
| `schema:vatID` | `ha:hasVATID` | **MAP** | G | — |
| `schema:version` | `ha:hasVersion` | **MAP** | E | — |
| `schema:width` | `ha:hasWidth` | **CHANGE** | D, O | Preserve measurement nodes on files and media fragments. Record physical carrier measurements on the carrier (M05/M18). |

### Dublin Core, BIBFRAME and FOAF properties

| Source term | Target term / action | Status | Used in | Notes |
| --- | --- | --- | --- | --- |
| `bf:edition` | `ha:hasEdition` | **MAP** | D | Preserve the edition concept IRI on the mapped newspaper issue (M10/M11). |
| `bf:issuance` | `ha:hasIssuance` | **MAP** | D | Preserve the frequency concept IRI and `skos:Concept` typing (M10/M11). |
| `bf:precededBy` | `ha:isPrecededBy` | **MAP** | D | Preserve the newspaper-to-newspaper link and its direction (M10). |
| `bf:productionMethod` | `ha:hasProductionMethod` | **MAP** | D | Preserve the concept IRI. The vocabulary supplies the required `ha:ProductionMethod` type (M11). |
| `bf:succeededBy` | `ha:isSucceededBy` | **MAP** | D | — |
| `bf:supplement` | `ha:hasSupplement` | **MAP** | D | — |
| `bf:supplementTo` | `ha:isSupplementTo` | **MAP** | D | — |
| `dct:available` | `ha:hasAvailabilityDate` | **CHANGE** | D | Convert `xsd:dateTime` to `edtf:EDTF` where time and offset can be preserved (M06). |
| `dct:description` | `ha:hasDescription` | **MAP** | G | Preserve language-tagged descriptions on organizations. The shared `ha:Thing` checks use the mapped path (M07). |
| `dct:format` | `ha:hasFormat` on files only | **CHANGE** | D, O | Preserve file-format links. On intellectual entities, retain the source string in provenance and use it as evidence for typing and classification under M03. |
| `dct:license` | `ha:hasReuseCondition` | **MAP** | R | Preserve license IRIs on intellectual entities and digital representations (M17). |
| `dct:rights` | `ha:hasRightsStatement` (statement IRIs) | **MAP** | D, R | Preserve both values when present. See M14/M17. |
| `foaf:homepage` | `ha:hasHomepage` | **MAP** | G | Preserve the source IRI (M07). |

### EBUCore, ordering and preservation relationship properties

| Source term | Target term / action | Status | Used in | Notes |
| --- | --- | --- | --- | --- |
| `ebucore:annotationConfidence` | `ha:hasAnnotationConfidence` | **MAP** | D | — |
| `ebucore:annotationType` | `ha:hasAnnotationType` | **CHANGE** | D | Keep concept IRI; type the selected concept as ha:AnnotationType; M09. |
| `ebucore:hasAnnotationRelatedAgent` | `ha:hasAnnotationSubject` | **CHANGE** | D | Merge subject links while recording their original predicates; M09. |
| `ebucore:hasAnnotationRelatedArtefact` | `ha:hasAnnotationSubject` | **CHANGE** | D | Merge subject links while recording their original predicates; M09. |
| `ebucore:hasAnnotationTarget` | `ha:hasAnnotationTarget` | **MAP** | D | — |
| `ebucore:hasCaptioning` | `ha:hasSubtitling` | **CHANGE** | D | **Maintainer decision.** File/image-reel domains now fit; classify caption objects as subtitling. |
| `ebucore:hasCastMember` | `ha:hasCastMember` | **CHANGE** | D | Convert the source string to structured cast entries on the recording (M02/M18). |
| `ebucore:hasMediaFragment` | `ha:hasMediaFragment` | **CHANGE** | D, O | Preserve direction. |
| `ebucore:hasMimeType` | `ha:hasMimeType` | **MAP** | O | Preserve strings and use them to identify eligible media files; M03/M04. |
| `ebucore:hasObjectType` | `ha:hasObjectType` | **MAP** | D | — |
| `ebucore:height` | `ha:hasHeight` | **CHANGE** | D | Convert the integer to a measurement node when the unit is known (M05). |
| `ebucore:isAnnotatedMediaResource` | `ha:annotates` | **MAP** | D | Preserve the direction from the annotation to the `ha:MediaFragment` or `premis:File`. RDFS and SHACL use these same target classes (M04/M09). |
| `ebucore:isMediaFragmentOf` | `ha:isMediaFragmentOf` | **CHANGE** | D, O | Preserve direction. |
| `ebucore:regionDelimX` | `ha:hasRegionX` | **CHANGE** | D | Validate nonnegative pixel coordinates; reject negative or unknown-unit values; M05. |
| `ebucore:regionDelimY` | `ha:hasRegionY` | **CHANGE** | D | Corrected seeAlso now matches; validate nonnegative pixel coordinates as for X; M05. |
| `ebucore:synopsis` | `ha:hasSynopsis` | **CHANGE** | D | Add a supported language tag to source strings (M07). |
| `ebucore:width` | `ha:hasWidth` | **CHANGE** | D | Convert the integer to a measurement node when the unit is known (M05). |
| `edm:isNextInSequence` | `ha:immediatelyFollows` | **MAP** | O | Keep subject/object order: later resource to immediately preceding resource. |
| `evtAgRole:exe` | `ha:hasExecutingSoftware` | **MAP** | E | — |
| `evtAgRole:imp` | `ha:isImplementedBy` | **MAP** | E | Organization remains the implementer, retyped as ha:Organization. |
| `evtObjRole:out` | `ha:hasOutput` | **MAP** | E | Event to preservation object; preserve direction. |
| `evtObjRole:sou` | `ha:hasEventInput` | **MAP** | E | Event to input preservation object; preserve direction. |
| `rel:doc` | `ha:documents` | **MAP** | O | — |
| `rel:hsp` | `ha:hasStructuralPart` | **MAP** | D, O | — |
| `rel:hsr` | `ha:hasRenderingRoot` | **MAP** | O | — |
| `rel:hss` | `ha:hasDerivationSource` | **MAP** | O | Keep the derived-object-to-source-object direction. The target declares `ha:isDerivationSourceOf` as its inverse (M13). |
| `rel:inc` | `ha:includes` | **MAP** | O | — |
| `rel:isi` | `ha:isIncludedIn` or `ha:isStructuralPartOf` | **CHANGE** | D, O | Keep the direction. Use structural membership for a recorded DVD chapter and its parent recording. Preserve cross-category inclusion (M10/M18). |
| `rel:isp` | `ha:isStructuralPartOf` | **MAP** | D, O | — |
| `rel:isr` | `ha:isRepresentedBy` | **MAP** | O | — |
| `rel:rep` | `ha:represents` | **MAP** | O | — |
| `rel:sup` | `ha:supersedes` | **MAP** | O | — |

### ODRL, PREMIS, PROV, RDF and SKOS properties

| Source term | Target term / action | Status | Used in | Notes |
| --- | --- | --- | --- | --- |
| `odrl:action` | `odrl:action` | **KEEP** | R | Preserve the external predicate. |
| `odrl:constraint` | `odrl:constraint` | **KEEP** | R | Preserve the external predicate. |
| `odrl:hasPolicy` | `odrl:hasPolicy` | **KEEP** | R | Preserve the external predicate. |
| `odrl:leftOperand` | `odrl:leftOperand` | **KEEP** | R | Preserve the external predicate. |
| `odrl:operator` | `odrl:operator` | **KEEP** | R | Preserve the external predicate. |
| `odrl:permission` | `odrl:permission` | **KEEP** | R | Preserve the external predicate. |
| `odrl:prohibition` | `odrl:prohibition` | **KEEP** | R | Preserve the external predicate. |
| `odrl:rightOperand` | `odrl:rightOperand` | **KEEP** | R | Preserve the external predicate. |
| `odrl:target` | `odrl:target` | **KEEP** | R | Preserve the external predicate. |
| `premis:basis` | `premis:basis` | **KEEP** | R | Preserve the link and apply the retained licence or mapped rights-statement type (M17). |
| `premis:endDate` | `premis:endDate` | **KEEP** | R | Preserve the predicate and timestamp. The extract now uses `dct:date` as its superproperty (M06). |
| `premis:fixity` | `premis:fixity` | **KEEP** | O | Preserve the external predicate. |
| `premis:identifier` | `ha:hasLocalIdentifier` for local identifier nodes | **MAP** | O | Preserve the existing nodes. Keep `premis:identifier` for other PREMIS identifier usages (M01). |
| `premis:medium` | `premis:medium` | **KEEP** | O | Preserve the external predicate. |
| `premis:note` | `premis:note` | **KEEP** | E, R | Preserve the predicate and literal. The extract now uses `dct:description` as its superproperty (M07). |
| `premis:originalName` | `premis:originalName` | **KEEP** | O | Preserve the external predicate. |
| `premis:outcome` | `premis:outcome` | **KEEP** | E | Preserve the predicate and map its three outcome values. |
| `premis:outcomeNote` | `premis:outcomeNote` | **KEEP** | E | Preserve the external predicate. |
| `premis:relationship` | `premis:relationship` | **KEEP** | O | Generic relationship remains generic; do not invent a specific relation subtype. |
| `premis:rightsStatus` | `premis:rightsStatus` | **KEEP** | R | Preserve the predicate and existing status nodes. Replace a direct `copyrightStatus:pub` value with a link to a `ha:PublicDomainStatus` instance (M17). |
| `premis:size` | `premis:size` | **KEEP** | O | Preserve the external predicate. |
| `premis:startDate` | `premis:startDate` | **KEEP** | R | Preserve the predicate and timestamp. The extract now uses `dct:date` as its superproperty (M06). |
| `premis:storedAt` | `premis:storedAt` | **KEEP** | D, O | Retain on carrier representations and files; retype linked carriers only. |
| `prov:endedAtTime` | `prov:endedAtTime` | **KEEP** | E | Preserve the external predicate. |
| `prov:generated` | `prov:generated` | **KEEP** | E | Keep on generic activities; ha:hasOutput is optional only for event-to-object links; M13. |
| `prov:startedAtTime` | `prov:startedAtTime` | **KEEP** | E | Preserve the external predicate. |
| `prov:wasAssociatedWith` | `prov:wasAssociatedWith` | **KEEP** | E | Preserve the external predicate. |
| `prov:wasDerivedFrom` | `ha:fromMediahavenFragment` for the Mediahaven source usage | **MAP** | O | Preserve the preservation-object-to-fragment direction. Other PROV derivations are outside this rule (M13). |
| `prov:wasGeneratedBy` | `prov:wasGeneratedBy` | **KEEP** | E | Preserve the external predicate. |
| `rdf:value` | `rdf:value` | **KEEP** | O | Keep on fixity, storage locations and local identifiers; never rename globally; M01/M05. |
| `skos:altLabel` | `ha:hasAlternateName` on organizations | **MAP** | G | Context-specific name mapping; preserve language tags and keep SKOS labels on concepts; M07. |
| `skos:prefLabel` | `ha:hasName` on organizations; `skos:prefLabel` on concepts | **MAP** | G | Preserve language tags; role-type concept labels stay SKOS; M02/M07. |

## Decisions and transformation rules

The following model changes resolve migration findings. The REVIEW and UNMAPPED contexts below identify decisions still needed for the affected rules.

| Resolved finding | Effect on the plan |
| --- | --- |
| `ha:hasIdentifier` covers physical carriers, PREMIS hardware and software agents, and Mediahaven fragments and records. The model distinguishes string identifiers from local identifier nodes and primary selections. | Keep identifier strings on their original subjects and reuse existing local identifier nodes and primary selections (M01). |
| `ha:hasCastMember` ranges over `ha:CastMemberEntry`. | Apply the work → cast entry → performer transformation in M02. |
| `ha:hasCreator`, `ha:hasContributor`, `ha:hasPublisher` and `ha:hasProducer` accept `ha:Agent` or `ha:Role`. The publisher domain includes `ha:Newspaper`. | Preserve contextual roles and use `ha:Agent` for existing agents whose specific type is unknown. Keep newspaper-series publishers on the series (M02). |
| `ha:Post` inherits the `ha:Role` restriction requiring an `rdf:value` that is a `ha:Agent`. `ha:isHeldBy` links a post to a `ha:Person` and entails that `rdf:value`. | Preserve at least one person as the holder of each post. SHACL now requires the explicit holder value and keeps role types optional (M02). |
| `ha:hasFormat` has domain `premis:File` and range `ha:FileFormat`. | Map file-format links on files only. Preserve MIME strings under `ha:hasMimeType` (M03). |
| `ha:hasStartOffset` and `ha:hasEndOffset` use `xsd:decimal` in RDFS and SHACL. | Preserve fractional seconds when converting media-relative offsets (M04). |
| Width/height domains now include `premis:File`, and height uses `owl:unionOf`. | Existing measurement-node links can migrate directly; literal dimensions still require known units (M05). |
| `ha:hasRegionY` now references `ebucore:regionDelimY`. | Apply the same nonnegative-pixel conversion as for X (M05). |
| `ha:hasAspectRatio` covers image reels and audiovisual carriers. The noise reduction and recording speed domains are `ha:AudiovisualCarrier`. | Keep eligible values on their source carriers and review legacy reel conflicts (M05). |
| `ha:hasMeasurementValue` ranges over `xsd:decimal` in RDFS and SHACL and is a one-way subproperty of `rdf:value`. | Convert quantitative measurement literals to `xsd:decimal`; no reverse measurement inference is declared (M05). |
| Creation, publication, availability, birth and death dates range over `edtf:EDTF`. Creation dates cover files and Mediahaven fragments, and publication dates cover digital representations. | Keep dates on their original subjects and preserve precision and uncertainty during datatype normalization (M06). |
| `ha:hasName` and `ha:hasDescription` cover `premis:Object`, `ha:Thing`, `ha:PhysicalCarrier`, `premis:HardwareAgent` and `premis:SoftwareAgent`. `ha:hasAlternateName` covers `premis:Object` and `ha:Thing`. | Preserve names on physical carriers and PREMIS hardware and software agents, and descriptions on physical carriers (M07). |
| The descriptive text properties in M07 range over `rdf:langString`. `ha:hasAbstract` uses `ha:hasDescription` as its superproperty, and `ha:hasCoverage` accepts language-tagged text and resources. | Preserve language tags on descriptive text and temporal coverage, and keep spatial coverage IRIs. Tag plain-string country names with `nl`. SHACL now checks country names and synopses as `rdf:langString` (M07/M12). |
| The PREMIS extract uses `dct:description` for the `premis:note` superproperty and `dct:date` for the start and end date superproperties. | Keep the PREMIS predicates and their literals. Queries that relied on the former superproperty links need the current predicates (M06/M07). |
| `ha:hasLanguage` covers intellectual entities, digital representations, captioning and subtitling. | Convert codes to `xsd:language` on the mapped subjects. The intellectual-entity, digital-representation and subtitling shapes now use that datatype (M07/M08). |
| Captioning and subtitling domains include files and image reels. | Apply the maintainer's subtitling mapping. File and image-reel shapes now check `ha:hasSubtitling` with `ha:Subtitling` values (M08). |
| `ha:hasCaptionText` has domain `premis:File`. | Move caption text to the corresponding file or create a file under the recorded fallback (M08). |
| `ha:hasTranscript` has domain `premis:File`. The file shape permits at most one `xsd:string` transcript. | Move transcript text to the file with the transcribed content and flag unresolved file assignments (M08). |
| `ha:hasPosition` covers collections. The inverse pair `ha:hasPart` and `ha:isPartOf` uses matching classes in both directions. | Preserve series positions and covered membership links, including physical-carrier members. Type unclassified parents as `ha:Collection`; the shared membership shapes now accept the covered parent and member types (M10). |
| Newspaper issues are classified as `ha:WrittenWork`, a subclass of `premis:IntellectualEntity`. | Keep edition, frequency and issue-number values on the issue and retain its issue classification (M10/M11/M18). |
| `ha:hasIssueNumber` is a string identifier, and `ha:isPrecededBy` links newspapers. | Preserve issue designations verbatim and keep predecessors at the newspaper-series level (M10). |
| `ha:hasIssuance` describes frequency and ranges over `skos:Concept`, matching the issue shape. | Preserve legacy frequency concept IRIs and their SKOS typing (M11). |
| `ha:hasProductionMethod` ranges over `ha:ProductionMethod`, and the three vocabulary entries have that type. | Keep production-method concept IRIs on their carrier representations (M11). |
| `ha:hasBirthPlace` ranges over `ha:Place`, and `ha:hasCreationPlace` covers collections and intellectual entities. | Preserve the creation-place links on newspapers. Birth and death place strings still need resolution (M12). |
| `ha:hasModel` has a domain covering hardware and software, and `ha:hasCreator` includes `premis:Fixity`. | Preserve model strings on both agent types. Convert each fixity creator string to a direct link to an `ha:Agent` (M13). |
| `ha:fromMediahavenFragment` links a preservation object to a Mediahaven fragment. `ha:hasDerivationSource` and `ha:isDerivationSourceOf` are inverses between preservation objects. | Rewrite Mediahaven-specific PROV links and preserve the direction of PREMIS derivations. All three object provenance checks now use `ha:fromMediahavenFragment` (M13). |
| The access, master, mezzanine and transcription predicate pairs use representation names. The IIIF pair links intellectual entities and `iiif:Manifest` resources. | Apply the crosswalk and preserve both link directions. Resolve each manifest's file derivation source and validate the implemented IIIF SHACL checks (M16). |
| The constraint shape checks the operator and right operand against the left operand. | Preserve valid constraint combinations while rewriting operand IRIs and retaining the datatypes of timestamps and offsets (M17). |
| `ha:PublicDomainStatus` is equivalent to `copyrightStatus:pub` and is a subclass of `premis:RightsStatus`. | Convert both legacy public-domain patterns to status instances typed `ha:PublicDomainStatus` (M17). |
| `ha:RightsStatement` and `premis:License` are subclasses of `premis:RightsBasis`. | Preserve `premis:basis` links to migrated rights statements and licences (M17). |
| `ha:fail`, `ha:success` and `ha:warning` have type `premis:OutcomeStatus` and appear in the SHACL allowed list. | Map the event outcome IRIs directly. |

### M01 — Separate literal identifiers, local identifier nodes and primary identifiers

The domain of `ha:hasIdentifier` includes `premis:Object`, `ha:Thing`, `ha:PhysicalCarrier`, `premis:HardwareAgent`, `premis:SoftwareAgent`, `ha:MediahavenFragment` and `ha:MediahavenRecord`. Both `ha:hasIdentifier` and `ha:hasLocalIdentifier` cover collections through `ha:Thing`. The domain of `ha:hasLocalIdentifier` is the union of `premis:Object` and `ha:Thing`. `ha:hasPrimaryLocalIdentifier` has domain `premis:Object`.

- Map string-valued `schema:identifier` and `org:identifier` to `ha:hasIdentifier`. Preserve the exact strings, including leading zeroes. Keep Mediahaven fragment and record identifiers on their respective resources. Both Mediahaven shapes already check `ha:hasIdentifier` as `xsd:string`. Map serial numbers to `ha:hasSerialNumber`, which shares that range.
- Map `premis:identifier` links from intellectual entities to existing `haObj:LocalIdentifier` nodes to `ha:hasLocalIdentifier`. Retype the nodes to `ha:LocalIdentifier` and keep their identities and `rdf:value` strings. Retain `premis:identifier` links outside this local-identifier context.
- Map `haObj:primaryIdentifier` to `ha:hasPrimaryLocalIdentifier` and preserve the explicitly selected node. Keep both links when the source includes a local identifier link and a primary selection for the same node.

Both object-valued target properties are subproperties of `premis:identifier`. For consumers that query explicit triples, update the query paths or materialize the PREMIS superproperty links. Preserve identifiers independently when their strings match across systems. Keep `rdf:value` on checksums and storage locations as well (M05).

### M02 — Preserve contribution roles and distinguish role assignments from role types

The source repeats contribution predicates on two levels: `work → role → agent` (`description/description.shacl.ttl:140` and `description/description.shacl.ttl:1837`). A global predicate replacement would make the role node another work or intellectual entity through the target domains.

For a contextual contribution:

1. Preserve the existing role node's identity and map its class to `ha:Role`, using `ha:CastMemberEntry` for cast credits.
2. Rename the incoming work predicate to `ha:hasCreator`, `ha:hasContributor`, `ha:hasPublisher`, `ha:hasProducer`, `ha:hasCastMember` or `ha:hasExecutor`, as appropriate.
3. Replace the role's outgoing `schema:creator`, `schema:contributor`, `schema:publisher`, `schema:producer`, `schema:actor` or `haDes:executor` agent link with `rdf:value`. The `ha:Role` restriction in `hetarchief/model.rdfs.ttl` calls for an `rdf:value` pointing to an `ha:Agent`.
4. Preserve `schema:characterName` as `ha:hasCharacterName`. `ha:hasRoleType` is optional. Map `schema:roleName` when present and preserve both `xsd:string` literals and concept IRIs. Retype `haDes:RoleName` concepts as `ha:RoleType`.

The creator assignment below illustrates the fallback for a resource whose specific agent type is unknown.

```turtle
# Before
:work schema:creator :credit .
:credit a schema:Role ;
    schema:creator :creator ;
    schema:roleName :director .
:creator a schema:Thing .

# After
:work ha:hasCreator :credit .
:credit a ha:Role ;
    rdf:value :creator ;
    ha:hasRoleType :director .
:creator a ha:Agent .
:director a ha:RoleType .
```

In an agent position, preserve the existing resource and link. Use `ha:Person` or `ha:Organization` when source evidence supports the classification. Otherwise give the generic `schema:Thing` resource an explicit `rdf:type ha:Agent`. Apply this rule to role agents, including cast performers and executors, as well as rights holders, owners and license distributors. Generic resources outside agent contexts map to `ha:Thing`.

`ha:hasCreator`, `ha:hasContributor`, `ha:hasPublisher` and `ha:hasProducer` accept a direct `ha:Agent` where the source already has a direct agent link and the subject fits the domain. `ha:hasPublisher` covers `ha:WrittenWork`, `ha:Recording` and `ha:Newspaper`, so publisher links on newspaper series follow the same mapping. RDFS and SHACL both accept `ha:Agent` or `ha:Role` for `ha:hasExecutor`. During migration, preserve the role wrapper for executor credits with a generic agent.

The `ha:NewspaperShape` now uses `ha:PublisherShape`, which accepts either `ha:Agent` or `ha:Role`. Preserve existing wrappers and directly linked agents according to the recorded mapping.

Map the `schema:actor` recording-to-role link to `ha:hasCastMember` and type the role as `ha:CastMemberEntry`. Preserve cast order as `ha:hasPosition`, the character name as `ha:hasCharacterName`, and the performer link as `rdf:value`. Parse `ebucore:hasCastMember` strings into structured cast entries where the text supports the conversion. Preserve the original text in provenance and record a review exception for ambiguous entries.

The role-assignment shape now requires at least one `rdf:value` pointing to an `ha:Agent`. Its optional `ha:hasRoleType` check accepts `ha:RoleType` resources and `xsd:string` literals. Rights-holder checks use `ha:hasRightsHolder`; rights-holder, owner and license-distributor values are checked as `ha:Agent`.

For organizational functions, `org:Role` means an abstract SKOS concept (`ontologies/org.rdfs.ttl:45`). Preserve concept IRIs and `skos:prefLabel` when mapping them to `ha:RoleType`. The corrected `rdfs:subClassOf` declaration makes `ha:Post` a subclass of `ha:Role`, so map `org:role` to `ha:hasRoleType` when present. Preserve existing `ha:holds` and `ha:isHeldBy` directions.

**Maintainer decision.** Every post has at least one holder. The post keeps its identity when the holder changes. Map `org:holds` from person to post as `ha:holds`, and map any existing `org:heldBy` link from post to person as `ha:isHeldBy`. The target properties are inverses. `ha:isHeldBy` is a subproperty of `rdf:value`, so either holder link entails a post-to-person `rdf:value`. Since `ha:Person` is a subclass of `ha:Agent`, that value meets the inherited `ha:Role` restriction. Materialize the post-to-person `rdf:value` in the migration output for validation without inference.

Preserve all identified person holders. Record a migration exception when a holder is missing or the source evidence does not establish that the holder is a person.

The `ha:PostShape` now requires at least one explicit `rdf:value` pointing to a `ha:Person` as its holder. The undeclared `ha:hasRole` path was removed. With the class hierarchy loaded, posts also fall under `ha:DescriptionRoleShape`, whose `ha:hasRoleType` check is optional. `ha:RoleTypeShape` requires SKOS preferred labels on role-type concepts; the former preferred-label requirement on role assignments was removed. Migration acceptance must still reconcile the explicit `rdf:value` with the identified holder links.

### M03 — Split the two uses of dct:format

On `premis:File` subjects, source `dct:format` points to a `dct:FileFormat` resource. Map the predicate to `ha:hasFormat`, preserve the object IRI and retype the format resource to `ha:FileFormat`. The RDFS domain is now `premis:File`, and the file shape allows up to one `ha:FileFormat` value. The duplicate class declaration was removed. The remaining `ha:FileFormat` is a subclass of `skos:Concept` and equivalent to `dct:FileFormat`. The property's definition still describes physical media and dimensions, even though its declared domain and range describe file-format links.

Skip the `ha:hasFormat` mapping for every `premis:IntellectualEntity`, including instances of its subclasses. The intellectual-entity shape has dropped its format requirement. The nine source `dct:format` strings (`description/description.shacl.ttl:464`) can inform typing and `ha:classifiesAs` where the evidence supports it. The proposed concept IDs below refer to the [object-type scheme in M18](#proposed-object-type-concepts).

| Source string | Candidate target treatment | Confidence / limitation |
| --- | --- | --- |
| `audio` | Type as `ha:Recording` and classify as `audio` | Use for recorded sound. |
| `video` | Type as `ha:Recording` and classify as `video` | Use for moving images originating from a video carrier or created digitally. |
| `film` | Type as `ha:Recording` and classify as `film-content` | Use for moving images originating from a photographic film carrier. |
| `image` | Type using M18 and classify as `still-image` | Apply the concept where the entity represents a still image. |
| `paper` | Classify the work by its content using M18 | Use independent evidence to identify a text or publication on paper. |
| `newspaper` | Type individual issues as `ha:WrittenWork` and classify as `newspaper-issue` | Use `ha:Newspaper` for the series. |
| `newspaperpage` | Type logical pages as `ha:WrittenWork` and classify as `newspaper-issue-page` | Check parent-issue links. |
| `videofragment` | Classify the intellectual content and model its fragment representation separately | Do not map |
| `audiofragment` | Classify the intellectual content and model its fragment representation separately | Do not map |

Keep the original classification string in migration provenance. Base any representation typing on independent evidence that the resource is a representation.

Map `ebucore:hasMimeType → ha:hasMimeType` directly and preserve its string values. The target no longer makes this a subproperty of `ha:hasFormat`, so MIME strings no longer inherit the file-format class range.

### M04 — Migrate media files and fragments and convert fragment offsets

Map `haObj:FragmentRepresentation` and `ebucore:MediaFragment` to `ha:MediaFragment`, preserving instance IRIs. Apply the same type replacement to any records already migrated as `ha:FragmentRepresentation`. Map `haObj:hasFragmentRepresentation` and the earlier target `ha:hasFragmentRepresentation` to `ha:isRepresentedByMediaFragment`, from the `premis:IntellectualEntity` to the fragment that represents its content. Preserve `ha:isFragmentRepresentationOf` in the reverse direction. Both predicates specialize `ha:isRepresentedBy` and `ha:represents`, respectively. A fragment may describe a spatial region, a temporal segment, or both. Base any `ha:DigitalRepresentation` type on independent evidence.

For previously migrated records, replace `ha:MediaResource` with `premis:File` on qualifying files and with `ha:MediaFragment` on identified fragments. Flag unresolved resource types and retain the source statements in migration provenance.

Preserve the direction of both source-file links. `ha:hasMediaFragment` goes from the `premis:File` to the fragment, and `ha:isMediaFragmentOf` goes from the fragment to the `premis:File`. Both RDFS and SHACL accept a `premis:File` or `ha:MediaFragment` as the target of `ha:annotates` (M09).

The `ha:ObjectFileShape` now requires every `premis:File` to have at least one `ha:hasMediaFragment` value and exactly one `ha:hasPrimaryMediaFragment` value, each typed as `ha:MediaFragment`. Preserve an explicitly designated primary fragment and flag files with missing or ambiguous designations for review.

The source uses `schema:startTime` and `schema:endTime` as `xsd:time` on both legacy fragment classes. Map them to `ha:hasStartOffset` and `ha:hasEndOffset` as **`xsd:decimal` seconds relative to the start of the source media**. The target fragment shape validates both offsets as `xsd:decimal`. Spatial fragments can omit offsets.

Once the source values are confirmed to be relative offsets, calculate `3600 × HH + 60 × MM + SS` with decimal arithmetic. For example, `00:01:30.125` becomes `"90.125"^^xsd:decimal` and `00:01:30` becomes `"90.0"^^xsd:decimal`. Time-zone-bearing, wall-clock and wrapped values wherever the elapsed time cannot be established should be interpreted as GMT or ignored. Keep `schema:duration → ha:hasDuration` as `xsd:duration`.

### M05 — Preserve measurements and carrier settings

Existing `schema:QuantitativeValue` nodes become `ha:QuantitativeValue`. Map `schema:value` to `ha:hasMeasurementValue`, and rename the unit predicates to `ha:hasUnitCode` and `ha:hasUnitText`. Keep unit codes and recorded numeric precision; do not recalculate measurements merely to rename predicates.

**Maintainer decision.** Emit `ha:hasMeasurementValue` literals as `xsd:decimal`, matching the current RDFS range and SHACL datatype check. Apply this conversion both when migrating source measurements and to previously migrated `xsd:float` or `xsd:double` measurement literals. Preserve the recorded lexical form when it is valid for `xsd:decimal`; for finite values in exponent notation, expand the exponent using decimal arithmetic without adding binary floating-point rounding. Do not recalculate recorded approximations such as `33.33` for `33-1-3-rpm`. Preserve non-finite or otherwise unconvertible source literals in provenance and record a migration exception.

`ebucore:width` and `ebucore:height` are integer literals on source media fragments. When the unit is known, create a measurement node that preserves the original value and unit. Values whose unit cannot be established, since the source descriptions allow pixels or physical dimensions, assume pixels. Source file-level width and height links already point to measurement nodes.

The width and height domains cover `premis:File`, `ha:MediaFragment` and `ha:PhysicalCarrier`. Existing file-level measurement-node links can migrate directly. Use the physical carrier for measurements of the physical embodiment (M18).

For region coordinates, validate that values are nonnegative and measured in pixels before emitting `ha:hasRegionX` / `ha:hasRegionY`. The Y property's corrected `seeAlso` now points to the actual source `ebucore:regionDelimY`; both coordinates use the same conversion checks.

Keep `ha:hasAspectRatio` as `xsd:string` on `ha:ImageReel` and on `ha:AudiovisualCarrier` when the value describes its image. Record legacy aspect ratios on `haDes:AudioReel` in provenance for review when mapping the reel to `ha:SoundReel`. The current RDFS domain includes image reels and audiovisual carriers, and the definition still refers only to film reels.

SHACL now applies `ha:AspectRatioShape` to `ha:ImageReelShape` and `ha:AudiovisualCarrierShape`; the reference was removed from `ha:AudiovisualAndPhotoCarrierRepresentationShape`. The check permits at most one `xsd:string` value, so integer aspect ratios on audiovisual carriers are rejected. Subject coverage remains a separate acceptance check: a string aspect ratio on a sound reel is not rejected by these class-targeted checks. Check that every subject of `ha:hasAspectRatio` is an image reel or audiovisual carrier.

Keep noise reduction strings and recording speed links on `ha:AudiovisualCarrier`, as the carrier shape expects. Both properties now have that domain. Their use entails audiovisual carrier typing under RDFS, and `ha:AudiovisualCarrier` is disjoint with each of `ha:ImageReel` and `ha:SoundReel` under OWL. Review dual-typed carriers and audio settings on subjects that cannot be established as audiovisual carriers. Retain the source statements in provenance for those cases. The carrier shape checks the values on audiovisual carriers. Enforce subject typing and disjointness in the migration acceptance checks.

For audio speed, preserve existing `/id/rotational-speed/` IRIs under `ha:hasAudioRecordingSpeed`. The target vocabulary types the ten numeric concepts as `ha:QuantitativeValue` and carries their recorded numeric values as `xsd:decimal` under `ha:hasMeasurementValue`, retaining the units under `ha:hasUnitCode` and `ha:hasUnitText`. The `variable` entry has the same type and RPM units and omits the numeric measurement. The current quantitative-value shape allows up to one `xsd:decimal` measurement. A numeric concept such as `16-rpm` therefore passes with only its unit code. Require exactly one `xsd:decimal` measurement for the ten numeric speed concepts and keep the measurement optional for `variable`.

`ha:hasMeasurementValue` is declared `rdfs:subPropertyOf rdf:value`. Keep `rdf:value` on identifiers, checksums, storage locations and role-agent links. Map quantitative-value contexts to `ha:hasMeasurementValue`.

### M06 — Preserve date precision

| Source usage | Target | Required treatment |
| --- | --- | --- |
| `schema:dateCreated` with EDTF levels 0/1/2 or `xsd:dateTime` | `ha:hasCreationDate` with `edtf:EDTF` | Normalize valid EDTF literals and convert timestamps where lossless on intellectual entities, digital representations, files and Mediahaven fragments. |
| `schema:datePublished` with EDTF levels 0/1/2 | `ha:hasPublicationDate` with `edtf:EDTF` | Normalize valid EDTF literals on written works, recordings and digital representations (M18). |
| `schema:copyrightYear`: integer | Legacy/provenance graph | **UNMAPPED.** Retain the original year and predicate. |
| `dct:available` with `xsd:dateTime` | `ha:hasAvailabilityDate` with `edtf:EDTF` | Convert where lossless and retain the original timestamp for review if the accepted format cannot express its time, fractional precision or offset. |
| `schema:birthDate` and `schema:deathDate` with EDTF level 1 | `ha:hasBirthDate` and `ha:hasDeathDate` with `edtf:EDTF` | Retype valid literals and preserve their lexical form and date uncertainty. |
| `schema:startDate`, `schema:endDate` on newspapers | `ha:hasStartDate`, `ha:hasEndDate`: `xsd:dateTime` | Rename and preserve the literal. |
| Mediahaven `schema:dateDeleted`, `schema:dateModified` | `ha:hasDeletionDate`, `ha:hasModificationDate`: `xsd:dateTime` | Rename and preserve the timestamp. |
| Rights `premis:startDate`, `premis:endDate` | Same predicates | Keep the source `xsd:dateTime` literals. |

The common `edtf:EDTF` range removes the old level-1 restriction and the need to turn descriptive creation dates into timestamps. Validate the source lexical form against the accepted EDTF profile before changing the datatype IRI. Preserve valid partial dates, intervals and uncertainty. For timestamps, require a lossless representation of the original precision and offset. See the timestamp examples in the [Library of Congress EDTF specification](https://www.loc.gov/standards/datetime/edtf.html).

Keep each date on its original subject where the target domain covers it. The target shapes now use `edtf:EDTF` for creation, publication, availability, birth and death dates, including creation dates on files and Mediahaven fragments. The former level-specific EDTF and timestamp checks for those paths were replaced. Conversion must still preserve the source precision and offset under the recorded migration rule.

Keep rights dates under `premis:startDate` and `premis:endDate`. The PREMIS extract now places both under `dct:date`. Update any queries that relied on inferring `ha:hasDate` from these predicates.

### M07 — Preserve multilingual text, language codes and URI node kinds

Most source `schema:name` values, organization `skos:prefLabel` / `skos:altLabel`, and descriptive fields are `rdf:langString`. The target ranges for `ha:hasName`, `ha:hasAlternateName`, `ha:hasAbstract`, `ha:hasGenre`, `ha:hasKeywords`, `ha:hasTemporal` and `ha:hasCreditText` are `rdf:langString`, matching `ha:hasDescription`. Preserve all language tags during direct predicate mappings. For art form and artistic medium, preserve the wording and language tags through the SKOS mapping in M18.

Map names, alternate names and descriptions on subjects covered by `premis:Object` or `ha:Thing`. The `premis:Object` branch covers intellectual entities, files and representations. The `ha:Thing` branch covers series, seasons, episodes, places, archive components, collections and organizations. The domains of `ha:hasName` and `ha:hasDescription` also explicitly include `ha:PhysicalCarrier`, `premis:HardwareAgent` and `premis:SoftwareAgent`. This covers the required names on those classes and the optional descriptions on physical carriers. Map `schema:description` and organization `dct:description` to `ha:hasDescription` on the original subject.

The shared name checks and their messages now use `rdf:langString`, as do the person, brand and PREMIS hardware/software agent name checks. The obsolete comment about an `xsd:string` RDFS range was removed.

For organization labels, map `skos:prefLabel` to `ha:hasName` and `skos:altLabel` to `ha:hasAlternateName`, preserving every language-tagged value. Keep SKOS labels on concepts, especially `ha:RoleType`. The `ha:OrganizationShape` now checks `ha:hasAlternateName` and no longer requires `skos:prefLabel` or uses the undeclared `ha:description` path. Names and descriptions are covered by the shared `ha:ThingShape` checks when the class hierarchy is loaded.

Preserve the lexical form of each plain-string country name and add the default language tag `nl` when mapping it to `ha:hasName`. Preserve any existing language tag. `ha:CountryShape` now requires at least one `rdf:langString` name. Review other untagged names separately.

Map temporal coverage directly and preserve its language tags. `ha:hasCoverage` now has a range of `rdf:langString` or `ha:Thing`, which also accommodates spatial coverage resources (M12).

`ha:hasSynopsis` and its superproperty `ha:hasDescription` both range over `rdf:langString`, and the synopsis shape now checks that datatype. Add a language tag to each source synopsis when the source or documented context identifies its language. Retain untagged synopses whose language remains unknown in provenance.

Keep event and rights notes under `premis:note`, preserving their literals. Its superproperty in the PREMIS extract is now `dct:description`.

Map `schema:inLanguage` strings to `ha:hasLanguage` with `xsd:language` on the same resources. The expanded domain covers intellectual entities, digital representations, captioning and subtitling. Validate the lexical form and normalize only with evidence. The intellectual-entity and digital-representation checks now use `xsd:language`. `ha:SubtitlingShape` uses the same datatype and covers migrated open and closed subtitling through their class hierarchy (M08).

Map `foaf:homepage` to `ha:hasHomepage` and `schema:thumbnailUrl` to `ha:hasThumbnailURL`, preserving each source IRI. Both target ranges are `rdfs:Resource`. The organization homepage and file thumbnail shapes enforce `sh:nodeKind sh:IRI` and reject `xsd:anyURI` literals.

### M08 — Distinguish captioning, subtitles, caption text and transcripts

The source uses `ebucore:hasCaptioning` for files and image reels, allowing a file or closed-caption object in the former case and open captions in the latter. RDFS defines both accessibility captions and general subtitles. The comment at `ha:Captioning` still poses the replacement question.

**Maintainer decision.** Map the legacy links to `ha:hasSubtitling` and map their objects to `ha:Subtitling` or its appropriate subclass, including file objects without an identified captioning or subtitling role. Preserve open or closed presentation when known. The file and image-reel shapes now use `ha:hasSubtitling` with `ha:Subtitling` class checks.

**Maintainer decision.** Move `schema:transcript` from the digital representation to the `premis:File` with the transcribed content and preserve the `xsd:string` as `ha:hasTranscript`. Apply the same move to previously migrated `ha:hasTranscript` statements on digital representations. If the file cannot be identified, retain the source statement in migration provenance and flag it for review. The file shape allows at most one transcript string per file.

Move `schema:caption` from its digital representation to the corresponding `premis:File` as `ha:hasCaptionText`, preserving the string. Create a new `premis:File` resource when the file cannot be identified, as recorded in the migration decision. The `ha:hasCaptionText` check now targets files and permits at most one `xsd:string`; it was removed from the digital-representation shape. The file shapes also require a creation date, Mediahaven provenance, MIME type, file size and fragment links. Their TODO still flags the missing-metadata acceptance profile for caption-only source data. Keep the approved new-file fallback and review these validation exceptions.

### M09 — Merge annotation subjects while retaining provenance

Map both `ebucore:hasAnnotationRelatedArtefact` and `ebucore:hasAnnotationRelatedAgent` to `ha:hasAnnotationSubject`, keeping the referenced resource IRIs. The source permits one artefact and an additional agent; retain both when they differ. When both old predicates have the same object, RDF deduplication will leave one target triple. Record the original predicates in migration provenance if their distinction is needed.

Retype only concepts actually used as `ebucore:annotationType` values to `ha:AnnotationType`. Preserve `ebucore:annotationConfidence → ha:hasAnnotationConfidence` as a decimal. Map `ebucore:isAnnotatedMediaResource` to `ha:annotates`, keeping the annotation as the subject and the annotated fragment or qualifying media file as the object (M04). Preserve the separate target file link as `ha:hasAnnotationTarget`.

For previously migrated annotation links, replace `ha:annotatesMediaResource` with `ha:annotates` in the same direction. RDFS and SHACL both accept `premis:File` or `ha:MediaFragment`; no separate media-file class is required by these checks. Apply the explicit typing and unresolved-type handling in M04. The annotation shape retains its allowed list of `ha:face`, `ha:speaker` and `ha:named-entity`; flag other preserved legacy annotation-type IRIs during validation.

### M10 — Keep grouping, structural membership and publication sequencing distinct

`schema:CreativeWork` appears as a permitted value class but has no single corresponding generic class in the target. Existing explicit series, season, collection, archive-component and newspaper types have the tabled destinations. Outside the membership-parent context, classify a resource known only as `schema:CreativeWork` as a grouping or an individual intellectual work before choosing its replacement class.

Keep the source distinction between generic `schema:hasPart` / `schema:isPartOf` and PREMIS structural relationships `rel:hsp` / `rel:isp`. They map to `ha:hasPart` / `ha:isPartOf` and `ha:hasStructuralPart` / `ha:isStructuralPartOf`, respectively. Cross-category preservation inclusion uses `ha:includes` / `ha:isIncludedIn`. Apply the specific structural mapping in M18 to confirmed issue–page and DVD–chapter pairs in the same PREMIS object category.

The `ha:hasPosition` domain includes `ha:Collection`, which covers the mapped `ha:Series` subjects. Map their integer positions directly. Map integer season numbers directly to `ha:hasSeasonNumber` on `ha:Season`.

`ha:hasPart` links a `ha:Collection` or `ha:Episode` parent to a member typed as `ha:Thing`, `premis:IntellectualEntity`, `ha:PhysicalCarrier` or `ha:CarrierRepresentation`. Its inverse, `ha:isPartOf`, links those same member types to those same parent types. Collections and episodes qualify as members through `ha:Thing`. Preserve link direction and use the carrier representation when membership concerns the physical embodiment (M18).

**Maintainer decision.** Type every unclassified parent in a `schema:isPartOf` or `schema:hasPart` link explicitly as `ha:Collection` and migrate the link. This includes parents known only as `schema:CreativeWork`. Preserve mapped parent types such as `ha:Episode` and `ha:Series` where the source already establishes them.

The SHACL membership checks now use shared shapes aligned with these classes.

- `ha:MembershipParentShape` targets collections, episodes and every subject of `ha:hasPart`. It requires a collection or episode parent and accepts members typed as `ha:Thing`, `premis:IntellectualEntity`, `ha:PhysicalCarrier` or `ha:CarrierRepresentation`.
- `ha:MembershipMemberShape` targets those member classes and every subject of `ha:isPartOf`. It accepts collection or episode parents. The former narrower checks on intellectual entities, collections, series, seasons and episodes were removed. Keep explicit fallback typing for unclassified parents; SHACL does not create it.

Map `bf:precededBy` directly to `ha:isPrecededBy`. Its domain and range are both `ha:Newspaper`, matching the SHACL constraint and the source context. The subject is the later newspaper and the object is its predecessor. The target mappings for `bf:succeededBy`, `bf:supplement` and `bf:supplementTo` likewise preserve newspaper-to-newspaper links.

Map `schema:issueNumber` directly to `ha:hasIssueNumber`. Its range is `xsd:string` and its superproperty is `ha:hasIdentifier`. Preserve the exact issue designation, including leading zeroes and alphanumeric characters. Type the issue as `ha:WrittenWork` to cover `ha:hasIssueNumber`, `ha:hasEdition` and `ha:hasIssuance` (M18).

For `edm:isNextInSequence → ha:immediatelyFollows`, preserve direction: **the subject follows the object**. This agrees with the legacy EDM definition (`ontologies/edm.rdfs.ttl:12`); do not reverse the edge based on the English name alone.

### M11 — Resolve production method, edition and issuance semantics

Map `bf:productionMethod` to `ha:hasProductionMethod` on carrier representations. Keep the existing `handwritten`, `typed` and `printed` concept IRIs. `hetarchief/terms/production-method.skos.ttl` declares all three as `ha:ProductionMethod`, matching the RDFS range. The shape now allows these same IRIs and checks `ha:ProductionMethod`.

Map `bf:edition` to `ha:hasEdition` on the same issue, typed as `ha:WrittenWork`. Preserve the edition-type concept IRIs and their `skos:Concept` typing (M10/M18).

Map `bf:issuance` to `ha:hasIssuance` for publication-frequency concepts such as daily or weekly. Preserve their IRIs, `skos:Concept` typing and SKOS descriptions. `ha:WrittenWorkShape` now carries the frequency check for the mapped issues (M18). The separate `ha:Issuance` class describes mode of issuance.

### M12 — Resolve literal places and countries without guessing identity

Source birth and death places are strings, and address country can be a string or a `schema:Country` resource. Keep existing resource identities and apply the class mappings. `ha:Country` is a subclass of `ha:Place`. Resolve strings through an approved authority or a documented local-node policy, preserving their original text. Record ambiguous or unresolved strings as exceptions.

Birth, death and creation places share the `ha:Place` range. Map `schema:spatial` links directly and preserve each place IRI, since `ha:Place` is a subclass of `ha:Thing` and the `ha:hasCoverage` union range includes `ha:Thing`. Map `schema:locationCreated` directly on newspapers because `ha:Newspaper` is a subclass of `ha:Series`, which is a subclass of `ha:Collection`. The newspaper shape now checks `ha:hasCreationPlace` with `ha:Place` values.

The birth- and death-place checks now accept `ha:Place` resources. The address-country check uses `ha:Country`. Literal place and country resolution remains migration work.

### M13 — Preserve generic provenance and hardware/software agent distinctions

Map `prov:wasDerivedFrom` to `ha:fromMediahavenFragment` on the legacy intellectual entities, representations and files whose source is an `mh:Fragment` (`objects/objects.shacl.ttl:304`, `:371` and `:923`). Their classes inherit `premis:Object`. Preserve both ends of the link and map the fragment type to `ha:MediahavenFragment`. Preserve the separate fragment-to-record link under `ha:hasRecord`. Keep other PROV derivations in provenance outside this scoped rule, including any actual `mh:Record` objects encountered during profiling.

The object shapes for intellectual entities, representations and files now use `ha:fromMediahavenFragment`, with updated messages and exactly one `ha:MediahavenFragment` required on each subject. Review the required count for records with a different origin; the predicate rename does not resolve that acceptance exception.

Map `rel:hss` to `ha:hasDerivationSource` from the derived preservation object to its source preservation object. The target now declares the inverse `ha:isDerivationSourceOf`, from source to derived object. If profiling finds `rel:iso`, use that inverse for the same direction. This predicate is outside the source-shape inventory. Keep these PREMIS derivations distinct from links to Mediahaven metadata.

Keep `prov:generated` on generic `prov:Activity` instances. Only an established preservation-event-to-object link is eligible for the more specific `ha:hasOutput`; the original `evtObjRole:out` already maps there directly. Do not narrow arbitrary generated IRIs to preservation objects.

For every `schema:creator` string on `premis:Fixity` (`objects/objects.shacl.ttl:1003`), resolve the string to a resource explicitly typed `ha:Agent` and link it directly with `ha:hasCreator`. Reuse an existing agent when its identity is established. Otherwise, create a local agent with a deterministic identifier for the source attribution. Preserve the original string in migration provenance. The direct link needs no role assignment or `ha:hasRoleType`.

Apply M02 typing where a person or organization is known. Also assert `ha:Agent` where the resolved resource lacks a type in that hierarchy. `ha:FixityShape` checks that each `ha:hasCreator` value is an `ha:Agent`.

Map `schema:model` directly to `ha:hasModel` for both hardware and software agents. Its `xsd:string` range and union domain match the shared source model property (`hetarchief/model.rdfs.ttl:1303` and `events/events.shacl.ttl:282`).

Keep `premis:HardwareAgent` as the type for hardware agents. Use it directly in queries that relied on the removed `owl:sameAs` link to `ha:hardwareAgentType`.

### M14 — Preserve copyright notices separately from general rights text

No dedicated target equivalent of `schema:copyrightNotice` was identified. Combining notices with general source `dct:rights` text loses the distinction. **UNMAPPED:** preserve notices under their original predicate pending a decision to keep an external notice term, add a dedicated target term, or explicitly accept a broader mapping with provenance.

Keep language-tagged text under `dct:rights` in D and map rights-statement IRIs to `ha:hasRightsStatement` in R. Preserve both values when both exist.

### M15 — Review request-form links versus templates

`haOrg:requestForm` describes a string containing the URL of a request form. `ha:hasContentRequestFormTemplate` describes a URI template whose placeholders are replaced with content-specific values. Preserve existing templates verbatim. Plain URLs are accepted as constant templates.

### M16 — Rename representation predicates and migrate IIIF manifests

Apply the [property crosswalk](#legacy-object-and-mediahaven-properties) to the access, master, mezzanine and transcription predicates. Each `ha:has…Representation` predicate links a `premis:IntellectualEntity` to a `ha:DigitalRepresentation` and is a subproperty of `ha:isRepresentedBy`. Each `ha:is…RepresentationOf` predicate links the representation back to the intellectual entity and is a subproperty of `ha:represents`. In particular, map `haObj:isAccessCopyOf` to `ha:isAccessRepresentationOf` in the source direction and check its inverse against `ha:hasAccessRepresentation`.

For IIIF, map `haObj:hasIIIFCopy` to `ha:isRepresentedByIIIFManifest`, from the intellectual entity to an `iiif:Manifest`. Map `haObj:isIIIFCopyOf` to the inverse `ha:isIIIFManifestOf`, from the manifest to the `premis:IntellectualEntity`. For data already migrated with the former target predicates, replace `ha:hasIIIFRepresentation` and `ha:isIIIFRepresentationOf` with these respective predicates and apply the same manifest and source-file checks. The new pair remains a subproperty of `ha:isRepresentedBy` and `ha:represents`, respectively; their range and domain unions now include `iiif:Manifest`.

Identify the actual manifest and explicitly type it as `iiif:Manifest`. Preserve its IRI when the legacy resource already identifies that manifest. Do not retype an actual digital representation or source file as a manifest solely because it occurs in a legacy IIIF link. Link the manifest via `ha:hasDerivationSource` to the `premis:File` from which it was derived; preserve the inverse direction with `ha:isDerivationSourceOf` when present. Retain the source file's identity and typing. If the manifest or derivation source cannot be established, retain the original statement in provenance and record an exception rather than inventing a resource or link. The RDFS declares the manifest predicate pair; `ha:IIIFManifestShape` enforces the file-source requirement during SHACL validation.

The access, master, mezzanine and transcription paths in `ha:ObjectIntellectualEntityShape` and `ha:ObjectDigitalRepresentationShape` retain their digital-representation value classes and inverse-path cardinalities. The IIIF SHACL conflict is resolved: the intellectual-entity shape now checks `ha:isRepresentedByIIIFManifest` with `iiif:Manifest` values, and the obsolete IIIF inverse check was removed from the digital-representation shape. `ha:IIIFManifestShape` targets `iiif:Manifest` and checks `ha:isIIIFManifestOf` with the existing maximum of one `premis:IntellectualEntity`; the link remains optional. It also requires at least one `ha:hasDerivationSource` value and checks that every source is a `premis:File`, without imposing a maximum number of files. The generic `ha:isRepresentedBy` check now accepts IIIF manifests alongside representations and media fragments.

### M17 — Migrate rights values as well as predicates

Keep the ODRL graph structure: policy → permission/prohibition → action/constraint, constraint → left operand/operator/right operand, and policy → target. Apply the value crosswalk below, including occurrences in reusable permissions. If data was migrated against the previous model version, replace `ha:metadataScopeOperand` and `ha:contentScopeOperand` with `ha:metadataScope` and `ha:contentScope` in those left-operand positions.

`ha:ConstraintShape` checks the three fields together, including on resources linked through `odrl:constraint` without an explicit `odrl:Constraint` type.

| Left operand | Operator | Right operand |
| --- | --- | --- |
| `odrl:recipient` | `odrl:eq` | Listed `ha:UserGroup` IRI |
| `ha:metadataScope` | `odrl:eq` | `ha:extended` or `ha:limited`, typed `ha:MetadataScope` |
| `ha:contentScope` | `odrl:eq` | `ha:full` or `ha:partial`, typed `ha:ContentScope` |
| `odrl:dateTime` | `odrl:eq` or `odrl:lt` | `xsd:dateTime` literal |
| `odrl:absoluteTemporalPosition` | `odrl:eq` or `odrl:lt` | `xsd:decimal`, `xsd:float`, `xsd:double`, `xsd:integer` or a built-in integer subtype |

Preserve timestamps and offsets with their datatypes. Preserve consultation and download on `odrl:action`, as used in the permission vocabulary. Retain the source statements for any legacy constraints with unsupported combinations, including action-valued right operands, and record migration exceptions.

**Remaining SHACL conflict.** The `odrl:absoluteTemporalPosition` branch still checks only `xsd:decimal`. The maintainer's rule above also preserves float, double and integer datatypes. Align the acceptance constraint with that decision; do not silently retype ODRL positions under the separate M05 measurement conversion.

**Maintainer decision.** Always migrate `copyrightStatus:pub` to `ha:PublicDomainStatus`. Retype existing rights-status instances and preserve their IRIs and metadata. For a direct `premis:rightsStatus` value of `copyrightStatus:pub`, link the subject to an IRI resource explicitly typed `ha:PublicDomainStatus`. Reuse an existing status for the same assertion where identified. Otherwise, create a status with a deterministic IRI for the source assertion.

The SHACL checks expect a status instance identified by an IRI. They also require one `premis:basis` for each status. Carry over an available basis that supports the assertion. Record a validation exception when the source supplies no basis and retain the migrated public-domain status.

Retype `dct:RightsStatement` resources to `ha:RightsStatement`, preserving their IRIs and SKOS data. Keep `premis:License`, `premis:RightsStatus`, `premis:basis`, `premis:note`, `premis:startDate` and `premis:endDate`. The RDFS model declares `ha:RightsStatement` a subclass of `premis:RightsBasis`, and the imported PREMIS extract does the same for `premis:License`. Both types meet the `premis:basis` range. The rights-status shape still checks for exactly one basis IRI typed as one of these two specific classes, so keep those explicit types for validation.

Map `dct:license` to `ha:hasReuseCondition` on both intellectual entities and digital representations. Keep each licence on its original subject and preserve its IRI. Use the `premis:License` types supplied by the reuse-licence vocabulary for the `schema:license` concepts it covers. Check other source concepts before typing them as licences. The rights shapes for both subjects check `premis:License`. Preserve access policies and rights-status records in their own statements.

## Object classification changes (M18)

`ha:WrittenWork` covers text or a publication prepared by someone and recorded on a medium. `ha:Recording` covers recorded sound, images or both. Both are direct subclasses of `premis:IntellectualEntity`. Classify physical embodiments independently as `ha:FilmCarrierRepresentation` for analog film, `ha:AudiovisualAndPhotoCarrierRepresentation` for non-film media holding analog or digital audio, video or photos, or `ha:WrittenWorkCarrierRepresentation` for bound or unbound flat material bearing text or images. Use `premis:IntellectualEntity` and `ha:CarrierRepresentation` directly when no subclass applies.

### Proposed object-type concepts

M03 covers the concepts derived from `dct:format`. Apply the additional concepts below with `ha:classifiesAs`.

Use `skos:inScheme` to link the proposed concepts in M03 and M18 to the object-type scheme. Form each concept IRI by appending `/` and its ID to the scheme IRI. [Object-type scheme](https://data.hetarchief.be/id/object-type)

| Proposed concept ID | Classification subject |
| --- | --- |
| `silent-film`, `sound-film` | The `ha:Recording` for a film originally produced without or with synchronized sound, respectively. |
| `dvd-content`, `dvd-chapter` | The `ha:Recording` for the complete recorded content of a DVD or for one chapter, respectively. |
| `publication-issue` | The `ha:WrittenWork` for an individual issue of a serial publication. |
| `material-artwork`, `two-dimensional-artwork`, `three-dimensional-artwork` | The `premis:IntellectualEntity` for the physical artwork, with the subject typed by its content. |
| `audiovisual-carrier-representation` | The `ha:CarrierRepresentation` for archived audio or video, with the subject typed by its medium. |

For the `image` case in M03, use `ha:Recording` for captured images, `ha:WrittenWork` for qualifying publications and `premis:IntellectualEntity` otherwise.

- Copy the labels and definitions for each distinction to `skos:prefLabel` and `skos:definition`, preserving English, Dutch and French. Reuse an existing concept where it covers the full meaning. The distinction-specific text is in `hetarchief/model.rdfs.ttl` at `9760eda^`.
- Preserve broader types with `skos:broader`. Link `silent-film` and `sound-film` to `film-content`, `newspaper-issue` to `publication-issue`, and `two-dimensional-artwork` and `three-dimensional-artwork` to `material-artwork`.
- On the physical DVD, use `premis:medium` with the existing `https://data.hetarchief.be/id/carrier-type/dvd` concept. [Carrier types](terms/carriers.skos.ttl)

### Related property migrations

- The RDFS model removes `ha:hasArtform` and `ha:hasArtMedium` and adds `schema:artform` as a reference on `ha:classifiesAs`. Use `ha:classifiesAs` with a `skos:Concept` on the carrier representation for legacy art-form values. For artistic-medium values that describe the carrier material, use `ha:hasMaterial` on the physical carrier. Preserve artistic-medium detail or language-tagged wording through classification on the carrier representation wherever the material mapping loses it.
- Move ownership of the physical embodiment to `ha:hasOwner` on its carrier representation. Use `ha:hasRightsHolder` for rights in the work. Use the carrier representation as the collection member when membership concerns the physical embodiment. Preserve the inverse direction in `ha:isPartOf` and the M10 collection fallback for unclassified parents.
- Record physical dimensions on the `ha:PhysicalCarrier` linked from the representation via `premis:storedAt`. The plan's migration note places dimensions on the representation. Under the proposed RDFS domain, putting `ha:hasDepth` on a representation would infer that it is a physical carrier. Preserve height and width on files and media fragments when the values describe those resources.
- Use `ha:hasStructuralPart` for confirmed issue–page and DVD–chapter links within the same PREMIS object category. Use `ha:isStructuralPartOf` for the inverse direction. Keep chapter numbers on chapter recordings and page numbers on logical written-work pages. Check page numbers against `xsd:integer` and preserve the source literal in provenance when conversion is needed. Record page counts on the written work or written-work carrier representation according to what was counted.
- Keep broadcasters and cast entries on recordings. Use `ha:hasDuration` on recordings, files and media fragments. Keep edition, frequency and issue numbers on written works. Publishers apply to written works, recordings and newspapers. First publication or first broadcast dates apply to written works, recordings and digital representations. Keep reel counts and missing-reel flags on film carrier representations. Audio channel and track counts cover film carrier representations and audiovisual and photo carrier representations. Where the narrower domain leaves a legacy value without a supported subject, keep the source statement in provenance and record a review exception.

### SHACL for classification

- The SHACL shapes use `ha:ClassificationShape` on intellectual entities and carrier representations to check for `skos:Concept` values. The legacy art-form and artistic-medium literal checks were removed. The organization shape uses the narrower `ha:OrganizationType` class, so preserve that typing for existing organization classifications.
- The SHACL shapes use classification concepts to identify DVD chapters, newspaper issues and newspaper pages. They check the chapter and page parent links via `ha:isStructuralPartOf` and use `xsd:integer` for page numbers on written works.

## Controlled-value crosswalk

The first two tables cover values from the source shapes' active `sh:in` lists. Apply their mappings in object positions and wherever the vocabulary resources are described or referenced. The supporting vocabulary table covers additional changes found in `hetarchief/terms/`.

### Rights operands, actions and event outcomes

| Source value | Target value | Status / note |
| --- | --- | --- |
| `haRig:metadataRange` | `ha:metadataScope` | MAP; `odrl:LeftOperand`. |
| `haRig:contentRange` | `ha:contentScope` | MAP; `odrl:LeftOperand`. |
| `haRig:extended` | `ha:extended` | MAP; target now types it as `ha:MetadataScope`; M17. |
| `haRig:limited` | `ha:limited` | MAP; target now types it as `ha:MetadataScope`; M17. |
| `haRig:full` | `ha:full` | MAP. |
| `haRig:partial` | `ha:partial` | MAP. |
| `haRig:available-for-consultation` | `ha:available-for-consultation` | MAP on `odrl:action` (M17). |
| `haRig:downloadable` | `ha:downloadable` | MAP on `odrl:action` (M17). |
| `haRig:between-partners` | `ha:between-partners` | MAP. |
| `haRig:educational-public` | `ha:educational-public` | MAP. |
| `haRig:intra-muros` | `ha:intra-muros` | MAP. |
| `haRig:public` | `ha:public` | MAP. |
| `haRig:research-public` | `ha:research-public` | MAP. |
| `odrl:eq` | `odrl:eq` | KEEP; imported operator. |
| `odrl:lt` | `odrl:lt` | KEEP; imported operator. |
| `odrl:recipient` | `odrl:recipient` | KEEP; imported left operand. |
| `odrl:dateTime` | `odrl:dateTime` | KEEP. Preserve the `xsd:dateTime` right operand (M17). |
| `odrl:absoluteTemporalPosition` | `odrl:absoluteTemporalPosition` | KEEP. Preserve the numeric right operand and its datatype (M17). |
| `evtOutcome:fai` | `ha:fail` | MAP; typed as `premis:OutcomeStatus`. |
| `evtOutcome:suc` | `ha:success` | MAP; typed as `premis:OutcomeStatus`. |
| `evtOutcome:war` | `ha:warning` | MAP; typed as `premis:OutcomeStatus`. |

The event shape accepts `ha:fail`, `ha:success` and `ha:warning`, and its validation message now reports those IRIs.

### Other enumerations and stable concept identities

| Source values | Migration action | Status / note |
| --- | --- | --- |
| `https://data.hetarchief.be/id/iec60094-type/` with local names `I`, `II`, `III`, `IV` | Keep all four IRIs under `ha:hasIEC60094Type`. | KEEP; retain SKOS labels and scheme. |
| `https://data.hetarchief.be/id/rotational-speed/` with local names `variable`, `16-rpm`, `19-cm-s`, `2.375-cm-s`, `33-1-3-rpm`, `38-cm-s`, `4.75-cm-s`, `72-cm-s`, `78-rpm`, `90-rpm`, `9.5-cm-s` | Keep all eleven concept IRIs under `ha:hasAudioRecordingSpeed` on audiovisual carriers. Preserve numeric measurements and the variable-speed designation. | MAP. Align the SHACL measurement check (M05). |
| `"DBX"`, `"Dolby A"`, `"Dolby B"`, `"Dolby C"`, `"Dolby D"` | Keep the five string values under `ha:hasAudioNoiseReduction` on audiovisual carriers. | KEEP (M05). |
| `https://data.hetarchief.be/id/edition-type/` with local names `morning-edition`, `afternoon-edition`, `evening-edition`, `weekend-edition` | Keep all four concept IRIs under `ha:hasEdition`. | MAP (M10/M11). |
| `https://data.hetarchief.be/id/production-method/` with local names `handwritten`, `typed`, `printed` | Keep all three IRIs under `ha:hasProductionMethod` and load their `ha:ProductionMethod` types from the target vocabulary. | MAP (M11). |
| `https://data.hetarchief.be/id/color-type/` with local names `BandW`, `Color`, `Colorized`, `Composite`, `Tinted`, `Toned`, `UnknownColorType` | Keep all seven IRIs under `ha:hasFilmColorType`. | KEEP. |
| The nine `dct:format` strings | Preserve the strings in provenance and use them as evidence for typing and object-type classification under M03. | REVIEW for typing and classification. |

### Supporting vocabularies in `hetarchief/terms/`

Load the target SKOS files for migration and validation. They preserve concept and scheme IRIs, labels, definitions and scheme memberships. Apply the following changes to any copies of the legacy vocabulary descriptions in the migrated graph.

| Target file | Changes to legacy vocabulary descriptions |
| --- | --- |
| `description-roles.skos.ttl`, `organization-roles.skos.ttl` | Replace `haDes:RoleName` and `org:Role` types with `ha:RoleType` (M02). |
| `formats.skos.ttl` | Replace `dct:FileFormat` with `ha:FileFormat` and `https://www.ebu.ch/metadata/ontologies/ebucore/ebucore#hasMimeType` with `ha:hasMimeType`. Map `haTer:higherPriority` to `ha:hasLowerPriorityThan` and `haTer:lowerPriority` to `ha:hasHigherPriorityThan`. Keep the subject and object in place. The legacy definitions describe the object's priority, and the target names describe the subject's priority (M03). |
| `motivation.skos.ttl`, `rights-statement.skos.ttl` | Replace `haRig:Motivation` and `dct:RightsStatement` types with `ha:Motivation` and `ha:RightsStatement`, respectively (M17). |
| `organization-logos.skos.ttl` | Replace the superclass `haOrg:Logo` with `ha:Logo` on `rdfs:subClassOf` statements. |
| `organization-types.skos.ttl` | Add `ha:OrganizationType` alongside `skos:Concept`. |
| `permission.skos.ttl` | Apply the rights operand and action mappings above. Also map the legacy `haRig:education` recipient to `ha:educational-public`. Preserve permission IRIs and the ODRL constraint structure. |
| `production-method.skos.ttl` | Add `ha:ProductionMethod` alongside `skos:Concept` (M11). |
| `reuse-licenses.skos.ttl` | Replace `schema:position` with `ha:hasPosition`, preserving the integer ordering. Review the target domain before reasoning over these ranks, since it covers intellectual entities, collections and cast entries. |
| `rotational-speed.skos.ttl` | Replace `http://schema.org/QualitativeValue` with `ha:QuantitativeValue` on numeric concepts. Replace `http://schema.org/value`, `http://schema.org/unitCode` and `http://schema.org/unitText` with `ha:hasMeasurementValue`, `ha:hasUnitCode` and `ha:hasUnitText`, respectively. Convert all ten numeric measurement literals to `xsd:decimal` while preserving their recorded lexical forms and units. Add the `ha:QuantitativeValue` type and RPM units to `variable` as specified in M05; retain its missing numeric measurement. |

## Execution plan

### 1. Record the model decisions before enabling affected rules

Use the implemented format, classification, membership and URL node-kind checks. Assign the remaining numeric-speed acceptance checks to the model owner and the ODRL numeric-datatype conflict to the rights-model owner. Review the acceptance profile for caption-only files and records with a non-Mediahaven origin with the application owner. Use actual data examples to resolve the remaining REVIEW and UNMAPPED contexts. Record the accepted destination, condition, conversion, retained provenance and validation expectation for each open context.

Apply the mappings for Mediahaven identifiers and fragment provenance, newspaper-series publishers, issue designations, edition and issuance, and membership, including the collection fallback, under M01/M02/M10/M11/M13. Profile ambiguous fragment offsets, unresolved media-file typing and timestamp conversions. Complete the remaining acceptance checks identified in the applicable rules; the implemented path, class and datatype fixes no longer block these mappings.

### 2. Profile the source dataset and preserve a reproducible baseline

Freeze the source ontology/vocabulary versions and take a restorable copy or immutable source graph. Count explicit class assertions, predicates and controlled-value IRIs from this inventory. Also list observed terms outside it, because SHACL describes supported usage rather than proving which triples actually exist. Profile literal datatypes/languages, node kinds, role-wrapper patterns, identifier-system boundaries, dates, offset precision, measurement units, and cross-links to vocabulary resources.

Record pre-existing source violations separately from problems introduced by migration. Check checksum creator literals, agents represented by generic things, variable recording speed and series-level predecessors. Profile carriers for overlapping types, audio settings on reels and aspect ratios on legacy audio reels (M05). Profile source posts for missing holder links and holder types before applying M02. Count both legacy public-domain patterns for reconciliation under M17.

### 3. Apply deterministic class and predicate rules into a new graph

Use an explicit IRI map, with subject-type/context guards where specified. Preserve resource identities, blank-node structure where possible, inverse directions and relation subtypes. Apply KEEP rules as well as MAP rules so externally named data is not dropped. Apply controlled-value rewrites throughout relevant data and load the target SKOS graphs with their existing concept and scheme IRIs.

Apply the fragment class mappings and media-file typing in M04 and the work and carrier classifications in M18 explicitly so they are available to SHACL Core. Use the approved conversion rules for datatypes and context-specific measurement values. Deduplicate identical output triples while recording many-to-one merges. Leave source graphs unchanged and keep unresolved statements in an identifiable legacy/provenance graph.

### 4. Run the approved structural and literal conversions

Handle roles, fixity creator strings, measurements, media offsets, dates, place and country resolution, country-name language tags, and caption models using the applicable M-rules. Reuse the existing local identifier nodes. Use deterministic identifiers for new nodes so reruns preserve their identities. Record original lexical values, language tags, predicates and conversion reasons where representation changes.

A rule that cannot establish its preconditions must produce an exception record containing the source subject, predicate, object, source graph, issue ID and reason. It must not discard the statement, fabricate precision, or silently substitute a generic value.

### 5. Validate coverage, semantics and application behavior

Write migration-specific acceptance checks from the agreed mapping decisions and source requirements. Use the implemented SHACL fixes and complete the remaining gaps in M05, M08/M13 and M17 before acceptance. Check the identifier paths (M01), role types and direct agents (M02), file-only format mappings (M03), decimal offsets and required file fragments (M04), variable recording speed (M05), date datatypes (M06), name and description subject types, organization text paths, country-name and language-code datatypes (M07), subtitle, caption and transcript paths (M08), annotation targets (M09), membership and publication sequencing (M10), production-method and frequency concept types (M11), creation-place path (M12), Mediahaven provenance and fixity creator resources (M13), metadata scope class (M17), work and carrier types, retained classification concepts and relocated values (M18), and the allowed event outcome IRIs.

| Check | Acceptance criterion |
| --- | --- |
| Inventory coverage | Every observed source class/property/value is mapped, explicitly kept, or reported as unresolved; no unclassified drops. |
| Target existence | Every emitted target class/property is declared in the model, one of its supplied imports, or an explicitly approved foundational/extension vocabulary. The undeclared post-shape path `ha:hasRole` was removed. Continue flagging undefined model references such as `ha:hasAlternative` and `ha:hasAuthoritativeLabel`. |
| Controlled vocabularies | Load the target SKOS graphs and verify concept and scheme IRIs, labels and memberships. Check vocabulary types, format-priority directions, license ranks, numeric speed values and units, and the three event outcome types and IRIs. |
| Value preservation | All multilingual texts, date precision, identifier lexical forms, checksum values, measurement units and status notes survive or have an explicit loss/exception decision. |
| URL node kinds | Homepage and thumbnail mappings preserve source IRIs. The corresponding shapes reject literal values. |
| Context rules | Validate work and role chains with and without `ha:hasRoleType`. Each post has at least one explicit `rdf:value` pointing to a `ha:Person` identified as its holder. Check publisher links on newspaper series. Each fixity creator string yields a direct `ha:hasCreator` link to an `ha:Agent`. Confirm the M02 `ha:Agent` fallback and verify that model strings and generic generated resources retain their original scope. |
| File formats | Every `ha:hasFormat` subject is a `premis:File`. Format values retain their concept IRIs and have type `ha:FileFormat`. Migration emits zero `ha:hasFormat` triples for intellectual entities and retains their format strings in provenance. |
| Carrier settings | Image reels and audiovisual carriers have at most one aspect ratio string. Subjects of `ha:hasAspectRatio` belong to one of those two classes. Audio speed and noise reduction stay on audiovisual carriers. Check carrier disjointness and account for legacy reel values retained in provenance. Every numeric speed concept retains exactly one `xsd:decimal` measurement. Variable speed retains its RPM units and can omit the measurement. |
| Relations | Structural membership, generic membership and inclusion retain their distinct predicates. Check issue–page and DVD–chapter pairs, and check that unclassified generic membership parents are explicitly typed `ha:Collection` and their links are preserved. Test episodes as parents and members, and physical carriers and carrier representations as members in both directions. Check membership and derivation inverses for unsupported type inferences. Each Mediahaven derivation retains its source fragment, with the fragment-to-record link preserved separately. Check both directions of the renamed representation predicate pairs (M16) and preserve sequence direction and newspaper predecessors at series level. |
| IIIF manifests | Intellectual entities link to explicit `iiif:Manifest` instances via `ha:isRepresentedByIIIFManifest`; `ha:isIIIFManifestOf` preserves the reverse direction and the existing maximum of one intellectual entity. Each manifest has a `ha:hasDerivationSource` link to a `premis:File`. Resolve or report missing manifests and source files, and run the implemented IIIF SHACL checks before acceptance (M16). |
| Media | Source-file links connect `premis:File` and `ha:MediaFragment` in the original direction. Check the `ha:isRepresentedByMediaFragment` and `ha:isFragmentRepresentationOf` directions and preserve `ha:annotates` links. Every file has at least one media fragment and exactly one primary fragment, preserving recorded selections and reporting missing or ambiguous ones. Validate converted offsets as `xsd:decimal` seconds with source precision. |
| Rights | Policy targets, actions, permissions/prohibitions, constraints and motivations retain their behavior. Validate each constraint's left operand, operator and right operand together. Every legacy public-domain status maps to a `ha:PublicDomainStatus` instance. Preserve basis IRIs and verify their specific rights-statement or licence type. Record any missing basis as a validation exception. |
| Counts | Reconcile changes using per-rule counts. Track newly created measurement nodes, any materialized PREMIS identifier links, and merged annotation-subject triples. |
| Repeatability | Rerunning against the same frozen input produces the same graph, no duplicate generated nodes and the same exception ledger. |
| Application checks | Compare representative searches, resource displays, collection navigation, media clips, captions, request forms and rights evaluations before and after migration. |

Run checks on a sample spanning all used shapes, then the full dataset. Test both the chosen explicit-data model and any reasoning profile the applications actually use; domain/range inferences must not accidentally turn collections into intellectual works or identifier values into measurements.

### 6. Cut over only after reconciliation

Keep a mapping-version identifier, baseline counts, conversion/exception totals and validation results with the migrated graph. Update affected producers, queries, indexes and applications against the concrete crosswalk, then perform a staged read comparison. Resolve or explicitly accept remaining exceptions before retiring legacy reads. Keep the old graph available for rollback until operational checks pass; removal of old data is a separate deployment decision.

## Deliverable verification and limits

All five source shape files, the target RDFS model and its three supplied external extracts were parsed as Turtle. The crosswalk contains one entry for each of the **90 classes and 211 properties** found through active shape statements. The controlled-value crosswalk and M03 account for all **64 distinct values** from active source `sh:in` lists. Direct MAP/CHANGE/KEEP destinations were checked for declaration in the inspected target definitions, with the explicitly retained foundational RDF/SKOS terms allowed.

The 27 November review checked the mapping decisions against the target RDFS, SHACL and vocabularies at that time. M03 and M18 record the 30 November classification changes, and M16 records the representation predicate renames. The 2 December review checked the file format, carrier, rights basis and artwork changes against the relevant model declarations and shape definitions. The SHACL shapes passed PySHACL meta-validation. A focused validation run confirmed the M05 findings using the rotational-speed vocabulary and sample carrier records. The marked REVIEW and UNMAPPED cases identify exceptions to automatic migration. Production profiling and validation belong to the execution phase.

The 4 December review checked the implemented paths, classes, datatypes and cardinalities directly against the parsed target shapes. The current SHACL file also passed PySHACL meta-validation. Numeric-speed minimum counts, the ODRL numeric-datatype conflict, unsupported carrier subjects, caption-only file metadata and non-Mediahaven origins remain acceptance work. This review did not validate production data or change the maintainer's migration decisions.

The 8 December review checked the IIIF predicate pair and representation unions against the current RDFS. The IIIF SHACL paths and value class are now aligned, and M16 records the implemented manifest and file-source checks. The complete target SHACL graph passed PySHACL meta-validation. Thirteen focused validation cases checked valid manifests, missing or invalid file sources, multiple file sources, inverse-link typing and cardinality, optional inverse links, invalid forward values, and generic representation links. Production data was not validated.
