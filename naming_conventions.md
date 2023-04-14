# Naming conventions

## UWLSWD GitHub repository names
**🚧 DRAFT GUIDANCE 🚧**  
Assign repository names based on categorization of resources as follows:
\1. Datasets:   
*Data describing bibliographic entities, for example the dataset [Instances of the Agent Class](https://doi.org/10.6069/uwlib.55.A.3.6).*  

Devise repository name as follows:
```
uwlswd_datasets_[brief descriptive term or phrase]
```

\2. Vocabularies:  
*Data defining terms for use in resource description, for example the [Newspaper Genre List](https://doi.org/10.6069/uwlib.55.d.5).*  

Devise repository name as follows:
```
uwlswd_vocabs_[brief descriptive term or phrase]
```

### Examples


## UWLSWD dataset and vocabulary file names
**🚧 DRAFT GUIDANCE 🚧**  
For each dataset, vocabulary, or concept scheme, use the `dct:title` or other property value naming the resource to devise a file name. Use an `@en` values if multilingual resource names are are available.  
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

## UWLSWD DOI (DataCite) metadata file\* names
**🚧 DRAFT GUIDANCE 🚧**    
Use portion of the DOI following the last slash ('/). When downloading DataCite XML from DataCite Fabrica, this will be the default file name.

\*XML DOI metadata conforms to the [DataCite Metadata Schema](http://schema.datacite.org/meta/kernel-4/) (version 4.4 at time of writing). Metadata instances stored in [uwlswd_metadata](https://github.com/uwlib-cams/uwlswd_metadata) duplicate metadata submitted to DataCite.

### Examples
| title | DOI | file name |
|---|---|---|
| Newspaper Genre List | 10.6069/UWLIB.55.D.5 | uwlib.55.d.xml |

