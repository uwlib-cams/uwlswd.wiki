# Steps for Creating and Updating UWLSWD Resources
:file_folder::collision::hammer: UNDER CONSTRUCTION

## 0. Setting up local repositories for running scripts
You'll need to clone the UWLSWD repository, along with the repository containing the RDF/XML file(s) that will be processed.
The RDF/XML file(s) can be in subfolders within the repository, but the repository folder and the UWLSWD repository folder should be stored at the same location in your file system. That is, they must both be placed in the same folder, at the same level in the file-system hierarchy:
```
[containing folder]
  | ...
  | --- [resource repository]
  | --- [uwlswd repository]
  | ...
```
This allows the serialization script to generate the correct GitHub pages URIs for the resource, see Workflow Details > [Generating GitHub Pages URIs](03_workflow_details#generating-github-pages-uris) for more information on this process.

## 1. Create or update resources

### New resources
You will need this resource serialized as RDF/XML to generate Turtle, N-Triple, and JSON serializations along with a human-readable HTML+RDFa file and a DataCite XML metadata file that will be uploaded to DataCite.

Per our [versioning guidelines](06_versioning#assigning-and-interpreting-uwlswd-version-numbers), new resources are assigned an initial version of 1-0-0.

See [guidelines for creating and modeling new resources](01_resource_guidelines) and specifically [minimal required descriptions](01_resource_guidelines#step-3-model-the-data) for further details on creating resources, and Naming Conventions > [files](05_naming_conventions#files) and [file extensions](05_naming_conventions#file-extensions) for additional information about file management.

### Updated resources
If the serialization workflow is being used to update or move a resource, the following steps may need to be completed before running main.py:
1. Prepare an updated RDF/XML serialization of the resource.
2. Increment the `schema:version` number in the RDF/XML - see [further information about versioning](06_versioning#assigning-and-interpreting-uwlswd-version-numbers).
3. If the resource is being moved, remove the `dct:hasFormat` triples that contain the old location. `dct:hasFormat` triples with the updated URI do not need to be added to the RDF/XML. If they are not already in the RDF/XML, the `serialize()` function will add them.


## 2. Generate and upload DataCite metadata
### New resources
1. Generate a draft DOI in DataCite and insert the DOI as appropriate in the RDF/XML file.
2. To generate the XML metadata conforming to the DataCite Metadata Schema for submission when registering the DOI, run [datacite_metadata.py](https://github.com/uwlib-cams/uwlswd/blob/main/py/datacite_metadata.py) from the top-level UWLSWD folder.

If any elements required by the DataCite schema are missing in the RDF/XML file, the script will print those within command line.
If this occurs, update the RDF/XML as necessary and run the script again.

The generated DataCite metadata file will be saved in uwlswd/DataCite/ and named for the last segment of the resource DOI. See Naming conventions > [DOI metadata file names](https://github.com/uwlib-cams/uwlswd/wiki/05_naming_conventions#doi-metadata-file-names) for further information.

To run the script, you will need:
1. the terminal open in the top-level UWLSWD folder
2. the full directory path to the Saxon HE .jar file
3. the Saxon HE version number
4. The relative directory path to the RDF/XML file (or directory containing multiple RDF files) you want to generate metadata from

### Updated resources
**If the RDF/XML meets current minimal requirements, run [datacite_metadata.py](https://github.com/uwlib-cams/uwlswd/blob/main/py/datacite_metadata.py) from the top-level UWLSWD folder to generate updated DataCite metadata:**

If any elements required by the DataCite schema are missing in the RDF/XML file, the script will print those within command line.
If this occurs, update the RDF/XML as necessary and run the script again.

The generated DataCite metadata file will be saved in uwlswd/DataCite/ and named for the last segment of the resource DOI. See Naming conventions > [DOI metadata file names](https://github.com/uwlib-cams/uwlswd/wiki/05_naming_conventions#doi-metadata-file-names) for further information.

To run the script, you will need:
1. the terminal open in the top-level UWLSWD folder
2. the full directory path to the Saxon HE .jar file
3. the Saxon HE version number
4. The relative directory path to the RDF/XML file (or directory containing multiple RDF files) you want to generate metadata from

**If the RDF/XML is an older resource and does not meet current minimal requirements, changes to DataCite metadata must be made manually.**

This may include:
  - removing the version from DataCite metadata
  - updating formats/format to 'text/html'
  - Ensuring title and description values match the RDF/XML `dct:title` and `dct:description` values

## 3. Run main.py to serialize data

[main.py](https://github.com/uwlib-cams/uwlswd/blob/main/py/main.py) (located in uwlswd/py) initiates the serialization process. Run main.py locally to produce the Turtle, N-Triple, JSON, and HTML + RDFa serializations of the data.

Information on [dependencies](03_workflow_details#dependencies) and [more details about main.py](03_workflow_details#mainpy), are available in [Workflow Details](03_workflow_details).

### Running the script

**Run main.py from the UWLSWD top-level folder**

*Running scripts with certain Python versions may require* `python` *in place of* `python3` *for some systems*  

```
$ python3 py/main.py
```

The script requires a few inputs from the user when run:

First you must confirm that the terminal is open in the UWLSWD top-level directory.
  ```
   Please confirm:
   1) Terminal is open in the uwlswd top-level directory
   2) You have the full directory path to where the Saxon processor .jar file is located ready
   OK to proceed? (Yes or No):
  >
  ```

Once this is confirmed, you will be prompted to enter:

1. The full directory path to where the Saxon HE .jar file is stored
  ```
   Enter the full directory path to where your Saxon HE .jar file is stored
   For example: ~/saxon, c:/Users/cpayn/saxon11, etc.
   >
   ```
2. The Saxon HE version number
  ```
   Enter your Saxon HE version number (this will be in the .jar file name)
   For example: '11.1', '11.4', etc.
   >
   ```
3. The relative directory path to the RDF file (or directory containing multiple RDF files) for the script to serialize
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
   - To generate this data from the RDF/XML, enter yes to this prompt and `main.py` will call [rdf2htmlrdfa.xsl](https://github.com/uwlib-cams/uwlswd/blob/main/xsl/rdf2htmlrdfa.xsl) which uses [rdf2schemaorg.xsl](https://github.com/uwlib-cams/uwlswd/blob/main/xsl/rdf2schemaorg.xsl).
   - If you enter no, `main.py` will call [rdf2htmlrdfa-plusdc.xsl](https://github.com/uwlib-cams/uwlswd/blob/main/xsl/rdf2htmlrdfa-plusdc.xsl) which uses [datacite2schemaorg.xsl](https://github.com/uwlib-cams/uwlswd/blob/main/xsl/datacite2schemaorg.xsl) to generate Schema.org data from the resource's DataCite metadata XML file, which must be located in uwlswd/DataCite/.
5. Whether to produce a simple HTML+RDFa file or run `fancify_HTML()` to produce an HTML+RDFa file that visualizes each serialization alongside the RDFa table (see Workflow Details > [fancyhtml.py](03_workflow_details#fancyhtmlpy) for more information)
  ```
   Generate fancier HTML pages? (yes/no) >
  ```

## 4. Upload to GitHub

Upload the RDF/XML, Turtle, N-Triple, JSON-LD, and HTML+RDFa files to GitHub.
Push the updated DataCite metadata file to GitHub.

For naming and storage guidelines, see [naming conventions](05_naming_conventions).

## 5. Complete DOI registration

1. Ensure `dct:hasFormat` values in the RDF/XML serialization (and thus all the additional serializations) have the correct values and dereference properly.
2. Ensure that the `<link>` elements in the HTML head have the correct values and dereference properly.
3. Complete the DOI registration and ensure that the DOI dereferences to the correct URL.
