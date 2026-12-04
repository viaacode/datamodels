# Mediahaven field rename proposal

Prepared on 3 December 2026 from [migration.md](../migration.md), the three Mediahaven CSVs, the current [RDFS](../model.rdfs.ttl), [SHACL](../model.shacl.ttl), supplied imports and relevant local vocabularies. The maintainer decisions in migration.md remain authoritative. This proposal changes no model decisions and performs no data migration.

## Reading the CSVs

All original columns, cell values and row order are preserved. FieldTypes.csv has 50 original data rows and seven appended columns. RecordTypes.csv has 66 original data rows plus one explicitly marked proposed Carrier owner declaration (67 rows total), and six appended columns. The added Carrier declaration is a proposal, not an observed source row. The erroneous custom PlaceField and GeoCoordinatesField proposals have been withdrawn after confirming the native PositionField definition.

Suggested values are stored without formatting markers. To highlight differences after import into a spreadsheet, compare `SuggestedCustomFieldType` with `Kolom 1`, `SuggestedField` with `Veld`, and `SuggestedFieldType` with `FieldType`, where present.

| Added column | Meaning |
| --- | --- |
| `SuggestedCustomFieldType` | Proposed name of the containing custom type, repeated on each member row in FieldTypes.csv. |
| `SuggestedField` | Proposed Mediahaven field name. FieldTypes.csv uses unqualified names unless different predicates would conflict within the same custom type; no such conflicts were found. RecordTypes.csv retains `Dynamic.ha_` for local properties and explicit namespace prefixes for external predicates. `TargetTerm` always identifies the full predicate mapping. |
| `SuggestedFieldType` | Proposed value type, including renamed dependencies. A changed native type or a newly named type is a proposal requiring implementation, not a completed definition. Blank relation types remain blank where the system's relation mechanism is unspecified. |
| `TargetTerm` | Exact target predicate, or `rdf:langString` for the language-map encoding. Explicitly requested ontology extensions are identified as proposals in MigrationNotes and the findings below. A blank means no supported direct predicate mapping was established. |
| `RenameStatus` | `KEEP`: retain the name; `RENAME`: field/type name replacement; `CHANGE`: a supported destination also needs a structural, value, datatype or subject-scope change, or a requested ontology extension needs implementation; `REVIEW`: the mapping, identity, scope or model conflict needs resolution before automatic migration. |
| `ReportRefs` | Findings R01–R12 below. |
| `MigrationNotes` | Row-specific action and qualification. |

Names on `REVIEW` rows are conditional candidates. Semicolon-separated suggestions indicate a split or alternatives explained in the notes; they are not single field names. Artistic medium may require both material and classification destinations. Ownership and rights holding remain separate fields; owner is declared for both intellectual entities and Carrier as described in R01.

`RENAME` describes the field-level change. The record-class migration in R01, dependency definitions in R12 and export checks still apply to those rows. The CSVs describe a proprietary storage schema: a field rename alone does not establish RDF node identity, datatype or graph structure.

## Custom type names

| Existing type | Suggested name | Interpretation |
| --- | --- | --- |
| `QuantiativeValueField`, `QuantitativeValueField` | `QuantitativeValueField` | One canonical spelling for `ha:QuantitativeValue`; reconcile the split definitions and references, retaining unit codes (R05, R12). |
| `RoleField` | `RoleField` | `ha:Role`, with agent link under `rdf:value` and optional role type (R03). |
| `ThingField` | `ThingField` | Keep for generic `ha:Thing` references. Agent uses require a specialization or contextual typing; do not globally rename it to AgentField (R03). |
| `CollectionField` | `CollectionField` | Grouping resource, specialized by evidenced class (R07). |
| `PhysicalCarrierField` | `PhysicalCarrierField` | `ha:PhysicalCarrier`, distinct from the representation stored on it (R04). |
| `IdentifierField` | `IdentifierField` | Retain the existing implementation name for identifier nodes typed `ha:LocalIdentifier`, retaining their string `rdf:value` (R02). |
| `LangTextField` | `LangTextField` | Retain the existing implementation name and wrapper for language-tagged literals (R06). |
| `PolicyField` | `PolicyField` | `odrl:Policy`, retaining its permissions, prohibitions and constraints (R10). |
| `ProhibitionField` | `ProhibitionField` | `odrl:Prohibition`, rather than merely a list of restriction reasons (R10). |
| `CaptioningField` | `SubtitlingField` | Maintainer's `ha:Subtitling` mapping, preserving open/closed presentation (R08). |
| `RightsStatementField` | `RightsStatusField` | Record-specific `premis:RightsStatus`, with the selected statement under `premis:basis` and optional comment under `premis:note` (R09). |

The 12 existing spellings therefore yield 11 canonical names. Additional proposed types in the CSVs are described in R12; their definitions are not present in the input.

## Findings requiring more than a rename

### R01 — Separate intellectual content, representations and carriers

M03/M18 require record typing and classification, beyond the requested field-name changes:

| Current record type | Target treatment |
| --- | --- |
| `Video`, `Audio`, `Film`, `DVD`, `DVDChapter` | `ha:Recording`, with the evidenced video, audio, film-content, dvd-content or dvd-chapter classification. |
| `NewspaperIssue`, `NewspaperIssuePage` | `ha:WrittenWork`, with newspaper-issue or newspaper-issue-page classification. The newspaper series remains `ha:Newspaper`. |
| `Image` | `ha:Recording` for captured images, `ha:WrittenWork` for qualifying publications, otherwise `premis:IntellectualEntity`; preserve still-image classification. |
| `2DArtwork`, `3DArtwork` | Choose content type under M18; preserve material-artwork and dimensional distinctions as classification concepts. Model the physical embodiment separately. |
| `DigitalReproduction` | Candidate `ha:DigitalRepresentation`; this implementation name has no explicit crosswalk entry. Confirm that it denotes a representation rather than a file or content record. |
| `Carrier` | Determine whether it denotes a carrier representation. Its `storedAt` field suggests that role, but the name alone does not establish it. Keep nested `PhysicalCarrierField` resources separate. |
| `File` | Use `premis:File` where the record actually describes a file. |

**Solution:** preserve existing resource identities and create separate embodiment resources only where needed. Select `ha:FilmCarrierRepresentation`, `ha:AudiovisualAndPhotoCarrierRepresentation`, `ha:WrittenWorkCarrierRepresentation` or generic `ha:CarrierRepresentation` from evidence. Apply the classification concepts and scheme prescribed by M03/M18, reusing existing concepts where appropriate and retaining original strings in provenance.

`Dynamic.ha_format` on works must **not** become `ha:hasFormat`: the latter is exclusively a file-to-`ha:FileFormat` link. Its proposed `classifiesAs` name denotes a conversion from classification evidence, not an unconditional string-to-concept replacement. `ha:hasObjectType` remains a separate supported string property.

Convert `artform` to SKOS classification on the carrier representation. Split `artMedium` into physical-carrier material and any additional classification needed to preserve artistic detail and multilingual wording. Merge classification destinations without overwriting classifications derived from record types or format.

Move physical dimensions to the physical carrier linked by `premis:storedAt`. Put embodiment ownership on its carrier representation; use `ha:hasRightsHolder` for rights in the work. Keep broadcasters and cast entries on recordings. Keep publication dates only on the written works, recordings and digital representations covered by M18; flag generic intellectual entities without an evidenced supported subtype. Preserve page counts on the written work or its carrier representation according to what was counted. Narrower domains are reasons to preserve an exception, not to fabricate a subject type.

The maintainer clarified that **ownership and rights holding are distinct**, and that both intellectual entities and carrier representations can have owners. This corrects the earlier proposal to merge the intellectual-entity owner field into rightsHolder. Map owner to `Dynamic.ha_hasOwner` / `ha:hasOwner` in both contexts, preserving the distinct subjects. Keep `Dynamic.ha_hasRightsHolder` / `ha:hasRightsHolder` separate and do not merge the two fields automatically. The current RDFS already permits `ha:hasOwner` on both `premis:IntellectualEntity` and `ha:CarrierRepresentation`; no model change is needed for these two owner declarations. M18's rights-holder mapping continues to apply to rights assertions.

The supplied owner row covers intellectual-entity record types. Duplicate its implementation declaration for Carrier in an explicitly marked **proposed additional row** in RecordTypes.csv, with proposed `0..*` cardinality matching the existing owner field. Export Carrier ownership on the carrier representation under M18, keeping the nested PhysicalCarrier separate. The additional declaration was not present in the original inventory; configure it before use rather than treating it as evidence of existing Carrier owner data. Both owner declarations are marked `CHANGE` for the resulting implementation work. The original intellectual-entity owner and rightsHolder source rows remain preserved.

### R02 — Preserve identifier kinds, identities and local metadata

M01 distinguishes a literal `ha:hasIdentifier`, a link to `ha:LocalIdentifier` under `ha:hasLocalIdentifier`, and its explicit primary selection under `ha:hasPrimaryLocalIdentifier`.

**Solution:** rename structured `Dynamic.ha_identifier` to `Dynamic.ha_hasLocalIdentifier` and retain the existing `IdentifierField` implementation name; preserve the existing node, exact `rdf:value` string, generic link and primary selection. Keep the literal identifiers in ThingField, CollectionField and PhysicalCarrierField as `hasIdentifier`. Matching strings do not establish that identifier nodes are identical.

The maintainer confirmed that identifier `type` selects dynamically created subclasses of `ha:LocalIdentifier`; those classes are not yet defined. Map the selected class IRI to the identifier instance's `rdf:type`, retaining the unprefixed implementation field name `type`. Define each selected resource as an RDFS class with `rdfs:subClassOf ha:LocalIdentifier`, preserving its selected identity. Retain explicit `ha:LocalIdentifier` typing on instances for consumers that do not apply subclass inference. This resolves the type row as `CHANGE`; publishing the subclass definitions remains an implementation requirement, and this proposal does not invent their IRIs or definitions.

The maintainer confirmed that identifier `source` identifies the assigning organization: `local` means the content partner and `meemoo` means meemoo, and requested an ontology-property proposal. Propose **`ha:hasAssigningOrganization`**, linking a `ha:LocalIdentifier` to the `ha:Organization` that assigned it. This is a new property proposal, not an existing M01 mapping:

```turtle
ha:hasAssigningOrganization a rdf:Property, owl:ObjectProperty ;
    rdfs:label "assigning organization"@en ;
    skos:definition "Identifies the organization that assigned the local identifier."@en ;
    rdfs:domain ha:LocalIdentifier ;
    rdfs:range ha:Organization ;
    rdfs:isDefinedBy ha: .
```

Resolve `local` to the relevant content-partner organization IRI and `meemoo` to the meemoo organization IRI; preserve original codes in provenance. Reuse evidenced organization resources and flag missing partner context rather than guessing an issuer. EnumField may retain these implementation selectors, but RDF export must emit organization resources rather than the selector strings. Add a corresponding LocalIdentifierShape property check for IRI values typed `ha:Organization` when implementing the extension; the existing implementation cardinality remains `1..1`. The source row is resolved as `CHANGE`, with the unprefixed field name `hasAssigningOrganization`. RDFS, SHACL and migration.md have not been changed by this proposal.

The maintainer confirmed that identifier `status` describes the identifier itself, not its use on a particular resource: `inactive` means temporarily unused, whereas `deprecated` means it should no longer be used. At the maintainer's explicit request, **`ha:hasIdentifierStatus` is now defined in RDFS** as a datatype property with domain `ha:LocalIdentifier` and range `xsd:string`. LocalIdentifierShape permits at most one value and restricts it to the strings `active`, `inactive` and `deprecated`. The property is optional in SHACL to preserve compatibility with existing identifiers without status; the Mediahaven implementation retains its stricter `1..1` cardinality. Export the existing codes unchanged. The status row is resolved as `CHANGE`, with the unprefixed field name `hasIdentifierStatus`. This implements a new model extension; migration.md remains unchanged.

The maintainer confirmed that native `Administrative.ExternalId` identifies **the archival resource being described**. Keep the native field name and export its exact string as `ha:hasIdentifier` on that resource, preserving existing IDs and lexical details such as leading zeroes. This resolves the row as `KEEP`. Keep MediahavenRecord and MediahavenFragment identifiers separate; matching strings do not collapse those identities. The source comment about generating a noid does not authorize replacing an existing identifier. For consumers querying explicit triples, retain or materialize the M01 PREMIS superproperty links as required.

### R03 — Distinguish agents, generic things, role types and cast entries

M02 preserves `work → Role → rdf:value → Agent`. `RoleField.roleName` becomes `hasRoleType`, which is optional and accepts either an existing role-type concept IRI or an existing string. Its current `1..1` requirement is stricter than that decision. Keep the role node's identity and use `rdf:value` for its agent link.

**Solution:** retain generic ThingField for `mentions`; add an AgentField specialization for role values, owners, rights holders and licence distributors, or implement equivalent contextual typing. Use `ha:Person` or `ha:Organization` only when evidenced; absent type means `ha:Agent` in an agent position and `ha:Thing` elsewhere. Convert class selectors to class IRIs, not literal enum values. Person-specific names/dates must not silently turn an organization into a person through domain inference.

**Confirmed implementation scope:** familyName and givenName occur only on persons, while the implementation groups these resource types in the shared ThingField. Retain ThingField for these members and export their renamed properties only on Person resources. Both name rows are resolved as `RENAME`; a separate PersonField is unnecessary for this mapping.

`castMember` currently contains ThingField values. It needs `ha:CastMemberEntry` wrappers with performers under `rdf:value`, retaining position and character names where available. Add CastMemberEntryField rather than merely reusing an untyped ThingField list. Do not invent missing cast credits to satisfy the implementation's `1..*` cardinality.

The maintainer confirmed that the input's OrganizationField reference for broadcastingOrganization is an error: use the shared ThingField. Keep the broadcaster on the Recording and export the selected resource as `ha:Organization` under `ha:hasBroadcastingOrganization`; this resolves the row as `CHANGE` for the field rename and type-reference correction. A separate OrganizationField definition is unnecessary. The maintainer field also retains its existing ThingField rather than the earlier proposed OrganizationField specialization.

The current RDFS range of `ha:hasMaintainer` is `ha:Organization`, while SHACL's intellectual-entity check requires exactly one `ha:ContentPartner`. Use the evidenced ContentPartner organization where available; flag a generic organization or person that does not meet that shape instead of assigning an unsupported partner type. The shared storage type does not itself establish ContentPartner status.

### R04 — Enforce carrier-specific settings and resource values

The maintainer confirmed that AudiovisualCarrier, SoundReel, ImageReel and generic PhysicalCarrier share one PhysicalCarrierField implementation type. Retain this shared storage type; it does not merge the RDF classes or extend each predicate's RDF domain. The shared type is therefore not itself a model conflict. The audioRecordingSpeed row is resolved as `RENAME`, with its existing concept IRIs preserved. Apply the following RDF export scopes:

- `audioRecordingSpeed` and `audioNoiseReduction` belong to `ha:AudiovisualCarrier` under M05. RDFS declares that class disjoint with ImageReel and SoundReel. The current audiovisual-carrier shape also scopes IEC 60094 values there. Check exported statements against their subject's RDF type; the shared field definition alone is not evidence of an incompatible combination.
- `coloringType → hasFilmColorType` belongs to ImageReel and retains existing color-type concept IRIs. Captioning becomes subtitling on eligible image reels (R08).
- `audioNoiseReduction` must export the controlled **string**, not a thesaurus concept IRI. EnumField is proposed for DBX and the listed Dolby values, with an explicit crosswalk for existing thesaurus selections.
- `brand` must resolve to a `ha:Brand` resource rather than remain a bare string. Use an authority or deterministic local resource policy, preserving the original wording; do not guess identity.
- `medium` and `storedAt` retain `premis:medium` and `premis:storedAt`. Export the latter from the representation to separate physical-carrier resources.

The maintainer confirmed `PhotoCarrier → ha:PhysicalCarrier`. Map the other carrier selectors to their corresponding ImageReel, SoundReel and AudiovisualCarrier class IRIs; the type row is resolved as `CHANGE` for enum-to-class-IRI conversion. Preserve the original PhotoCarrier selector in provenance; do not replace it with a carrier-**representation** class.

The maintainer also confirmed that `category` values such as Stereo Negative and Negative are classifications on the carrier representation. Move them from the physical-carrier context to that representation under `ha:classifiesAs`, resolving the enum selections to SKOS concept IRIs and preserving the distinctions and original labels. The category row is resolved as `CHANGE`, with `classifiesAs` and ThesaurusField suggested for the destination field. Merge these values with existing classifications; do not overwrite classifications derived from other fields. `ha:classifiesAs` does not have PhysicalCarrier in its declared domain.

Keep reel counts and missing-reel flags on FilmCarrierRepresentation. Audio track counts also fit AudiovisualAndPhotoCarrierRepresentation. Do not put these representation-level fields onto a physical reel simply because its implementation type is called Carrier.

### R05 — Measurement precision and decimal export

Canonicalize QuantiativeValueField to QuantitativeValueField and its three references in PhysicalCarrierField plus its record-field references. Preserve measurement nodes, original numeric precision and units. `unitCode` is required by the current shape; the existing comment that unitText is sufficient conflicts with that constraint. Keep both when supplied, rather than deleting the code. A dimensional field's existing physical-carrier subject can remain; a work-level dimensional field needs the M18 move.

**Resolved under M05:** the maintainer decision in [migration.md](../migration.md#m05--preserve-measurements-and-carrier-settings) now requires `ha:hasMeasurementValue` literals as `xsd:decimal`, matching the current RDFS range and SHACL datatype check. The ten numeric values in the [rotational-speed vocabulary](../terms/rotational-speed.skos.ttl) now use bare Turtle decimal literals, preserving their recorded numeric text and units. The plan/model datatype conflict is resolved. DoubleField's name alone does not document how Mediahaven exports its datatype or preserves precision.

**Solution:** implement decimal export for source measurements and previously migrated float/double measurement literals. Preserve recorded lexical forms when valid for `xsd:decimal`; expand finite exponent notation using decimal arithmetic without adding binary floating-point rounding. Do not recalculate recorded approximations such as `33.33`. Preserve non-finite or otherwise unconvertible source literals in provenance and record a migration exception. Check the Mediahaven exporter for lossless decimal serialization before acceptance. Preserve all speed concept IRIs, RPM/linear-speed units and the variable-speed designation. Enforce exactly one decimal measurement for each of the ten numeric speed concepts separately; the generic shape still allows a missing measurement, which remains permitted for variable speed. This datatype conversion goes beyond a field rename but no longer awaits a model decision.

The CSV suggestions now reflect this decision: the quantitative value and six dimension rows are marked `CHANGE` with decimal export instructions. Audio recording speed is resolved as `RENAME` following confirmation of the shared PhysicalCarrierField implementation type (R04); numeric-concept validation still applies. DoubleField remains the proposed native storage type pending exporter verification; the supplied native inventory contains no decimal-specific field type.

### R06 — Encode languages and dates explicitly

LangTextField is a storage wrapper: `en`/`nl` are language keys, not model predicates or resources. Export their values as language-tagged literals. Keep any other observed languages as well; the input's Dutch-required/English-optional layout does not authorize dropping French or forcing Dutch text into every migrated record.

**Solution:** preserve tags and retain the existing LangTextField name on multilingual fields. Use LangTextField or an equivalent language-aware representation for plain TextField names/descriptions in ThingField, CollectionField and PhysicalCarrierField and for synopsis. Add tags only from source or documented context; preserve unknown-language text in provenance. Preserve family/given names as the supported plain strings. Do not manufacture a language tag from a person's nationality or the user-interface language.

Validate `inLanguage → hasLanguage` as `xsd:language` on works, digital representations and subtitles. Validate creation, publication, birth and death date output as `edtf:EDTF`, retaining precision, intervals, uncertainty and offsets. EDTFField's name does not prove that its serialized datatype already matches M06. Keep each date on a supported original subject (R01).

### R07 — Preserve grouping and structural membership separately

CollectionField's enum must yield class IRIs for Series, Season, Episode and Collection. The maintainer confirmed that the implementation's `Archive` selector corresponds to `ha:ArchiveComponent`, a subclass of `ha:Collection`. This resolves the type row as `CHANGE` for enum-to-class-IRI conversion and the unchanged `isPartOf` row as `KEEP`. Apply M10's explicit Collection fallback to unclassified membership parents, retaining evidenced parent types and identities.

**Solution:** preserve generic `isPartOf` direction and collection resource identities. Use the carrier representation as the member when membership concerns the physical embodiment. Add/preserve `hasStructuralPart` / `isStructuralPartOf` for confirmed issue–page and DVD–chapter pairs within one PREMIS category; the supplied inventory has no separate fields for these required parent links. Do not globally replace generic grouping membership with structural membership or infer a parent just from a sequence number.

Keep `position → hasPosition` as an integer, distinct from a season number and from geographic location. `isNextInSequence → immediatelyFollows` retains the edge direction: **later resource → immediately preceding resource**.

`PositionField` is a native specialization of MapField, not an undefined custom type. Its `Location` child is the native `GeoCoordinateField`, and `Address` holds a formatted address. The platform can complete a missing address or location from the other value. [Mediahaven Complex Fields](https://mediahaven.atlassian.net/wiki/spaces/CS/pages/2988474391), [Simple Fields](https://mediahaven.atlassian.net/wiki/spaces/CS/pages/2978250852).

The supplied [Metadata 26.4 Position definition](https://mediahaven.atlassian.net/wiki/spaces/CS/pages/6244892685/Metadata+26.4#Position) specifies `Location` in **latitude,longitude** order, for example `51.001139,4.51515`, and documents the geocoded address and geographic components. Preserve the native `Location`, `Address`, `Country`, `Area`, `SubArea`, `Postal`, `Locality`, `SubLocality`, `Street` and `Number` values when present, including their origin as supplied or system-generated data. The coordinate entry requested for spatial data is already provided by `PositionField.Location`; no custom coordinate wrapper or extra latitude/longitude storage fields are needed.

**Corrected storage suggestion:** retain `ComplexListField<PositionField>` and the existing `0..*` cardinality; rename `Dynamic.ha_spatial` to `Dynamic.ha_hasSpatial`. Remove the six previously proposed PlaceField/GeoCoordinatesField member rows from FieldTypes.csv. NativeFieldtypes.csv omits PositionField and GeoCoordinateField, so it is an incomplete inventory, not evidence that these native types require custom replacements. The source inventory remains unchanged for traceability.

**RDF export plan, derived from the local model:** `ha:hasSpatial` must link the intellectual entity to a resource typed `ha:Place`; neither a native Position map nor its coordinate string can be emitted as the RDF object unchanged. Preserve an evidenced authority identity or create a stable local Place under M12's documented local-node policy. Identical coordinates or formatted addresses alone do not prove that two place assertions share an identity. PlaceShape requires at least one language-tagged `ha:hasName`, with at most one value per language. Obtain that label from an evidenced place description or a documented address-label and language policy. Keep the original text and record an exception when identity or language cannot be established; the Dutch defaults for rights comments do not apply here.

Native storage and RDF coverage are separate concerns. The current RDFS declares `ha:GeoCoordinates` but provides no coordinate link/latitude/longitude properties or SHACL checks. Preserve `Location` in native metadata/provenance until an explicit RDF coordinate mapping is agreed. The previously proposed `ha:hasGeoCoordinates`, `ha:hasLatitude` and `ha:hasLongitude` extension is withdrawn; no RDFS, SHACL or migration.md changes are made for it. Preserve all address components too: the existing address-specific predicates have domain `ha:PostalAddress` and must not be attached directly to Place without a separately supported address-resource mapping. `Country` strings can be resolved under M12 where their identity is evidenced; do not invent a geographic hierarchy from unresolved labels.

The spatial row remains `CHANGE` because converting native Position data to Place resource links, establishing labels/identities and retaining payload without a direct RDF mapping go beyond a field rename. PositionField itself is retained as a native type. `ha:hasPosition` remains an unrelated ordinal property.

### R08 — Separate subtitles, caption text and transcripts

Preserve the M08 maintainer decision: CaptioningField becomes SubtitlingField; its open/closed selector emits `ha:OpenSubtitling` or `ha:ClosedSubtitling`, with `ha:Subtitling` when presentation is unknown. Validate subtitle language codes and retain object identity. Apply PhysicalCarrierField.hasSubtitling only to the supported image-reel context or move it to the evidenced file; do not assume every physical carrier supports this predicate.

`Dynamic.ha_caption` is caption **text**, not a captioning object. Its undefined CaptionField should be replaced by TextField only after confirming the source contains text. Move it from DigitalReproduction to the corresponding File under `ha:hasCaptionText`. If the file cannot be identified, create the fallback File recorded in M08; flag missing required creation date, MIME, provenance and fragment metadata rather than fabricating it.

Move `Dynamic.ha_transcript` to the File containing the transcribed content under `ha:hasTranscript`, retaining the string and the one-per-file limit. If no file is identified, retain the source statement in provenance and flag it. The caption fallback does not authorize creating a transcript-only file. Reconcile collisions if several representations map text to the same file.

### R09 — Separate rights statements, licences and assertion statuses

The maintainer confirmed that RightsStatementField.value selects concepts from [rights-statement.skos.ttl](../terms/rights-statement.skos.ttl), using **PDM** for Public Domain Mark. Use this exact lookup rather than extracting the final URI segment, which is the shared version `1.0`:

| Confirmed code | Target concept IRI |
| --- | --- |
| `InC-RUU` | `https://rightsstatements.org/vocab/InC-RUU/1.0/` |
| `NoC-CR` | `https://rightsstatements.org/vocab/NoC-CR/1.0/` |
| `CNE` | `https://rightsstatements.org/vocab/CNE/1.0/` |
| `InC-OW-EU` | `https://rightsstatements.org/vocab/InC-OW-EU/1.0/` |
| `InC` | `https://rightsstatements.org/vocab/InC/1.0/` |
| `UND` | `https://rightsstatements.org/vocab/UND/1.0/` |
| `PDM` | `https://creativecommons.org/publicdomain/mark/1.0/` |

The maintainer confirmed that the rights field on DigitalReproduction describes **the digital reproduction itself**. Together with the confirmed optional comment, this establishes a record-specific rights assertion. Suggest `RightsStatementField → RightsStatusField` to match `premis:RightsStatus`, and rename its selector `value → basis` with TargetTerm `premis:basis`. Resolve the code to the existing statement IRI using the lookup above. The value row remains `CHANGE` for code-to-resource conversion; do not emit `rdf:value` for this wrapper.

Preserve the optional comment on that status under `premis:note`, keeping it separate from the shared statement concept. The maintainer confirmed **`nl` as the default for otherwise untagged comments**, preserving any existing language tags. Retain TextField storage, source wording and the optional `0..1` cardinality; record the original untagged form and the applied default-language rule in provenance. The note row is resolved as `CHANGE` and meets RightsNoteShape's `rdf:langString` requirement.

**Solution:** suggest `Dynamic.ha_rights → Dynamic.premis_rightsStatus` with RightsStatusField for all record types listed on the original row, preserving its implementation cardinality `1..1`. Export `record → premis:rightsStatus → assertion → premis:basis → selected statement`, with the optional comment on the assertion. For DigitalReproduction the subject is the digital representation, and no work-level rights statement is inferred. For the intellectual-entity record types, retain the direct `ha:hasRightsStatement` link to the same selected statement as required by M14/M17, alongside the contextual assertion. Retain the statement's SKOS data. Preserve existing assertion identities; where the source wrapper has no IRI, generate a deterministic IRI per record assertion. Do not merge assertions across records merely because their selected statement codes match. This resolves the record-field row as `CHANGE` without changing the model or migration decisions.

Resolve `license → hasReuseCondition` enum values to existing licence IRIs typed `premis:License`, retaining them on their original work or digital representation. Do not confuse reuse licences, access policies and rights statuses. Both rights shapes require status IRIs; the confirmed wrapper semantics now supply the assertion structure described above. Preserve other existing status assertions separately rather than collapsing them into this selected statement.

If the source contains either public-domain pattern in M17, always produce/preserve a status instance typed `ha:PublicDomainStatus`. Retain an available basis and flag its absence as a validation exception; do not discard the migrated status. The Public Domain Mark rights-statement IRI is not automatically the same resource as that status. Keep copyright notices and other unsupported rights text separately under M14.

### R10 — Expand policy codes and preserve ODRL behavior

`policy`, `permission` and `prohibition` map to external `odrl:hasPolicy`, `odrl:permission` and `odrl:prohibition`, not newly invented `ha:` predicates. Preserve/create stable policy and prohibition identities and retain policy targets, actions and complete constraint triples, as M17 requires. A prohibition's reasons alone do not describe the action or audience it prohibits; recover those from the source rather than inventing them.

All 14 listed permission codes match existing IRIs in the [permission vocabulary](../terms/permission.skos.ttl) when expanded under `https://data.hetarchief.be/id/permission/`. Load those resources and their actions/constraints; do not export the codes as literal ODRL permission values.

The [motivation vocabulary](../terms/motivation.skos.ttl) matches four of the seven motivation codes directly under `https://data.hetarchief.be/id/motivation/`. The maintainer confirmed the following crosswalk for the other three:

| Source code | Confirmed target local name |
| --- | --- |
| `portrait-right` | `portrait-law` |
| `legally-determined` | `legally-defined` |
| `work-product` | `workproduct` |

Expand the mapped codes and the four unchanged codes to the existing Motivation IRIs under that namespace. Preserve original codes in provenance; do not mint IRIs from the unmatched source spellings. The motivation row is resolved as `CHANGE` for code-to-resource conversion. ListField is documented as native; its omission from the supplied inventory is not a reason to replace it (R12).

The maintainer confirmed that `ProhibitionField.note` is typically Dutch and explicitly chose **`nl` as the default for otherwise untagged notes**. Export the text under `premis:note` as `rdf:langString`, preserving any existing language tag and the source wording. Retain TextField storage and the current at-most-one-note cardinality; export tagging does not require a multilingual wrapper or multiple translations. Record the original untagged form and the applied default-language rule in migration provenance. This resolves the prohibition-note row as `CHANGE` and meets the current RightsNoteShape datatype requirement without changing RDFS, SHACL or M07/M17. The maintainer separately confirmed the same default for optional RightsStatementField comments (R09); neither decision establishes a blanket default for unrelated text fields.

### R11 — Verify relation targets, aliases, numbers and cardinalities

M16 copy-to-representation predicate renames preserve identities and both directions. Declare target record classes for the blank FieldType relation cells: work-to-copy targets are DigitalRepresentation except carrier representations; reverse copy links target the intellectual entity. Do not reverse `immediatelyFollows`.

The maintainer confirmed that DigitalReproduction's `hasRoot` points to the entry file used to render the representation. Resolve it as `RENAME` to `ha:hasRenderingRoot`, preserving Representation → File direction, file identity and the `0..1` implementation cardinality. The target is `premis:File`; the native relation's unspecified FieldType can remain blank in this proposal because it is not a custom storage type.

The maintainer confirmed that DigitalReproduction's `hasSource` points to another digital representation. Resolve it as `RENAME` to `ha:hasDerivationSource`, preserving derived-representation → source-representation direction, target identity and the `0..1` implementation cardinality. Both endpoints are preservation objects. This relation is distinct from MediahavenFragment provenance under `ha:fromMediahavenFragment` (M13); keep any such provenance links separately.

The maintainer confirmed **`0..1`** for DigitalReproduction's `isTranscriptionCopyOf`. Apply the M16 rename to `ha:isTranscriptionRepresentationOf` and configure this optional single relation to the intellectual entity, preserving direction and identities. This resolves the row as `CHANGE` for the rename plus completion of the missing relation configuration, matching current SHACL. The confirmed cardinality is recorded in MigrationNotes; the original blank inventory cell remains preserved.

Change `issueNumber` storage from LongField to TextField and recover the original designation from source, retaining leading zeroes and alphanumeric forms. Stringifying a coerced integer cannot recover those losses. Validate chapter numbers as integers before replacing DoubleField with LongField. Validate page-number extraction, counts and ordinal positions against their target integer requirements and preserve exceptions without rounding.

Remaining cardinality gaps include executor, producer and rightsHolder, plus PhysicalCarrierField.coloringType and the SubtitlingField members. Fill these from the appropriate model checks and profiled data; blanks are not evidence of `0..1` or `0..*`. Align the strict required role type with M02's optional role type. Check the `0..1` creation-date allowance on works against the current mandatory creation-date shape. Keep intentionally stricter implementation requirements, such as Dutch text or cast presence, distinguishable from ontology requirements; they must not cause fabricated values or dropped records. The remaining provided cardinalities are preserved in this proposal.

### R12 — Complete the type registry and export contract

NativeFieldtypes.csv lists ComplexListField, DoubleField, EDTFField, EnumField, LongField, MapField, TextField, ThesaurusField and BooleanField, with EDTFField listed twice. It is an incomplete inventory: the vendor documents native PositionField and ListField in [Complex Fields](https://mediahaven.atlassian.net/wiki/spaces/CS/pages/2988474391), and native GeoCoordinateField in [Simple Fields](https://mediahaven.atlassian.net/wiki/spaces/CS/pages/2978250852), although these are absent from the CSV. Keep these native types; do not classify them as undefined custom types or replace ListField merely because it was omitted. The OrganizationField reference was confirmed as an input error and is replaced by ThingField in the suggestions; maintainer also retains ThingField. CaptionField remains an undefined custom reference.

**Solution:** canonicalize the quantitative-type typo and its references, including the separated unitCode row. Retain native PositionField for spatial and native ListField for the existing selector lists. Reconcile platform configuration against the vendor definition during implementation. NativeFieldtypes.csv was not edited; the documented inventory gaps are recorded here. No custom PlaceField or GeoCoordinatesField definition is proposed.

Define the following proposed additions/specializations before adopting their suggested value-type names:

| Proposed/required type | Minimum purpose |
| --- | --- |
| `AgentField` | Specialize ThingField for agent uses, with evidenced Person/Organization and fallback Agent typing; reuse the existing resource identity. |
| `CastMemberEntryField` | Cast assignment with performer link under `rdf:value`; retain optional character name and position. |
| `BrandField` | Resource-valued brand selection/resolution for the current text field. |

CaptionField is replaced with TextField for M08 caption text after checking its actual payload; it is not an alias for SubtitlingField. Retain the existing LangTextField and IdentifierField definitions; SubtitlingField is a renamed definition in FieldTypes.csv. Relation fields with blank types require the system's actual relation configuration rather than an invented native ReferenceField.

The exporter also needs stable identities for nested roles, groupings, carriers, identifiers, policies and prohibitions; explicit class-IRI mappings; URI-versus-string mappings for thesauri/enums; and lossless date/numeric serialization. Preserve the existing instances and their order. The CSV inventories alone cannot demonstrate these behaviors.

## Verification and limits

The proposal was checked for complete coverage of all 116 input rows, unchanged original cells and order, consistent custom-type renames and CSV round trips with multiline enumerations intact. One proposed Carrier owner declaration is explicitly marked and excluded from the input-row count; the six mistaken Place/coordinate additions have been removed. Suggested `ha:` predicates and proposed custom-class destinations were checked against declarations in the inspected model; unsupported mappings are explicitly marked. Permission and motivation codes were compared with the local target vocabularies. The original rename proposal left NativeFieldtypes.csv, migration.md, RDFS, SHACL and vocabularies untouched. Subsequent maintainer-directed updates changed M05 in migration.md and the rotational-speed vocabulary; R05 above reflects that resolved datatype decision. A further explicit request added `ha:hasIdentifierStatus` to RDFS and SHACL as documented in R02.

For the identifier-status addition, both model files passed Turtle parsing and the SHACL file passed meta-validation. Eleven focused validation cases checked absent status, all three allowed values, explicit string typing, unknown values, case differences, language tags, incorrect datatypes, resource values and multiple statuses. RDFLib distinguishes plain strings from explicitly typed `xsd:string` terms during `sh:in` comparison; the validation harness normalized both data and shapes to RDF 1.1 string typing before these checks. Production validation using this tooling needs the same normalization. A graph comparison confirmed that all pre-existing model triples, including `ha:wasAssignedBy`, were preserved.

Fourteen earlier focused RDF Place/spatial cases checked the existing target-model constraints for multilingual labels, descriptions, hierarchy and invalid RDF values. They did not validate native PositionField serialization or justify replacing that native field. The corrected type and its children were checked against the vendor definitions above, the CSVs were checked for round trips and preserved source cells, and the six withdrawn custom members were removed without changing other rows. No native payload/export adapter or new coordinate SHACL constraints were implemented or tested. RDFS, SHACL, migration.md and NativeFieldtypes.csv are unchanged by this correction.

The current SHACL already incorporates many alignments that migration.md describes as pending: role-agent links and optional role types, EDTF dates, language codes, synopsis, membership, subtitling, file-level caption/transcript checks, representation predicates, Mediahaven provenance and aspect-ratio placement. This report does not treat those older pending notes as evidence of a current defect. R05 retains the measurement export and acceptance checks after resolving the datatype conflict; R09 records the resolved rights-status wrapper and R10 the prohibition-note language default.

All original REVIEW rows now have resolved mapping decisions or concrete implementation proposals; none remain marked REVIEW. CHANGE still identifies work beyond a rename, including new type configuration, exporter conversions and the remaining cardinality and platform checks described above.

No production values, Mediahaven configuration/exporter or live application were available for verification. The focused model checks above do not constitute production-data validation or a data migration. Before applying the proposal, profile the flagged rows and reconcile representative exported graphs with the preserved M01–M18 decisions and an explicitly agreed acceptance profile.
