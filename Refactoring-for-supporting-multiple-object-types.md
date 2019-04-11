## Apr 3 + 9-11, 2019
### Present: Dmytro, Sveinung

![](https://habrastorage.org/webt/4t/gd/bm/4tgdbmsm-jtxeyzpbihzwa3hzdc.png)

# Crawling
1. When we crawl data, we store it as is, potentially multiple object-types (e.g. "dataset" and "sample" in IHEC). Object-types should be distinguished ("raw" vs. "standard") using some indicator (maybe boolean flag). 

# Versioning
1. We will for now use one-number version instead of three-numbers.
2. The version in the database table should be a string, so that we easily can change into for instance a two-number version scheme, e.g. "crawl.modification". Sveinung finds this more intuitive.
3. There should be separate versions table with some metadata about versions (e.g. user, date, etc.).
4. We tag a version with a type of operation (crawling, mapping, curation, etc.).

# Object-types
1. We have a table for object-types.
2. There are "standard" (defined by the schema) object-types and "dynamic" object-types (defined by the hub).

# References
1. We have a table for references.
2. References table contains 4 columns: "from object-type", "from attribute", "to object-type", "to attribute".
3. _Should we version references?_

# Process of mapping
1. We use the same table for raw data and standard data. All object-types objects are there.
2. We generate a list of sets of all connected object-types (based upon the `tf_references` table). Users select one of those clusters to be used as an input to the script. 

# Versioning of metadata (references, mappings, etc.)
1. Metadata will be also versioned. Versions live in the same table (`tf_versions`). 
2. Every time we change a state of data, we copy the metadata and mark it with a new state's version.
3. If we change metadata, we don't change the version within one state.

# TrackFind object-type
1. Contains some TrackFind-related metadata, e.g. version, references, etc.
2. The version is not injected to objects anymore. 

# Search
1. The search will be also based on selecting a cluster (default cluster is a cluster with tracks if any).
2. The result of the search is an array of `SearchResult` objects that will contain a map of object-types to objects.

# Playground
_1. It would be nice to have a "playground mode" where admins can experiment on metadata (references, mappings, so on) without affecting search results for the users before they commit changes._