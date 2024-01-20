# Guidelines for Creating and Modeling New Resources

This wiki page is intended to provide guidance for Libraries’ stakeholders considering creation and publication of new datasets or vocabularies as part of UWLSWD. This guidance is based largely upon the following publication:

> -----
> **Hyland, Bernadette, Ghislain Atemezing, and Boris Villazón-Terrazas, eds. “Best Practices for Publishing Linked Data: W3C Working Group Note 09 January 2014.” W3C, January 9, 2014. http://www.w3.org/TR/ld-bp/.**

> -----

The below STEPS \#1-10 and descriptions of STEPS are taken directly from the W3C document.

Where available, information specific to UWLSWD linked-data publishing practices is added below these headings.

For further information please contact ries07@uw.edu.

## STEP \#1 [PREPARE STAKEHOLDERS](https://www.w3.org/TR/ld-bp/#PREPARE):
> Prepare stakeholders by explaining the process of creating and maintaining Linked Open Data.

## STEP \#2 [SELECT A DATASET](https://www.w3.org/TR/ld-bp/#SELECT):
> Select a dataset that provides benefit to others for reuse.

### Creating new resources?

*Is a new property, class, or other term needed for the data you want to create?*

Before answering 'yes,' review existing ontologies in the appropriate knowledge domain(s), consider whether existing terms meet your needs, and [reuse terms from well-known and stable sources](#evaluating-and-using-existing-terms) wherever possible.

### Identifying existing ontologies

The [DCMI Metadata Terms](http://dublincore.org/specifications/dublin-core/dcmi-terms/2020-01-20/), [schema.org](https://schema.org/), and the [RDA Registry](https://www.rdaregistry.info/) are well-known and well-used sources for descriptive terms in general-purpose and information domains. However, a growing number of ontologies, schemas, and vocabularies are available online, and include terms to meet a huge variety of use cases in diverse knowledge domains.

Along with web search engines, dedicated ontology-search sites such as [LOV](https://lov.linkeddata.es/dataset/lov/) and [Bartoc](https://bartoc.org/) can be used to search for ontologies and vocabularies in specific domains.

For more information about evaluating possible sources of terms to use in your data, consult the W3C publication [Best Practices for Publishing Linked Data](http://www.w3.org/TR/ld-bp/) section 6, [Standard Vocabularies](https://www.w3.org/TR/ld-bp/#VOCABULARIES). The **Vocabulary Checklist** provides a set of criteria for assessing linked-data vocabularies.

## STEP \#3 [MODEL THE DATA](https://www.w3.org/TR/ld-bp/#MODEL):
> Modeling Linked Data involves representing data objects and how they are related in an application-independent way.

Modeling for UW Libraries Semantic Web Data is, at this point, done according to resource type.

Below are the minimum requirements for describing selected types of resources. More properties may be added as needed by any given project.

### 1. Minimal description of a class
- The class must be assigned a persistent identifier
    - At present DOIs are preferred
- The following properties are required:
    - rdf:type
        - Value must be rdfs:Class or a subclass
    - rdfs:isDefinedBy
        - Value must be the web document containing the class definition
    - rdfs:label
        - Value is a Literal; add a language tag
    - rdfs:comment
        - Value is a description of the class
    - rdfs:subClassOf\*
        - \* *Required if the class is a subclass of another class*

### 2. Minimal description of a property
- The property must be assigned a persistent identifier
    - At present DOIs are preferred
- The following properties are required:
    - rdf:type
        - Value must be rdfs:Property of a subclass
    - rdfs:isDefinedBy
        - Value must be the web document containing the property definition
    - rdfs:label
        - Value is a Literal; add a language tag
    - rdfs:comment
        - Value is a description of the property
    - rdfs:subPropertyOf\*
        - \* *Required if the class is a subproperty of another property*

### 3. Minimal description of a concept
- The following elements are required:
    - rdf:Description
        - Serves as the root for description of the Concept.
        - Not repeatable.
    - rdf:Description/@rdf:about
        - Value is the persistent IRI for the Concept.
        - The IRI is a fragment identifier appended to the IRI of the ConceptScheme.
        - At present, DOIs are preferred.
    - rdf:Description/rdf:type/@rdf:resource
        - Type of resource.
        - Anticipated value of @rdf:resource: http://www.w3.org/2004/02/skos/core#Concept.
        - IRI value only.
        - rdf:type is repeatable.
    - rdf:Decription/skos:inScheme/@rdf:resource
        - IRI value.
        - Anticipated value is the IRI of the ConceptScheme.
        - skos:inScheme is not repeatable.
    - rdf:Description/skos:prefLabel
        - Literal value.
        - Insert @xml:lang with appropriate value.
        - Not repeatable.
    - rdf:Description/skos:definition
        - Literal value.
        - Insert @xml:lang with appropriate value.
        - All concepts must have a definition.
        - Not repeatable.
- The following elements are recommended:
    - rdf:Description/skos:scopeNote
        - Literal value.
        - Use for a proper scope note.
        - Repeatable.

### 4. Minimal description of a concept scheme
- The following elements are required:
    - rdf:Description
        - Serves as the root for description of the ConceptScheme.
        - Not repeatable.
    - rdf:Description/@rdf:about
        - Value is the persistent IRI for the ConceptScheme.
        - At present, DOIs are preferred.
    - rdf:Description/rdf:type/@rdf:resource
        - Intended to be the specific type of resource; in this case, a SKOS ConceptScheme.
        - Value of rdf:resource is http://www.w3.org/2004/02/skos/core#ConceptScheme.
        - IRI value only.
        - rdf:type is repeatable.
    - rdf:Description/schema:disambiguatingDescription
        - Literal value taken from the UW Libraries [controlled list](https://docs.google.com/spreadsheets/d/1jKYPFzhE_iNsqrekX696_wFehq9NTM4v212J41jGv0s/edit?usp=sharing) of Resource Types.
        - For a ConceptScheme, the value will be "SKOS Concept Scheme."
        - Insert @xml:lang with appropriate value.
        - Not repeatable.
    - rdf:Description/dc:creator OR rdf:Description/dct:creator
        - There are two possibilities:
            - If IRI is known, enter it as the value of dct:creator and do not enter dc:creator with a literal value.
            - If IRI is not known, enter the creator label as the value of dc:creator.
            - In both cases, the agent/creator should be entered into [agents.xml](https://github.com/uwlib-cams/uwlswd/blob/main/xml/agents.xml).
                - [agents.xml](https://github.com/uwlib-cams/uwlswd/blob/main/xml/agents.xml) can accommodate a name/label/literal, an IRI, or both.
        - When entering a literal (not the IRI), insert @xml:lang with appropriate value.
        - Anticipated value is <http://viaf.org/viaf/139541794>.
        - Repeatable.
    - rdf:Description/dct:title
        - Literal value.
        - Insert @xml:lang with appropriate value.
        - Enter the title; there are no rules for formulating original titles at present.
        - Not repeatable.
    - rdf:Description/dc:publisher OR rdf:Description/dct:publisher
        - There are two possibilities:
            - If IRI is known, enter it as the value of dct:publisher and do not enter dc:publisher with a literal value.
            - If IRI is not known, enter the publisher label as the value of dc:publisher.
            - In both cases, the agent/publisher should be entered into [agents.xml](https://github.com/uwlib-cams/uwlswd/blob/main/xml/agents.xml).
                - [agents.xml](https://github.com/uwlib-cams/uwlswd/blob/main/xml/agents.xml) can accommodate a name/label/literal, an IRI, or both.
        - When entering a literal (not the IRI), insert @xml:lang with appropriate value.
        - Anticipated value is <http://viaf.org/viaf/139541794>.
        - Not repeatable.
    - rdf:Description/dct:issued
        - Literal value.
        - Enter date published. Year only (YYYY) is preferred.
        - Not repeatable.
    - rdf:Description/dc:language
        - Literal value.
        - Enter the primary language(s) of the ConceptScheme.
            - Use a language code.
                - Follow guidelines in [IETF RFC 5646](https://www.rfc-editor.org/info/bcp47).
                    - UW Libraries has a [helpful synopsis](https://www.lib.washington.edu/cams/swr/language-tags) of the guidelines.
                - English code is "en."
        - Repeatable.
    - rdf:Description/dct:format/@resource
        - IRI value.
        - Describes format of the RDF/XML ConceptScheme.
        - Take value from W3C's ["Unique URIs for File Formats"](http://www.w3.org/ns/formats).
        - dct:format is not repeatable.
    - rdf:Description/dct:hasFormat/@resource
        - IRI value.
        - Provide the IRIs of all other formats in which the ConceptSceme is published.
            - At present, UW Libraries publishes all ConceptSchemes as RDF/XML, JSON-LD, N-Triples, Turtle, and RDFa-in-HTML.
        - Use the Github pages url for the additional formats of the ConceptScheme.
        - dct:hasFormat is repeatable.
    - rdf:Description/dct:license/@rdf:resource
        - IRI value.
        - Enter the IRI of the appropriate [Creative Commons license](https://creativecommons.org/licenses/).
        - dct:license is not repeatable.
    - rdf:Description/dct:description
        - Literal value.
        - Insert @xml:lang with appropriate value.
        - Every ConceptScheme must have a description.
        - Repeatable.
    - rdf:Description/schema:version
        - Literal value.
        - Enter a version number that agrees with [SchemaVer](https://docs.snowplow.io/docs/pipeline-components-and-applications/iglu/common-architecture/schemaver/).
            - Format of the version is 1-0-1.
                - The first number increments as major changes to the ConceptScheme are introduced.
                - The second number increments as minor, backward-compatible changes are introduced.
                - The third number increments as patches, also backward-compatible, are introduced.
        - Not repeatable.
- The following elements are recommended:
    - rdf:Description/dct:alternative
        - Literal value.
        - Insert @xml:lang with appropriate value.
        - Enter an alternative title; there are no rules for formulating original titles at present.
        - Repeatable.
    - rdf:Description/dc:contributor OR rdf:Description/dct:contributor
        - There are two possibilities:
            - If IRI is known, enter it as the value of dct:contributor and do not enter dc:contributor with a literal value.
            - If IRI is not known, enter the contributor label as the value of dc:contributor.
            - In both cases, the agent/contributor should be entered into [agents.xml](https://github.com/uwlib-cams/uwlswd/blob/main/xml/agents.xml).
                - [agents.xml](https://github.com/uwlib-cams/uwlswd/blob/main/xml/agents.xml) can accommodate a name/label/literal, an IRI, or both.
        - When entering a literal (not the IRI), insert @xml:lang with appropriate value.
        - Repeatable.
    - rdf:Description/dct:source/@rdf:resource
        - IRI value.
        - Use when IRI for the source of the ConceptScheme is known.
            - If the source is known but the IRI of the source is not known, OK to use dc:source with a literal value.
        - dct:source is repeatable.
    - rdf:Description/dct:provenance
        - IRI value.
        - Use when a provenance statement is appropriate.
        - The provenance statement should be created as a resource in the dataset ["Instances of the ProvenanceStatement Class"](https://doi.org/10.6069/uwlswd.2e2b-y833).

## STEP \#4 [SPECIFY AN APPROPRIATE LICENSE](https://www.w3.org/TR/ld-bp/#LICENSE):
> Specify an appropriate open data license. Data reuse is more likely to occur when there is a clear statement about the origin, ownership and terms related to the use of the published data.

## STEP \#5 [GOOD URIs FOR LINKED DATA](https://www.w3.org/TR/ld-bp/#HTTP-URIS):
> The core of Linked Data is a well-considered URI naming strategy and implementation plan, based on HTTP URIs. Consideration for naming objects, multilingual support, data change over time and persistence strategy are the building blocks for useful Linked Data.

## STEP \#6 [USE STANDARD VOCABULARIES](https://www.w3.org/TR/ld-bp/#VOCABULARIES):
> Describe objects with previously defined vocabularies whenever possible. Extend standard vocabularies where necessary, and create vocabularies (only when required) that follow best practices whenever possible.
>
### Prefixes and Namespaces
UWLSWD maintains [prefixes.csv](https://github.com/uwlib-cams/uwlswd/blob/main/dctap/prefixes.csv), which documents the preferred prefixes for common namespaces used in UWLSWD resources.

Of particular note, we use [http**s**//schema.org/](https://schema.org/), not http://schema.org/.

### Evaluating and using existing terms

As stated in the W3C’s Best Practices for Publishing Linked Data, “it is best practice to use or extend an existing vocabulary before creating a new vocabulary.”

The first step in selecting an existing term for re-use is determining whether or not the source vocabulary, ontology, or schema meets requirements for trustworthiness, and above we suggest using [previously-published criteria from the W3C](http://www.w3.org/TR/ld-bp/) to make this determination (see the **Vocabulary Checklist** in section 6, Standard Vocabularies).

Following this, each term being considered for use in your data must be evaluated individually. Term labels often provide helpful information but they are not sufficient for this evaluation. At a bare minimum, the following characteristics should be reviewed when selecting a property, class, concept scheme, or concept for use in your data:

#### Label

- In RDF representations, term labels are commonly provided using the property [rdfs:label](https://www.w3.org/TR/rdf-schema/#ch_label).

#### Definition or description

- Both RDF and human-readable representations of terms should include some natural-language explanation of what the term is or does.
- For concepts modeled using the Simple Knowledge Organization System (SKOS), [skos:definition](https://www.w3.org/2009/08/skos-reference/skos.html#definition), [skos:scopeNote](https://www.w3.org/TR/skos-reference/#scopeNote), and [skos:note](https://www.w3.org/2009/08/skos-reference/skos.html#note) may be used to provide such information.
- In RDF representations of properties and classes, [rdfs:comment](https://www.w3.org/TR/rdf-schema/#ch_comment), [dce:description](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/#http://purl.org/dc/elements/1.1/description), and skos:definition may be used to provide this information.

#### Domain (for properties)

- If the property definition includes a [domain](https://www.w3.org/TR/rdf-schema/#ch_domain), this value should be compared with [rdf:type](https://www.w3.org/1999/02/22-rdf-syntax-ns#type)(s) of resources in your data which you want to describe using the property. Do the values align? If they don’t align explicitly, could the type(s) of resources you need to describe be defined as a subclass of a class within the property’s domain?
- Likewise, the domains of properties you’ll use in your data are important to consider when evaluating an instance of [rdfs:Class](https://www.w3.org/TR/rdf-schema/#ch_class) for typing resources in your dataset.

#### Range (for properties)

- If the property definition includes a [range](https://www.w3.org/TR/rdf-schema/#ch_range), this value should be considered alongside the values you expect to use for the property in your data.
    - If you’ll provide alphanumeric values for the property, does its range include the class [rdfs:Literal](https://www.w3.org/TR/rdf-schema/#ch_literal)?
    -  If you’ll provide IRI values for the property, do the [rdf:type](https://www.w3.org/1999/02/22-rdf-syntax-ns#type)(s) of the expected value IRIs align with the property’s range? If they don’t align explicitly, could your expected values be defined as a subclass of a class within the property’s range?
- Likewise, the ranges of properties you’ll use in your data are important to consider when evaluating value IRIs of a given [rdfs:Class](https://www.w3.org/TR/rdf-schema/#ch_class) for use in your dataset.

## STEP \#7 [CONVERT DATA](https://www.w3.org/TR/ld-bp/#CONVERT):
> Convert data to a Linked Data representation. This is typically done by script or other automated processes.

## STEP \#8 [PROVIDE MACHINE ACCESS TO DATA](https://www.w3.org/TR/ld-bp/#MACHINE):
> Provide various ways for search engines and other automated processes to access data using standard Web mechanisms.

### Publishing & management workflow
University of Washington Libraries currently provides access to data via file download, in RDF/XML, Turtle, N-Triples, and JSON-LD.

The UWLSWD Publishing & Management Workflow has been developed to produce these serializations and prepare resources for publishing.

More information about this process and the workflow are available in [Steps for Creating and Updating UWLSWD Resources](02_resource_workflow) and [Serialization Workflow Details](03_workflow_details).

## STEP \#9 [ANNOUNCE NEW DATA SETS](https://www.w3.org/TR/ld-bp/#ANNOUNCE):
> Remember to announce new data sets on an authoritative domain. Importantly, remember that as a Linked Open Data publisher, an implicit social contract is in effect.

## STEP \#10 [RECOGNIZE THE SOCIAL CONTRACT](https://www.w3.org/TR/ld-bp/#SOCIAL-CONTRACT):
> Recognize your responsibility in maintaining data once it is published. Ensure that the dataset(s) remain available where your organization says it will be and is maintained over time.
