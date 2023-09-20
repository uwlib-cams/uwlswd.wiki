# Steps for Creating New UWLSWD Resources
:file_folder::collision::hammer: UNDER CONSTRUCTION

## 1. Create Resource

Create an RDF dataset or vocabulary.
This RDF/XML file will be used to generate Turtle, N-Triple, and JSON serializations along with a human-readable HTML + RDFa file and a DataCite XML metadata file that will be uploaded to DataCite.

See [guidelines for creating and modeling new resources](guidelines) and specifically [minimal required descriptions](https://github.com/uwlib-cams/uwlswd/wiki/guidelines#step-3-model-the-data) for further details on creating resources.

## 2. Create and Insert DOI in RDF/XML
Once the draft DOI has been created in DataCite, insert the DOI as appropriate in the RDF/XML file.

## 3. Generate and upload DataCite metadata

To generate the DataCite metadata - run the following instructions in command line from the top-level UWLSWD folder.

`java -cp {saxon directory}/saxon-he-{saxon version}.jar net.sf.saxon.Transform -s:{location of RDF/XML file} -xsl:xsl/rdf2datacite.xsl`

If any elements required by the DataCite schema are missing in the RDF/XML file, the script will print those within command line.
If this occurs, update the RDF/XML as necessary and run the script again.

The generated DataCite metadata file will be saved in UWLSWD/DataCite/ and named for the last segment of the resource DOI.

## 5. Run main.py to serialize data
*NOTE: there are currently two workflows that use seperate XSL sheets*

- *for old resources - rdf2htmlrdfa-plusdc.xsl uses dc2schemaorg.xsl to generate schema.org markup from the DataCite XML files*
   - *in main.py:* `rdf2rdfa_stylesheet = "xsl/rdf2htmlrdfa-plusdc.xsl"`
- *for resources that meet current minimal description requirements - rdf2htmlrdfa.xsl uses rdf2schemaorg.xsl*
   - *in main.py:* `rdf2rdfa_stylesheet = "xsl/rdf2htmlrdfa.xsl"`

[main.py](https://github.com/uwlib-cams/uwlswd/blob/main/py/main.py) (located in UWLSWD/py) initiates the serialization process. Run main.py locally to produce the Turtle, N-Triple, JSON, and HTML + RDFa serializations of the data.

### Running the script
**Run main.py from the UWLSWD top-level folder**

```
$ python3 py/main.py
```

The script requires a few inputs from the user when run:

First you must confirm that the terminal is open in the UWLSWD top-level directory.

Once this is confirmed, you will be prompted to enter:

1. The full directory path to where the Saxon HE .jar file is stored (e.g. `~/saxon11` or `C:/Users/{username}/saxon11`)
2. The Saxon HE version number
3. The relative directory path to the RDF file (or directory containing multiple RDF files) for the script to serialize
4. Whether to produce a simple HTML+RDFa file or run `fancify_HTML()` to produce an HTML+RDFa file that visualizes each serialization alongside the RDFa table

For dependencies and more details on running the script, see [UWLSWD Serialization](serialization_workflow).

## 4. Upload to GitHub

Upload the RDF/XML, Turtle, N-Triple, and HTML + RDFa files to GitHub.
Push the updated DataCite metadata file to GitHub.

For naming and storage guidelines, see [naming conventions](naming-conventions).

## 5. Complete the DOI on DataCite and ensure everything dereferences
