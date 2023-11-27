# Naming Conventions

## GitHub repositories
Assign repository names as follows:  

`uwlswd_` + `[brief descriptive term or phrase; words separated by underscores]`

**Examples**  
| repository name | DOI(s) | description |
|---|---|---|
| uwlswd_vocabs | 10.6069/uwlib.55.b.1<br/>10.6069/uwlib.55.b.2<br/>10.6069/uwlib.55.b.3<br/>10.6069/uwlib.55.d.2<br/>10.6069/uwlib.55.d.4 | Linked Data Platform Vocabulary<br/>RDF Vocabulary for Linked Data Processes<br/>Linked Data Vocabularies: Children's Literature Categories<br/>Linked Data Platforms<br/>University of Washington Libraries RDA Application Profile Extension |
| uwlswd_ngl | 10.6069/uwlib.55.d.5 | Newspaper Genre List |
| uwlswd_datasets| 10.6069/uwlib.55.a<br/><br/>10.6069/uwlib.55.a.3.1<br/>10.6069/uwlib.55.a.3.2<br/>10.6069/uwlib.55.a.3.3<br/>10.6069/uwlib.55.a.3.4<br/>10.6069/uwlib.55.a.3.5<br/>10.6069/uwlib.55.A.3.6 | VoID Description of the dataset 'University of Washington Libraries' Semantic Web Data'<br/>Instances of the SourceResource Class<br/>Instances of the Aggregation Class<br/>Instances of the WebResource Class<br/>Instances of the Collection Class<br/>Instances of the RightsStatement Class<br/>Instances of the Agent Class |

## Directories
UWLSWD repositories may be divided into directories (or directories with subdirectories, etc.) for the purpose of grouping the multiple serializations (HTML+RDFa, Turtle, RDF/XML, JSON-LD, etc.) for each UWLSWD resource. At the lowest level of this organizational structure are directories containing multiple files with the same file name and different file extensions, for example:
```
sandwich_ontology/
    sandwich_ontology.html
    sandwich_ontology.jsonld
    sandwich_ontology.nt
    sandwich_ontology.rdf
    sandwich_ontology.ttl
```

Name directories in a way which allows for identification of the resource serializations it contains.

If desired, the [file-naming conventions below](#files) may be used to create directory names which mirror filenames (minus the file extension). A more brief directory name which still allows easy identification of the resource may also be used.

**Directory names should adhere to these conventions:**
- lowercase
- underscore (`_`) in place of internal whitespace
- only numbers and letters

**Examples**  
| repository | path to directory from repo root | contents |
|---|---|---|
| uwlswd_vocabs | linked_data_platforms/ | linked_data_platforms.html<br/>linked_data_platforms.jsonld<br/>linked_data_platforms.nt<br/>linked_data_platforms.rdf<br/>linked_data_platforms.ttl |
| uwlswd_vocabs | childrens_literature_categories/ | linked_data_vocabularies_childrens_literature_categories.html<br/>linked_data_vocabularies_childrens_literature_categories.jsonld<br/>linked_data_vocabularies_childrens_literature_categories.nt<br/>linked_data_vocabularies_childrens_literature_categories.rdf<br/>linked_data_vocabularies_childrens_literature_categories.ttl |
| uwlswd_vocabs_marc_006_008 | 008/books_biography/ | books_biography.html<br/>books_biography.jsonld<br/>books_biography.nt<br/>books_biography.rdf<br/>books_biography.ttl |

## Files
For each dataset, vocabulary, or concept scheme, etc., use the `dct:title` or other property value naming the resource to devise a file name.

Use an `@en` values if multilingual resource names are are available.

Do not include version numbers in filenames.

**Filenames should adhere to these conventions:**
- lowercase
- no apostrophe/single quotes (`'`), double quotes (`"`), colons (`:`) or semicolons (`;`)
- no leading or trailing whitespace
- underscore (`_`) in place of internal whitespace

**Examples**  
| `dct:title` | file name |
|---|---|
| The Smiths' Adventure | the_smiths_adventure.rdf |
| UW Libraries: Archaeological Relics | uw_libraries_archaeological_relics.ttl |

## File extensions
- Use file extension `.jsonld` for JSON-LD files
- Use file extension `.rdf` for RDF/XML files
- Use file extension `.html` for HTML + RDFa files

**Examples**  
```
instances_of_the_agent_class.html
instances_of_the_provenance_statement_class.jsonld
instances_of_the_rightsstatement_class.nt
instances_of_the_source_resource_class.rdf
instances_of_the_webresource_class.ttl
```

## DOI metadata file\* names
Use portion of the DOI following `10.6069/` as file name.

\*XML DOI metadata conforms to the [DataCite Metadata Schema](http://schema.datacite.org/meta/kernel-4/) (version 4.4 at time of writing). Metadata instances stored in [uwlswd/DataCite](https://github.com/uwlib-cams/uwlswd/tree/main/DataCite) duplicate metadata submitted to DataCite.

**Examples**  
| title | DOI | file name\*\* |
|---|---|---|
| Newspaper Genre List | 10.6069/UWLIB.55.D.5 | uwlib.55.d.5.xml |
| Linked Data Platform Vocabulary | 10.6069/UWLIB.55.B.1 | uwlib.55.b.1.xml |
| Instances of the ProvenanceStatement Class | 10.6069/uwlswd.2e2b-y833 | uwlswd.2e2b-y833.xml |

\*\**Check for file-name errors when exporting / downloading XML files from DataCite!* See [notes](08_notes#datacite-file-name-errors)
