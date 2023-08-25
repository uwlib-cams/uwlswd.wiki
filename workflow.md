# Steps for Creating New UWLSWD Resources
:file_folder::collision::hammer: UNDER CONSTRUCTION

## 1. Create Dataset

Create a RDF dataset or vocabulary.
This RDF/XML file will be used to generate Turtle, N-Triple, and JSON serializations along with a human-readable XHTML + RDFa file and a DataCite xml metadata file that will be uploaded to DataCite.
See [Guidelines for creating and modeling new resources](guidelines) for further details on creating resources.

### DataCite Requirements

DataCite metadata will be generated based on the dataset rdf/xml file.
Along with the minimal descriptions outlined in the [guidelines](guidelines#step-3-model-the-data), the following triples *must* be included in the original rdf/xml file:

## 2. Upload rdf/xml to GitHub

For naming and storage guidelines, see [naming conventions](naming-conventions).

## 3. Generate and upload DataCite metadata, create DOI

The DataCite metadata should be uploaded to [uwlswd/DataCite](https://github.com/uwlib-cams/uwlswd/tree/main/DataCite).

## 4. Insert DOI in RDF/XML and DataCite metadata XML

Once the draft DOI has been created in DataCite, insert the DOI as appropriate in the RDF/XML and DataCite metadata XML files.

## 5. Run main.py to serialize data

main.py (located in uwlswd/py) initiates the serialization process. Run main.py locally to produce the turtle, n-trible, json, and xhtml + rdfa serializations of the data.

### Running the script
&#x1F6A7;&#x1F6A7;&#x1F6A7;
Run the main.py from the uwlswd top-level folder
```
$ python3 py/main.py
```

The script requires a few inputs from the user when run:

First you must confirm that the terminal is open in the uwlswd top-level directory.

Once this is confirmed, you will be prompted to enter:

1. The full directory path to where the Saxon HE .jar file is stored (e.g. `~/saxon11` or `C:/Users/cpayn/saxon11`)
2. The Saxon HE version number
3. The relative directory path to the rdf file (or directory containing multiple rdf files) for the script to serialize

For dependencies and more details on running the script, see [UWLSWD Serialization](serialization_workflow).

## 5. Complete the DOI on DataCite and upload serializations to GitHub
