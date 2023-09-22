# Updating or Moving UWLSWD Resources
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
This allows the serialization script to generate the correct GitHub pages URIs for the resource, see [workflow details](04_workflow_details) for more information on this process.


## 1. Preprocessing
If the serialization workflow is being used to update or move a resource, the following steps may need to be completed before running main.py:
1. Increment the schema:version number in the RDF/XML - [see details on versioning LINK TO BE ADDED](link here)
2. If the resource is being moved, remove the dct:hasFormat triples that contain the old location. dct:hasFormat triples with the updated URI do not need to be added to the RDF/XML. If they are not already in the RDF/XML, the serialize() function will add them.

## 2. Generate and upload DataCite metadata if any information has changed
**If the RDF/XML meets current minimal requirements, run the following instructions in command line from the top-level UWLSWD folder to generate updated DataCite metadata.**

`java -cp {saxon directory}/saxon-he-{saxon version}.jar net.sf.saxon.Transform -s:{location of RDF/XML file} -xsl:xsl/rdf2datacite.xsl`

If any elements required by the DataCite schema are missing in the RDF/XML file, the script will print those within command line.
If this occurs, update the RDF/XML as necessary and run the script again.

The generated DataCite metadata file will be saved in UWLSWD/DataCite/ and named for the last segment of the resource DOI.

**If the RDF/XML is an older resource and does not meet current minimal requirements, changes to DataCite metadata must be made manually.**

This may include:
  - removing the version from DataCite metadata
  - updating formats/format to 'text/html'
  - Ensuring title and description values match the RDF/XML dct:title and dct:description values

## 5. Run main.py to serialize data
*NOTE: there are currently two workflows that use seperate XSL sheets*

- *for old resources - rdf2htmlrdfa-plusdc.xsl uses dc2schemaorg.xsl to generate schema.org markup from the DataCite XML files*
   - *in main.py:* `rdf2rdfa_stylesheet = "xsl/rdf2htmlrdfa-plusdc.xsl"`
- *for resources that meet current minimal description requirements - rdf2htmlrdfa.xsl uses rdf2schemaorg.xsl*
   - *in main.py:* `rdf2rdfa_stylesheet = "xsl/rdf2htmlrdfa.xsl"`

[main.py](https://github.com/uwlib-cams/uwlswd/blob/main/py/main.py) (located in UWLSWD/py) initiates the serialization process. Run main.py locally to produce the Turtle, N-Triple, JSON, and HTML + RDFa serializations of the data.

For dependencies and more details on running the script, see [UWLSWD Serialization](04_workflow_details).

### Running the script
In main.py, ensure that the `rdf2rdfa_stylsheet` variable is set to the correct value as described above.

**Run main.py from the UWLSWD top-level folder**

*Running scripts with certain Python versions may require* `python` *in place of* `python3` *for some systems*  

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

## 4. Upload to GitHub

Upload the RDF/XML, Turtle, N-Triple, and HTML + RDFa files to GitHub.
Push the updated DataCite metadata file to GitHub.

For naming and storage guidelines, see [naming conventions](06_naming_conventions).

## 5. Update the DOI on DataCite and ensure everything dereferences
