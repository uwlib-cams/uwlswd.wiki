# UWLSWD Serialization
:page_facing_up::pencil2: DRAFT

The UWLSWD serialization workflow takes a resource in RDF/XML and:

- formats the RDF/XML file using Python's [RDFLib library](https://rdflib.readthedocs.io/en/stable/gettingstarted.html)
- generates Turtle, N-Triple, and JSON-LD serializations of the resource
- generates a basic HTML page containing embedded Schema.org data and an RDFa table displaying the resource
- ensures each serialization (including the original RDF/XML) has the correct dct:hasFormat triples
- optionally, adds representations of each serialization as tabs on the HTML page

## Dependencies
*[Installing Python packages](https://packaging.python.org/en/latest/tutorials/installing-packages/) may require* `pip` *in place of* `pip3` *for some systems*  
- [Python](https://www.python.org/downloads/) for Windows or WSL (recommend v3.8 or above)
- [`lxml.etree`](https://lxml.de/installation.html#installation)
  - `$ pip3 install lxml`
- [RDFLib](https://rdflib.readthedocs.io/en/stable/gettingstarted.html)
  - `$ pip3 install rdflib`
- Java
  - Windows: [download Java](https://www.java.com/en/download/) and ensure PATH is set up correctly
  - WSL: `$ sudo apt install openjdk-11-jre-headless`
- Saxon processor from [Saxonica](https://www.saxonica.com/welcome/welcome.xml)
  - For further documentation: [Getting started with SaxonJ](https://www.saxonica.com/html/documentation11/about/gettingstarted/gettingstartedjava.html)
  - The free Saxon-HE (Home Edition) is available for download from GitHub - see Saxonica/[Saxon-HE](https://github.com/Saxonica/Saxon-HE/) > [releases](https://github.com/Saxonica/Saxon-HE/releases)
  - The Saxon-HE repository README file provides information about current Saxon releases; we run sinopia_maps and map_storage stylesheets using version 11.5 or higher.
- Create `saxon11` folder in Windows or WSL and extract `SaxonHE11.5J.zip` to folder
  - Take note of the full directory path to this `saxon11` folder
- Test: `$ java -cp {path_to_directory}/saxon-he-{saxon_version}.jar net.sf.saxon.Query -t -qs:"current-date()"` and confirm output appears similar to the following:
```
SaxonJ-HE 11.5 from Saxonica
Java version 11.0.20.1
Analyzing query from {current-date()}
Analysis time: 378.7204 milliseconds
<?xml version="1.0" encoding="UTF-8"?>2023-09-20-07:00Execution time: 64.2685ms
Memory used: 11Mb
```
## Finding the resource DOI

## Generating GitHub Pages URIs

## [main.py](https://github.com/uwlib-cams/uwlswd/blob/main/py/main.py)
This script requires the following inputs from the user at the start of running:
1. Confirmation that the script is being run from the top-level of the UWLSWD directory
  ```
   Please confirm:
   1) Terminal is open in the uwlswd top-level directory
   2) You have the full directory path to where the Saxon processor .jar file is located ready
   OK to proceed? (Yes or No):
  >
  ```
2. The full directory path to where the Saxon HE .jar file is stored
  ```
   Enter the full directory path to where your Saxon HE .jar file is stored
   For example: ~/saxon, c:/Users/cpayn/saxon11, etc.
   >
   ```
3. The Saxon HE version number
  ```
   Enter your Saxon HE version number (this will be in the .jar file name)
   For example: '11.1', '11.4', etc.
   >
   ```
4. The relative directory path to the RDF file (or directory containing multiple RDF files) for the script to serialize
   ```
    Enter the path of the folder or file relative to the working directory.
      The file must have the extenstion ".rdf",
      if entering the path of a folder, each '.rdf' file within the directory will be serialized
      For example: ../uwlswd_vocabs or ../uwlswd_vocabs/linked_data_platforms.rdf
      >
      ```
4. How to generate Schema.org metadata.
   ```
    Generate schema.org data from rdf/xml?
    If no, schema.org data will be generated using the DataCite metadata file located in UWLSWD/DataCite.
        (yes/no) >
    ```
    - To generate this data from the RDF/XML, enter yes to this prompt and `main.py` will call `rdf2htmlrdfa.xsl` which uses `rdf2schemaorg.xsl`.
    - If you enter no, `main.py` will call `rdf2htmlrdfa-plusdc.xsl` which uses `dc2schemaorg.xsl` to generate Schema.org data
5. Whether to produce a simple HTML+RDFa file or run `fancify_HTML()` to produce an HTML+RDFa file that visualizes each serialization alongside the RDFa table
   `Generate fancier HTML pages? (yes/no) > `

_main.py can process and serialize one RDF file, or be fed a directory that contains multiple RDF files. If it is the latter, the script will iterate through all RDF files within the directory (including those in folders contained within the directory) to format the RDF file, and to produce the Turtle, N-Triple, JSON-LD, and HTML+RDFa serializations, which will be stored in the same location as the input RDF file._

5. Whether to produce a simple HTML+RDFa file or run `fancify_HTML()` to produce an HTML+RDFa file that visualizes each serialization alongside the RDFa table

The script:
- Uses RDFLib to process the RDF/XML file and save it in the RDFLib style
- Runs serialize.py to produce Turtle, N-Triple, and JSON serializations
- Uses Saxon to call the HTML + RDFa stylesheets to produce the human-readable serialization
- Optionally, runs fancify_HTML() to produce a web-page with multiple visualizations of the data

## [serialize.py](https://github.com/uwlib-cams/uwlswd/blob/main/py/serialize.py)
This script:
- Uses RDFLib to produce Turtle, N-Triple, and JSON serializations from the RDF/XML input
- Adds the appropriate dct:hasFormat triples to each serialization
- Saves these serializations in the same location as the original file

*NOTE: serialize.py can be run with any of the above formats as input, currently main.py only accepts RDF/XML*

## HTML + RDFa stylesheets
*NOTE: there are currently two workflows that use seperate XSL sheets*

- *for old resources - rdf2htmlrdfa-plusdc.xsl uses dc2schemaorg.xsl to generate schema.org markup from the DataCite XML files*
   - *in main.py:* `rdf2rdfa_stylesheet = "xsl/rdf2htmlrdfa-plusdc.xsl"`
- *for resources that meet current minimal description requirements - rdf2htmlrdfa.xsl uses rdf2schemaorg.xsl*
   - *in main.py:* `rdf2rdfa_stylesheet = "xsl/rdf2htmlrdfa.xsl"`

XSLT stylesheets are used to generate the HTML + RDFa serialization from RDF/XML.

### [rdf2htmlrdfa.xsl](https://github.com/uwlib-cams/uwlswd/blob/main/xsl/rdf2htmlrdfa.xsl)
This script generates the HTML+RDFa file, including:
- adds the title and description of the dataset or vocabulary at the top of the HTML page
- calls the rdf2schemaorg template from [rdf2schemaorg.xsl](https://github.com/uwlib-cams/uwlswd/blob/main/xsl/rdf2schemaorg.xsl) which generates schema.org metadata from the RDF/XML file
- adds the dct:hasFormat triple containing the link to the RDF/XML file as a node within the input file's data
- passes all file data to the rdf2rdfa-table.xsl templates, which produce a table of each triple's subject, predicate and object including embedded RDFa

### [rdf2rdfa-table.xsl](https://github.com/uwlib-cams/uwlswd/blob/main/xsl/rdf2rdfa-table.xsl)


## [fancyhtml.py](https://github.com/uwlib-cams/uwlswd/blob/main/py/fancyhtml.py)
main.py includes an option to run `fancify_HTML()` once the HTML+RDFa has been generated by the XSL scripts.

This function uses the lxml.etree library to parse the HTML file and adjust the formatting and content.
It produces an HTML page that contains all of the same information, along with tabs that show the RDF/XML, Turtle, N-Triple, and JSON-LD formats within the page, with download links beside each visualization.

Using `fancify_HTML()` is completely optional.
