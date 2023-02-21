# Establishing Semantic Web Resources for Publication at UW Libraries

The Linked Data Team (LDT) at the University of Washington recognizes the need to establish authoritative web documents defining the following types of resources:<br>
1. Classes
2. Properties
3. Concepts in concept schemes
4. Concept schemes<br>
    
The LDT also recognizes the need for definitions of:<br>
- Things/Real World Objects (RWOs)<br>
- Vocabulary or Ontology extensions<br>
    
In all cases, these resources are established primarily for use in library metadata datasets. 
    
**Classes and Properties**<br>
When no authoritative web document defining a property or class is found (see the entry "Creating New terms" in this Wiki), the University of Washington Libraries can publish that authoritative web document. The minimum decription of a class and property is enumerated below.<br>
    
**Concepts in concept schemes and the concept schemes themselves**<br>
Concepts should be typed as skos:Concept. They can be described as real-world concepts or as web documents; the default is that a skos:Concept instance is a web document, not a RWO. If describing the concept as a RWO, care should be taken that the description does not describe the term, as the term is not being described, the concept in the real world is being desribed.<br>
    
Concepts should not be described outside a concept scheme. If a concept scheme does not exist, create that concept scheme. 

The minimum description for a concept and a concept scheme is enumerated below.<br>
    
**Things and ontology extensions**<br>
At present the LDT has nor defined a minimal description for Things/RWOs or ontology extensions.<br>
    
    
## 1. Minimal Description of a class<br>
The class must be assigned a persistent identifier.<br>
At present DOIs are preferred.<br>
The base DOI currently in use: https://doi.org/10.6069/uwlib.55.d.1#<br>
The following properties are required:<br>
* rdf:type<br>
   - value must be rdfs:Class or a subclass<br>
* rdfs:isDefinedBy<br>
    - value must be the web document containing the class definition<br>
    - if the base DOI is used for the class, the value will be:<br>
        -https://doi.org/10.6069/uwlib.55.d.1<br>
* rdfs:label<br>
    - value is a Literal; add a language tag<br>
* rdfs:comment<br>
    - value is a description of the class<br>

If the class is a subclass of another class, the following is required:<br>
* rdfs:subClassOf


## 2. Minimal description of a property<br>
The property must be assigned a persistent identifier.<br>
At present DOIs are preferred.<br>
The base DOI currently in use: https://doi.org/10.6069/uwlib.55.d.3#<br>
The following properties are required:<br>
* rdf:type
    - value must be rdfs:Property of a subclass
* rdfs:isDefinedBy
    - value must be the web document containing the property definition
    - if the base DOI is used for the property, the value will be:
        - https://doi.org/10.6069/uwlib.55.d.3
* rdfs:label
    - value is a Literal; add a language tag
* rdfs:comment
    - value is a description of the property.<br>

If the class is a subclass of another class, the following is required:<br>
* rdfs:subPropertyOf

## 3. Minimal description of a concept:<br>
The concept must be assigned a persistent identifier.<br>
At present DOIs are preferred.<br>
The base DOI should be equivalent to the concept scheme containing the concept definition with a hash appended.<br>
The following properties are required:<br>
* skos:inScheme
    - base DOI of the document containig the concept definition 
* skos:prefLabel
    - use language tag
* skos:definition
    - use language tag
 
## 4. Minimal description of a concept scheme:<br>
The concept scheme must be assigned a persistent identifier.<br>
At present DOIs are preferred.<br>
* dct:title
    - use language tag
* dct:descirption
    - use language tag
* dct:publisher
    - value should be an IRI for University of Washington Libraries; for example:
        - http://viaf.org/viaf/139541794