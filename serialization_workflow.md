# UWLSWD Serialization
:page_facing_up::pencil2: DRAFT

## Dependencies
- [Python](https://www.python.org/downloads/) for Windows or WSL (recommend v3.8 or above)
- [RDFLib](https://rdflib.readthedocs.io/en/stable/gettingstarted.html)
  - `$ pip3 install rdflib`
- [`lxml.etree`](https://lxml.de/installation.html#installation)
  - `$ pip3 install lxml` **MAYBE**
- Java
  - `$ sudo apt install openjdk-11-jre-headless`
- [Saxon](https://urldefense.com/v3/__https://sourceforge.net/projects/saxon/files/__;!!K-Hz7m0Vt54!hNV4NO-ubtIv9Td5e7MCCwuY_LqHZ0BbYe_KJHUm4MPNqhiBPM0ZUvLd3UeDvx_ExGbxWaARvi9yOd4$)
  - For further documentation: [Getting started with SaxonJ](https://www.saxonica.com/html/documentation11/about/gettingstarted/gettingstartedjava.html)
  - `Saxon-HE` > `11` > `Java` > `SaxonHE11.5J.zip`
    - _Note: choose the highest version number of Saxon. SaxonJ-HE 11.5 was the highest version at time of writing._
  - Create `saxon11` folder in Windows or WSL and extract `SaxonHE11.5J.zip` to folder
    - Take note of the full directory path to this `saxon11` folder
  - Test: `$ java -cp {path_to_directory}/saxon11/saxon-he-{version_number}.jar net.sf.saxon.Query -t -qs:"current-date()"` and confirm output as follows:
```
SaxonJ-HE 11.1 from Saxonica
Java version 11.0.16
Analyzing query from {current-date()}
Analysis time: 201.4221 milliseconds
<?xml version="1.0" encoding="UTF-8"?>2022-09-13-07:00Execution time: 31.4952ms
Memory used: 11Mb
```

## [main.py](https://github.com/uwlib-cams/uwlswd/blob/main/py/main.py)
This script requires the following inputs from the user at the start of running:
1. Confirmation that the script is being run from the top-level of the uwlswd directory
2. The full directory path to where the Saxon HE .jar file is stored (e.g. `~/saxon11` or `C:/Users/cpayn/saxon11`)
3. The Saxon HE version number

4. The relative directory path to the RDF file (or directory containing multiple RDF files) for the script to serialize
main.py can process and serialize one RDF file, or be fed a directory that contains multiple RDF files. If it is the latter, the script will iterate through all RDF files within the directory (including those in folders contained within the directory) to format the RDF file, and to produce the Turtle, N-Triple, JSON-LD, and HTML+RDFa serializations, which will be stored in the same location as the input RDF file.

The script:
- Uses RDFLib to process the RDF/XML file and save it in the RDFLib style
- Runs serialize.py to produce Turtle, N-Triple, and JSON serializations
- Uses Saxon to call the XHTML + RDFa stylesheets to produce the human-readable serialization
- Optionally, runs fancify_HTML() to produce a web-page with multiple visualizations of the data

## [serialize.py](https://github.com/uwlib-cams/uwlswd/blob/main/py/serialize.py)
This script:
- Uses RDFLib to produce Turtle, N-Triple, and JSON serializations from the RDF/XML input
- Adds the appropriate dct:hasFormat triples to each serializations
- Saves these serializations in the same location as the original file

*NOTE: serialize.py can be run with any of the above formats as input, currently main.py only accepts RDF/XML*

## XHTML + RDFa stylesheets
XSLT stylesheets are used to generate the XHTML + RDFa serialization from RDF/XML.

### rdf2rdfa.xsl (currently rdf2rdfa-draft.xsl)
rdf2rdfa.xsl:
1. Gathers all necessary variables by:
    - parsing the relative file path of the dataset from the input file to produce links in the HTML+RDFa output
    - identifying the dataset or vocabulary's DOI and using it to find the DataCite metadata file located in uwlswd/DataCite
    - Storing the dataset or vocabulary's version from the RDF/XML
2. Generates the HTML+RDFa file using this information, including:
    - adding the title and description of the dataset or vocabulry at the top of the HTML page from the DataCite metadata
    - calling the schemaOrgMarkup template from [schemaOrgMarkup.xsl](link here) with the metadata file and the version as parameters
    - adding the dct:hasFormat triple containing the link to the rdf/xml file as a node within the input file's data
    - passing all file data to the rdf2rdfa-table.xsl templates, which produces a table of each triple's subject, predicate and object including embedded RDFa
    - producing contact and license information

### schemaOrgMarkup.xsl
The schemaOrgMarkup template generates schema.Org data from the resource's DataCite metadata file.

### rdf2rdfa-table.xsl
