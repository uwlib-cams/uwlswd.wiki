# Creating New Resources?

*Is a new property, class, or other term needed for the data you want to create?*

Before answering 'yes,' review existing ontologies in the appropriate knowledge domain(s), consider whether existing terms meet your needs, and reuse terms from well-known and stable sources wherever possible.

## Identifying existing ontologies

The [DCMI Metadata Terms](http://dublincore.org/specifications/dublin-core/dcmi-terms/2020-01-20/), [schema.org](https://schema.org/), and the [RDA Registry](https://www.rdaregistry.info/) are well-known and well-used sources for descriptive terms in general-purpose and information domains. However, a growing number of ontologies, schemas, and vocabularies are available online, and include terms to meet a huge variety of use cases in diverse knowledge domains. Along with web search engines, dedicated ontology-search sites such as [LOV](https://lov.linkeddata.es/dataset/lov/) and [Bartoc](https://bartoc.org/) can be used to search for ontologies and vocabularies in specific domains.

For more information about evaluating possible sources of terms to use in your data, consult the W3C publication [Best Practices for Publishing Linked Data](http://www.w3.org/TR/ld-bp/) section 6, [Standard Vocabularies](https://www.w3.org/TR/ld-bp/#VOCABULARIES). The **Vocabulary Checklist** provides a set of criteria for assessing linked-data vocabularies.

## Evaluating and using existing terms

As stated in the W3C’s Best Practices for Publishing Linked Data, “it is best practice to use or extend an existing vocabulary before creating a new vocabulary.”

The first step in selecting an existing term for re-use is determining whether or not the source vocabulary, ontology, or schema meets requirements for trustworthiness, and above we suggest using [previously-published criteria from the W3C](http://www.w3.org/TR/ld-bp/) to make this determination (see the **Vocabulary Checklist** in section 6, Standard Vocabularies).

Following this, each term being considered for use in your data must be evaluated individually. Term labels often provide helpful information but they are not sufficient for this evaluation. At a bare minimum, the following characteristics should be reviewed when selecting a property, class, concept scheme, or concept for use in your data:

### Label

- In RDF representations, term labels are commonly provided using the property [rdfs:label](https://www.w3.org/TR/rdf-schema/#ch_label). 

### Definition/Description

- Both RDF and human-readable representations of terms should include some natural-language explanation of what the term is or does.
- For concepts modeled using the Simple Knowledge Organization System (SKOS), [skos:definition](https://www.w3.org/2009/08/skos-reference/skos.html#definition), [skos:scopeNote](https://www.w3.org/TR/skos-reference/#scopeNote), and [skos:note](https://www.w3.org/2009/08/skos-reference/skos.html#note) may be used to provide such information.
- In RDF representations of properties and classes, [rdfs:comment](https://www.w3.org/TR/rdf-schema/#ch_comment), [dce:description](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/#http://purl.org/dc/elements/1.1/description), and skos:definition may be used to provide this information.

### Domain (for properties)

- If the property definition includes a [domain](https://www.w3.org/TR/rdf-schema/#ch_domain), this value should be compared with [rdf:type](https://www.w3.org/1999/02/22-rdf-syntax-ns#type)(s) of resources in your data which you want to describe using the property. Do the values align? If they don’t align explicitly, could the type(s) of resources you need to describe be defined as a subclass of a class within the property’s domain?
- Likewise, the domains of properties you’ll use in your data are important to consider when evaluating an instance of [rdfs:Class](https://www.w3.org/TR/rdf-schema/#ch_class) for typing resources in your dataset.

### Range (for properties)

- If the property definition includes a [range](https://www.w3.org/TR/rdf-schema/#ch_range), this value should be considered alongside the values you expect to use for the property in your data.
    - If you’ll provide alphanumeric values for the property, does its range include the class [rdfs:Literal](https://www.w3.org/TR/rdf-schema/#ch_literal)?
    -  If you’ll provide IRI values for the property, do the [rdf:type](https://www.w3.org/1999/02/22-rdf-syntax-ns#type)(s) of the expected value IRIs align with the property’s range? If they don’t align explicitly, could your expected values be defined as a subclass of a class within the property’s range?
- Likewise, the ranges of properties you’ll use in your data are important to consider when evaluating value IRIs of a given [rdfs:Class](https://www.w3.org/TR/rdf-schema/#ch_class) for use in your dataset.
