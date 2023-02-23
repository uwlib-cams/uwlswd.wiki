# Naming conventions

## UWLSWD GitHub repository names
🚧🚧🚧

### Examples
🚧🚧🚧

## UWLSWD dataset and vocabulary file names
For each dataset, process the value of the `dct:title` describing the dataset (use `en` title values if internationalized titles are available) to create or update filenames as follows:
- Lowercase all letters
- Strip the special characters such as colons [`:`] and apostrophes [`'`]
- Normalize whitespace, and then
    - Strip any leading or trailing whitespace
    - Replace internal whitespace with an underscore

### Examples
| `dct:title` | file name |
|---|---|
| The Smiths' Adventure | the_smiths_adventure.rdf |
| UW Libraries: Archaeological Relics | uw_libraries_archaeological_relics.ttl |

### Notes
- Use the file extension `.jsonld` for JSON-LD files
- Use the file extension `.rdf` for RDF/XML files

## UWLSWD DOI metadata file\* names
Use portion of the DOI following the last slash ('/). When downloading DataCite XML from DataCite Fabrica, this will be the default file name.

\*XML DOI metadata conforms to the [DataCite Metadata Schema](http://schema.datacite.org/meta/kernel-4/) (version 4.4 at time of writing). Metadata instances stored in [uwlswd_metadata](https://github.com/uwlib-cams/uwlswd_metadata) duplicate metadata submitted to DataCite.

### Examples
| `dct:title` | DOI | file name |
|---|---|---|
| Newspaper Genre List | 10.6069/UWLIB.55.D.5 | uwlib.55.d.xml |

