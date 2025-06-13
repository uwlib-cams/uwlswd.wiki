# Steps for Creating and Updating UWLSWD Resources
The UWLSWD Publishing & Management Workflow is set up to prepare data for publishing.

This process includes generating DataCite metadata, formatting the RDF/XML file, producing Turtle, N-Triples, and JSON-LD serializations from the RDF/XML, generating an HTML+RDFa serialization with embedded Schema.org data, and adding metadata to describe these formats within the different serializations.

## 0. Setting up

### Local repositories
You'll need to clone the UWLSWD repository, along with the repository containing the RDF/XML file(s) that will be processed.
The RDF/XML file(s) can be in subfolders within the repository, but the repository folder and the UWLSWD repository folder should be stored at the same location in your file system. That is, they must both be placed in the same folder, at the same level in the file-system hierarchy:
```
[containing folder]
  | ...
  | --- [resource repository]
  | --- [uwlswd repository]
  | ...
```
This allows the serialization script to generate the correct GitHub Pages URIs for the resource, see Workflow Details > [Generating GitHub Pages URIs](03_workflow_details#generating-github-pages-uris) for more information on this process.

### If updating a published resource\*, create a branch
If you are changing data in a vocabulary, dataset, or other resource which has already been published\*, create a branch in the resource's repository to make your changes. This will allow for careful review of changes before these become visible in published data\*\*.

- **Let the UWLSWD team know [which UWLSWD repository](https://github.com/orgs/uwlib-cams/teams/uwlswd/repositories) you are creating a branch in**
- **Pull changes before branching**
- **Create a meaningful branch name (for example, `add_skos_definitions`)**

See GitHub docs [Creating and deleting branches within your repository](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-and-deleting-branches-within-your-repository) for additional information about creating a branch. Ask a UWLSWD repository administrator if you have any questions about creating a branch. 

**If updating a published\* resource, ensure that you are committing changes to a branch for the work, and not the main branch.**

In command line,`$ git branch -v -a` allows you to view all local and remote branches, while `$ git switch [branch name]` will allow you to switch to the branch you want to work in. In GitHub Desktop, you can select the branch you want to work in from the top menu bar.

\* *That is, if the DOI for the target vocabulary, dataset, or other resource has been registered, is findable, and points to a UWLSWD URL (this will be a URL beginning with `https://uwlib-cams.github.io/`, for example, `https://uwlib-cams.github.io/uwlswd_ngl/newspaper_genre_list.html`.)*

\*\* *GitHub pages publishes from the `main` branch of UWLSWD repositories.*

### Dependencies
The following packages and libraries are required to run this workflow:

#### Python
*[Installing Python packages](https://packaging.python.org/en/latest/tutorials/installing-packages/) may require* `pip` *in place of* `pip3` *for some systems*  
- [Python](https://www.python.org/downloads/) for Windows or WSL (recommend v3.8 or above)
- [`lxml.etree`](https://lxml.de/installation.html#installation)
  - `$ pip3 install lxml`
- [RDFLib](https://rdflib.readthedocs.io/en/stable/gettingstarted.html)
  - `$ pip3 install rdflib`

#### Saxon Processor for XSLT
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

## 1. Create or update resources

### New resources
You will need this resource serialized as RDF/XML to generate Turtle, N-Triple, and JSON serializations along with a human-readable HTML+RDFa file and a DataCite XML metadata file, which will be uploaded to DataCite and stored in the uwlswd repository.

Per our [versioning guidelines](06_versioning#assigning-and-interpreting-uwlswd-version-numbers), new resources are assigned an initial version of 1-0-0.

See [guidelines for creating and modeling new resources](01_resource_guidelines) and specifically [minimal required descriptions](01_resource_guidelines#step-3-model-the-data) for further details on creating resources, and Naming Conventions > [files](05_naming_conventions#files) and [file extensions](05_naming_conventions#file-extensions) for additional information about file management.

### Updated resources
If the serialization workflow is being used to update and/or move a resource, the following steps may need to be completed before running main.py:
1. Prepare an updated RDF/XML serialization of the resource.
2. Increment the `schema:version` number in the RDF/XML - see [further information about versioning](06_versioning#assigning-and-interpreting-uwlswd-version-numbers).
3. If the resource is being moved, remove the `dct:hasFormat` triples that contain the old location. `dct:hasFormat` triples with the updated URI do not need to be added to the RDF/XML. If they are not already in the RDF/XML, the `serialize()` function will add them.


## 2. Commit and push changes to the working file (RDF/XML)

Once changes have been made to the resource, commit and push these changes before proceeding to the following steps. This ensures that there is a record of the specific changes that were made to the resource.

## 3. Generate and upload DataCite metadata

**For new resources, first generate a draft DOI in DataCite and insert the DOI as appropriate in the RDF/XML file. See internal documentation for [how to create and draft DOI](https://docs.google.com/document/d/1RYI4dsKXt3oBbPP1UUWQnWbe3WnMvVKzhPBpUwu9knI/edit?usp=drive_link).*

Run [datacite_metadata.py](https://github.com/uwlib-cams/uwlswd/blob/main/py/datacite_metadata.py) to generate XML metadata conforming to the DataCite Metadata Schema for submission when registering the DOI.
This script can process a single RDF file or a directory containing multiple RDF files and folders.

To run the script, you will need:
1. the terminal open in the top-level UWLSWD folder
2. the full directory path to the Saxon HE .jar file
3. the Saxon HE version number
4. The relative directory path to the RDF/XML file(s) you want to generate metadata from

Run the script in the top-level folder to generate the DataCite metadata:

    $ python3 py/datacite_metadata.py

If any elements required by the DataCite schema are missing in the RDF/XML file, the script will print warnings within command line.
If this occurs, update the RDF/XML as necessary, ensuring all 'required value' warnings are accounted for, and run the script again.

The generated DataCite metadata file will be saved in uwlswd/DataCite/ and named for the last segment of the resource DOI. See Naming conventions > [DOI metadata file names](https://github.com/uwlib-cams/uwlswd/wiki/05_naming_conventions#doi-metadata-file-names) for further information.

## 4. Run main.py to serialize data

[main.py](https://github.com/uwlib-cams/uwlswd/blob/main/py/main.py) (located in uwlswd/py) initiates the serialization process. Run main.py locally to produce the Turtle, N-Triple, JSON-LD, and HTML + RDFa serializations of the data.
This script can process a single RDF file or a directory containing multiple RDF files and folders.

[More details about main.py](03_workflow_details#mainpy) are available in Workflow Details.

### Running the script

Run main.py from the UWLSWD top-level folder.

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

1. The full directory path\* to where the Saxon HE .jar file is stored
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
3. The relative directory path\* to the RDF file (or directory containing multiple RDF files) for the script to serialize.
  ```
   Enter the path of the folder or file relative to the working directory.
     The file must have the extenstion ".rdf",
     if entering the path of a folder, each '.rdf' file within the directory will be serialized
     For example: ../uwlswd_vocabs or ../uwlswd_vocabs/linked_data_platforms.rdf
     >
  ```

4. Whether to produce a simple HTML+RDFa file or run `fancify_HTML()` to produce an HTML+RDFa file that visualizes each serialization alongside the RDFa table (see Workflow Details > [fancyhtml.py](03_workflow_details#fancyhtmlpy) for more information)
  ```
   Generate fancier HTML pages? (yes/no) >
  ```

\* *Copying and pasting file paths to the terminal can cause problems when running [main.py](https://github.com/uwlib-cams/uwlswd/blob/main/py/main.py)!*

## 5. Commit and push new or updated serializations

1. Complete final checks:
   1. Ensure `dct:hasFormat` values in the RDF/XML serialization (and thus all the additional serializations) have the correct values and dereference properly.
   2. Ensure that the `<link>` elements in the HTML head have the correct values and dereference properly.  
2. Commit and push the RDF/XML, Turtle, N-Triples, JSON-LD, and HTML+RDFa files to your working GitHub branch.

## 6. Turn on or confirm GitHub pages settings for the repository

Repository settings:
- **Repository visibility must be set to public.**

Repository > GitHub pages settings:
- **GitHub Pages for the repository must be configured to deploy from a branch.**
- **GitHub Pages must be configured to deploy from the main branch `/` (root).**

## 7. If updating a published resource, make and merge a pull request

Make a pull request. The UWLSWD team can use this pull request to review and approve the changes that were made. 

- **Confirm that only commits with the changes you intended are included in your pull request.**
- **Request that UWLSWD team members review your pull request.**

See GitHub docs [Creating a pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request) for additional information about creating a pull request. Ask a UWLSWD repository administrator if you have any questions about creating a pull request.

Once the pull request has been reviewed, merge the pull request, delete your branch on the remote, and delete your local copy of the branch. See GitHub docs [Merging a pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/merging-a-pull-request) for additional information about merging a pull request. Ask a UWLSWD repository administrator if you have any questions about merging a pull request.

If changes have been made to the DataCite metadata, push the updated DataCite metadata file to GitHub prior to registering or updating the DOI in the next step. (For DataCite XML naming and storage guidelines, see [naming conventions](05_naming_conventions).)

## 8. Complete DOI registration or update

Complete the DOI registration and ensure that the DOI dereferences to the correct URL.

If you do not have DataCite access, [submit an issue request to update the DOI](https://github.com/uwlib-cams/uwlswd/issues/new?assignees=gerontakos%2Cbriesenberg07%2Ccspayne&labels=DOI%2FDataCite&projects=&template=datacite-update-issue.yml&title=requesting+DOI+update).
