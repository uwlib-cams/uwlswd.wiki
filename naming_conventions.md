# Naming conventions

## GitHub repository names
**🚧 DRAFT GUIDANCE 🚧**  

Assign repository names based on categorization of resources as follows:  
### 1. Datasets
*Data describing bibliographic entities, for example the dataset [Instances of the Agent Class](https://doi.org/10.6069/uwlib.55.A.3.6).*  

`uwlswd_datasets` + OPTIONAL `_[brief descriptive term or phrase]`

### 2. Vocabularies
*Data defining terms for use in resource description, for example the [Newspaper Genre List](https://doi.org/10.6069/uwlib.55.d.5).*  

`uwlswd_vocabs` + OPTIONAL `_[brief descriptive term or phrase]`

### Examples
| repository name | DOI(s) | description |
|---|---|---|
| uwlswd_vocabs | 10.6069/uwlib.55.b.1, 10.6069/uwlib.55.b.2, 10.6069/uwlib.55.b.3, 10.6069/uwlib.55.d.2, 10.6069/uwlib.55.d.4 | Linked Data Platform Vocabulary, RDF Vocabulary for Linked Data Processes, Linked Data Vocabularies: Children's Literature Categories, Linked Data Platforms, University of Washington Libraries RDA Application Profile Extension |
| uwlswd_datasets_dpla | 10.6069/uwlib.55.a, 10.6069/uwlib.55.a.3.1, 10.6069/uwlib.55.a.3.2, 10.6069/uwlib.55.a.3.3, 10.6069/uwlib.55.a.3.4, 10.6069/uwlib.55.a.3.5, 10.6069/uwlib.55.A.3.6 | VoID Description of the dataset 'University of Washington Libraries' Semantic Web Data', Instances of the SourceResource Class, Instances of the Aggregation Class, Instances of the WebResource Class, Instances of the Collection Class, Instances of the RightsStatement Class, Instances of the Agent Class |

## Dataset and vocabulary file names
For each dataset, vocabulary, or concept scheme, use the `dct:title` or other property value naming the resource to devise a file name. Use an `@en` values if multilingual resource names are are available.  
Do not include version numbers in filenames.  
Create filenames as follows:
- Lowercase all letters
- Strip special characters such as colons [`:`] and apostrophes [`'`]
- Normalize whitespace
- Strip leading or trailing whitespace
- Replace internal whitespace with an underscore

### Examples
| `dct:title` | file name |
|---|---|
| The Smiths' Adventure | the_smiths_adventure.rdf |
| UW Libraries: Archaeological Relics | uw_libraries_archaeological_relics.ttl |

### Notes
File extensions:  
- Use file extension `.jsonld` for JSON-LD files
- Use file extension `.rdf` for RDF/XML files

## Dataset and vocabulary metadata file names
### DOI (DataCite) metadata file\* names
Use portion of the DOI following the last slash ('/). When downloading DataCite XML from DataCite Fabrica, this will be the default file name.

\*XML DOI metadata conforms to the [DataCite Metadata Schema](http://schema.datacite.org/meta/kernel-4/) (version 4.4 at time of writing). Metadata instances stored in [uwlswd_metadata](https://github.com/uwlib-cams/uwlswd_metadata) duplicate metadata submitted to DataCite.

#### Examples
| title | DOI | file name\*\* |
|---|---|---|
| Newspaper Genre List | 10.6069/UWLIB.55.D.5 | uwlib.55.d.5.xml\*\* |
| Linked Data Platform Vocabulary | 10.6069/UWLIB.55.B.1 | uwlib.55.b.1.xml\*\* |

\*\**Check for file-name errors when exporting / downloading XML files from DataCite!* See [notes](notes#datacite-file-name-errors)
