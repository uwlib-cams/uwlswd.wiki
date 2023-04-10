\[ THIS IS A DOCUMENT PREVIEW: EDIT AND COMMENT IN [THE ONLINE DOCUMENT](https://docs.google.com/document/d/1XfCaFCGwUf8fjviVVl3lxG31bZ-FLftYB766UKL10K4/edit?usp=sharing)\*
\* *Restrictied access* \]

# University of Washington Libraries Semantic Web Data: Guidelines for creating and modeling new resources

University of Washington Libraries Semantic Web Data (UWLSWD) includes RDF datasets and vocabularies. Published UWLSWD resources range from descriptions of archival and digital collections at the University of Washington Libraries, to RDF properties and classes for local use in creating linked-data descriptions, to RDF representations of widely-used concepts for describing print materials. 

This wiki page is intended to provide guidance for Libraries’ stakeholders considering creation and publication of new datasets or vocabularies as part of UWLSWD. This guidance is based largely upon the following publication:

> **Hyland, Bernadette, Ghislain Atemezing, and Boris Villazón-Terrazas, eds. “Best Practices for Publishing Linked Data: W3C Working Group Note 09 January 2014.” W3C, January 9, 2014. http://www.w3.org/TR/ld-bp/.**

The below STEPS \#1-10 and descriptions of STEPS are taken directly from the W3C document. Where available, information specific to UWLSWD linked-data publishing practices is added below these headings. 

For further information please contact SHAREDNETID@UW.EDU.

> ## STEP \#1 [PREPARE STAKEHOLDERS](https://www.w3.org/TR/ld-bp/#PREPARE):
> Prepare stakeholders by explaining the process of creating and maintaining Linked Open Data.

> ## STEP \#2 [SELECT A DATASET](https://www.w3.org/TR/ld-bp/#SELECT):
> Select a dataset that provides benefit to others for reuse.

### UWLSWD publishing practices

[...]

> ## STEP \#3 [MODEL THE DATA](https://www.w3.org/TR/ld-bp/#MODEL):
> Modeling Linked Data involves representing data objects and how they are related in an application-independent way.

### UWLSWD publishing practices
Modeling for UW Libraries Semantic Web Data is, at this point, done according to resource type. Below are the minimum requirements for describing selected types of resources. More properties may be added as needed by any given project.

#### 1. Minimal description of a class
- The class must be assigned a persistent identifier.
    - At present DOIs are preferred.
    - The base DOI currently in use: https://doi.org/10.6069/uwlib.55.d.1#
- The following properties are required:
    - rdf:type
        - Value must be rdfs:Class or a subclass
    - rdfs:isDefinedBy
        - Value must be the web document containing the class definition
        - If the base DOI is used for the class, the value will be: https://doi.org/10.6069/uwlib.55.d.1
    - rdfs:label
        - Value is a Literal; add a language tag
    - rdfs:comment
        - Value is a description of the class
    - rdfs:subClassOf\*
        - \* *required if the class is a subclass of another class*

#### 2. Minimal description of a property
- The property must be assigned a persistent identifier
    - At present DOIs are preferred
    - The base DOI currently in use: https://doi.org/10.6069/uwlib.55.d.3#
- The following properties are required:
    - rdf:type
        - Value must be rdfs:Property of a subclass
    - rdfs:isDefinedBy
        - Value must be the web document containing the property definition
        - If the base DOI is used for the property, the value will be: https://doi.org/10.6069/uwlib.55.d.3
    - rdfs:label
        - Value is a Literal; add a language tag
    - rdfs:comment
        - Value is a description of the property
    - rdfs:subPropertyOf
        - \* *Required if the class is a subproperty of another property*

#### 3. Minimal description of a concept
- The concept must be assigned a persistent identifier.
    - At present DOIs are preferred
    - The base DOI should be equivalent to the concept scheme containing the concept definition with a hash appended
- The following properties are required:
    - rdf:type
    - skos:inScheme
        - At present DOIs are preferred
        - Base DOI of the document containing the concept definition: TBD
    - skos:prefLabel
        - Use language tag
    - skos:definition
        - Use language tag

#### 4. Minimal description of a concept scheme:
- The concept scheme must be assigned a persistent identifier.
    - At present DOIs are preferred.
     -Base DOI TBD
- The following properties are required:
    - dct:title
        - Use language tag
    - dct:description
        - Use language tag
    - dct:publisher
        - Value should be an IRI for University of Washington Libraries; for example: http://viaf.org/viaf/139541794

> ## STEP \#4 [SPECIFY AN APPROPRIATE LICENSE](https://www.w3.org/TR/ld-bp/#LICENSE):
> Specify an appropriate open data license. Data reuse is more likely to occur when there is a clear statement about the origin, ownership and terms related to the use of the published data.

> ## STEP \#5 [GOOD URIs FOR LINKED DATA](https://www.w3.org/TR/ld-bp/#HTTP-URIS):
> The core of Linked Data is a well-considered URI naming strategy and implementation plan, based on HTTP URIs. Consideration for naming objects, multilingual support, data change over time and persistence strategy are the building blocks for useful Linked Data.

> ## STEP \#6 [USE STANDARD VOCABULARIES](https://www.w3.org/TR/ld-bp/#VOCABULARIES):
> Describe objects with previously defined vocabularies whenever possible. Extend standard vocabularies where necessary, and create vocabularies (only when required) that follow best practices whenever possible.

### UWLSWD publishing practices

[...]



> ## STEP \#7 [CONVERT DATA](https://www.w3.org/TR/ld-bp/#CONVERT):
> Convert data to a Linked Data representation. This is typically done by script or other automated processes.

> ## STEP \#8 [PROVIDE MACHINE ACCESS TO DATA](https://www.w3.org/TR/ld-bp/#MACHINE):
> Provide various ways for search engines and other automated processes to access data using standard Web mechanisms.

> ## STEP \#9 [ANNOUNCE NEW DATA SETS](https://www.w3.org/TR/ld-bp/#ANNOUNCE):
> Remember to announce new data sets on an authoritative domain. Importantly, remember that as a Linked Open Data publisher, an implicit social contract is in effect.

> ## STEP \#10 [RECOGNIZE THE SOCIAL CONTRACT](https://www.w3.org/TR/ld-bp/#SOCIAL-CONTRACT):
> Recognize your responsibility in maintaining data once it is published. Ensure that the dataset(s) remain available where your organization says it will be and is maintained over time.
