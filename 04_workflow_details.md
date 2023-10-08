:page_facing_up::pencil2: DRAFT

# Dependencies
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

# DataCite Metadata Generation

DataCite metadata can be generated from RDF/XML that meets the [UWLSWD Guidelines](01_resource_guidelines#4-minimal-description-of-a-concept-scheme) using [rdf2datacite.xsl](https://github.com/uwlib-cams/uwlswd/blob/main/xsl/rdf2datacite.xsl).

To generate the DataCite metadata, run the following instructions in command line from the top-level UWLSWD folder.

`java -cp {saxon directory}/saxon-he-{saxon version}.jar net.sf.saxon.Transform -s:{location of RDF/XML file} -xsl:xsl/rdf2datacite.xsl`

Any missing values will output warnings to command line so that the RDF/XML can be corrected before the script is re-run.

  - Values required by the [DataCite schema](https://schema.datacite.org/) will be preceded with 'REQUIRED VALUE MISSING'.
  - Errors related to [agents.xml](https://github.com/uwlib-cams/uwlswd/blob/main/xml/agents.xml) will be preceded by 'WARNING'. These errors may result in missing required values. For details on agents.xml see [specifications and idiosyncrasies](s#specifications-and-idiosyncrasies)
  - Missing values that may be included in DataCite metadata but are not required will also be output to command line


# UWLSWD Serialization

The UWLSWD serialization workflow takes a resource in RDF/XML and:

- formats the RDF/XML file using Python's [RDFLib library](https://rdflib.readthedocs.io/en/stable/gettingstarted.html)
- generates Turtle, N-Triple, and JSON-LD serializations of the resource
- generates a basic HTML page containing embedded Schema.org data and an RDFa table displaying the resource
- ensures each serialization (including the original RDF/XML) has the correct dct:hasFormat triples
- optionally, adds representations of each serialization as tabs on the HTML page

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
   ```
    Generate fancier HTML pages? (yes/no) >
   ```

_main.py can process and serialize one RDF file, or be fed a directory that contains multiple RDF files. If it is the latter, the script will iterate through all RDF files within the directory (including those in folders contained within the directory) to format the RDF file, and to produce the Turtle, N-Triple, JSON-LD, and HTML+RDFa serializations, which will be stored in the same location as the input RDF file._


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

## Specifications and Idiosyncrasies

### Finding the resource DOI
To access the basic information for the resource, the scripts need to identify which `rdf:Description` element describes the whole resource.

Currently, this is done 2 ways.

In XSL, the scripts search for the `rdf:Description/@rdf:about` that starts with `https://doi.org` and does not contain `#`:

```xsl
./rdf:RDF/rdf:Description[not(contains(@rdf:about, '#')) and starts-with(@rdf:about, 'https://doi.org')]
```

This meets the current standard of using a DOI without a `#` to identify a top-level resource, with resources described within this resource identified with `https://doi.org/top-level-resource#resource-described`. Testing that the identifier starts with `https://doi.org` ensures that the script does not mis-identify an `rdf:Description` describing a blank node, which also would not contain a `#`.

In `serialize.py`, the `get_doi()` function uses RDFLib to find the triple where rdf:type has the object `http://www.w3.org/2004/02/skos/core#ConceptScheme` or `http://rdfs.org/ns/void#Dataset`, which are currently the resource types used within UWLSWD resources:

```py
for s, p, o in graph.triples((None, rdflib.URIRef("http://www.w3.org/1999/02/22-rdf-syntax-ns#type"), None)):
    if ("http://www.w3.org/2004/02/skos/core#ConceptScheme" in o) or ("http://rdfs.org/ns/void#Dataset" in o):
         doi = s
```

### Generating GitHub Pages URIs
`main.py` generates the GitHub pages URI of the resource based on the file path that the user inputs.
The file path is entered relative to the local UWLSWD repo folder, where `main.py` is run from.

First, the file extension '.rdf' is removed from the input file path:

```py
file_path_noext = file_path.replace(".rdf", "")
```

This is concatenated with "https://uwlib-cams.github.io/", which also removes the command line ../ which accesses a parent directory, and replaces back-slashes with forward-slashes:

```py
uri_path = "https://uwlib-cams.github.io/" + file_path_noext.replace("../", "").replace("\\", "/")
```

The URI path is used to add the correct `dct:hasFormat` triples to each serialization in `serialize.py()`.

To ensure that the GitHub pages URI is generated properly, the top-level repository containing the RDF file(s) being serialized should be parallel to the UWLSWD folder. This means that **the input file path must not contain any folders that should not be included in the GitHub pages URI**.

Example input file paths:

`../uwlswd_vocabs/childrens_literature_categories` :heavy_check_mark:

`../uwlswd_vocabs` :heavy_check_mark:

`../local_folder/uwlswd_vocabs` :x:

### `agents.xml`

UWLSWD Guidelines prefer IRI values for identifying creators, publishers, and contributors. However, the DataCite schema requires literal values. To accommodate this, all agents that appear in UWLSWD resources must be added to [agents.xml](https://github.com/uwlib-cams/uwlswd/blob/main/xml/agents.xml), where each agent element has the optional subelements of schema:name and schema:sameAs to describe the agent.

[rdf2datacite.xsl](https://github.com/uwlib-cams/uwlswd/blob/main/xsl/rdf2datacite.xsl) uses agents.xml to match agent IRIs from the RDF/XML with schema:sameAs and retrieve the correlating schema:name to output to the DataCite metadata. If the agent IRI does not have a correlated literal, the agent can not be represented in the DataCite metadata.

[rdf2schemaorg.xsl](https://github.com/uwlib-cams/uwlswd/blob/main/xsl/rdf2schemaorg.xsl) also uses agents.xml to describe each agent.
