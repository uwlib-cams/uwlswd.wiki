# Versioning University of Washington Libraries Semantic Web Data (UWLSWD)

UWLSWD top-level resources such as instances of skos:ConceptScheme and void:Dataset are assigned version numbers using the [schema:version](https://schema.org/version) property.

Version numbers are assigned based on the SchemaVer ‘schema versioning notion’ developed at [Snowplow](https://snowplow.io/). Additional information about SchemaVer versioning is available online:

**[SchemaVer](https://docs.snowplow.io/docs/pipeline-components-and-applications/iglu/common-architecture/schemaver/)**  
**[Introducing SchemaVer for semantic versioning of schemas](https://snowplow.io/blog/introducing-schemaver-for-semantic-versioning-of-schemas/)**  

## Assigning and interpreting UWLSWD version numbers

*The following is adapted from the [SchemaVer](https://docs.snowplow.io/docs/pipeline-components-and-applications/iglu/common-architecture/schemaver/) page.*

UWLSWD version numbers start at 1-0-0 and are assigned as follows:

**MODEL-REVISION-ADDITION**
- **MODEL** when we make a breaking change which will prevent interaction with any historical data
- **REVISION** when we introduce a change which may prevent interaction with some historical data
- **ADDITION** when we make a change that is compatible with all historical data
