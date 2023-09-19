# Naming conventions
**🚧 DRAFT GUIDANCE 🚧** 

## GitHub repositories
Assign repository names as follows:  

`uwlswd_` + `[brief descriptive term or phrase; words separated by underscores]`

**Examples**  
| repository name | DOI(s) | description |
|---|---|---|
| uwlswd_vocabs | 10.6069/uwlib.55.b.1, 10.6069/uwlib.55.b.2, 10.6069/uwlib.55.b.3, 10.6069/uwlib.55.d.2, 10.6069/uwlib.55.d.4 | Linked Data Platform Vocabulary, RDF Vocabulary for Linked Data Processes, Linked Data Vocabularies: Children's Literature Categories, Linked Data Platforms, University of Washington Libraries RDA Application Profile Extension |
| uwlswd_ngl | 10.6069/uwlib.55.d.5 | Newspaper Genre List |
| uwlswd_datasets| 10.6069/uwlib.55.a, 10.6069/uwlib.55.a.3.1, 10.6069/uwlib.55.a.3.2, 10.6069/uwlib.55.a.3.3, 10.6069/uwlib.55.a.3.4, 10.6069/uwlib.55.a.3.5, 10.6069/uwlib.55.A.3.6 | VoID Description of the dataset 'University of Washington Libraries' Semantic Web Data', Instances of the SourceResource Class, Instances of the Aggregation Class, Instances of the WebResource Class, Instances of the Collection Class, Instances of the RightsStatement Class, Instances of the Agent Class |

## Directories
Repositories may be divided into multiple folders (directories) at the top level for 

**Examples**  
| path to directory from repo root directory | contents |
|---|---|
| linked_data_platforms | linked_data_platforms.rdf <br/> linked_data_platforms.ttl |


## Files
*For each dataset, vocabulary, or concept scheme, etc., use the `dct:title` or other property value naming the resource to devise a file name.* Use an `@en` values if multilingual resource names are are available. Do not include version numbers in filenames. Create filenames as follows:
- LOWERCASE: all letters
- STRIP: apostrophe/single quote [`'`], double quote [`"`], colon [`:`], semicolon [`;`]
- NORMALIZE whitespace, STRIP leading or trailing whitespace
- REPLACE: internal whitespace with underscore [`_`]


**Examples**  
| `dct:title` | file name |
|---|---|
| The Smiths' Adventure | the_smiths_adventure.rdf |
| UW Libraries: Archaeological Relics | uw_libraries_archaeological_relics.ttl |

## File extensions
- Use file extension `.jsonld` for JSON-LD files
- Use file extension `.rdf` for RDF/XML files

**Examples**  
...

## DOI metadata file\* names
Use portion of the DOI following `10.6069/` as file name. 

\*XML DOI metadata conforms to the [DataCite Metadata Schema](http://schema.datacite.org/meta/kernel-4/) (version 4.4 at time of writing). Metadata instances stored in [uwlswd/DataCite](https://github.com/uwlib-cams/uwlswd/tree/main/DataCite) duplicate metadata submitted to DataCite.

**Examples**  
| title | DOI | file name\*\* |
|---|---|---|
| Newspaper Genre List | 10.6069/UWLIB.55.D.5 | uwlib.55.d.5.xml |
| Linked Data Platform Vocabulary | 10.6069/UWLIB.55.B.1 | uwlib.55.b.1.xml |
| Instances of the ProvenanceStatement Class | 10.6069/uwlswd.2e2b-y833 | uwlswd.2e2b-y833 |

\*\**Check for file-name errors when exporting / downloading XML files from DataCite!* See [notes](notes#datacite-file-name-errors)
