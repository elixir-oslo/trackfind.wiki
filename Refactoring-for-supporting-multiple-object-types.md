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

# Objects
1. An object contains the JSON content.
2. The database id of an object is not used for search purposes. Rather, one searches using identifiers potentially defined within the JSON content.
3. When a new version is created (by crawling or mapping), new objects are created, even if they are direct copies of previous objects. 

> # Idea for object table redundancy optimization
> 1. Define an additional table "tf_object_storage", with columns (sha256, json_content). 
> 2. The "sha256" column is a SHA256 hash of the json_content and is the primary key (thus unique within the table). SHA256 collisions is extremely improbable. [SHA256 hashes can be made by postgres](https://stackoverflow.com/questions/13683533/hash-a-column-in-postgres-using-sha-256)
> 3. The "json_content" columns should be of type "jsonb" in order to handle textually different, but logically equal, json contents as equal. See [this StackExchange question](https://stackoverflow.com/questions/53148719/how-to-use-unique-constraint-for-json-type-in-postgresql)
> 4. Instead of the tf_objects table storing the JSON content, it has the foreign key of the object in the "tf_object_storage" table. 
> 5. Whenever a new object is created, one tries to add it to the "tf_object_storage" table, and if it fails, one instead uses the sha256 of the existing object as the foreign key in the "tf_objects" table.
> 6. One could potentially add an extra bigint "id" column to use as the primary key in the "tf_objects_storage" table. The "sha256" columnt should then have an additional "unique" constraint. However the space saved by using an integer is probably not worth the extra complication (24 bytes instead of 272 for each object).
> 7. Since queries are done on a materialized view of the latest version of the data in a hub, the extra join between the two tables should have no performance penalty.

# Object-types
1. We have a table for object-types.
2. There are "standard" (defined by the schema) object-types and "raw" object-types (defined by the hub).
3. Raw object-types are added by the crawler. Standard object types are added in a yet-to-be defined process connected to the mapping process.

# References
1. We have a table for references.
2. References table contains 4 columns: "from object-type", "from attribute", "to object-type", "to attribute".
3. References are either manually defined (for connecting raw object-types), or defined by the standard JSON schema (for standard object-types)

# Process of mapping
1. We use the same table for raw data and standard data. All object-types objects are there.
2. We generate a list of sets of all connected object-types (based upon the `tf_references` table). Users select one of those clusters to be used as an input to the script. 
3. Mappings are (for now) the same as before: static or dynamic.
> 4. Perhaps change name into modification?
> 5. In order to easy support copying unaltered objects from a previous version (e.g. crawled version) to a modified version (standardized), one should perhaps define it as a separate modification that the user needs to apply manually, similarly to a mapping or dynamic script. Perhaps curation can later be modelled in the same way?]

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

> # Playground
> 1. It would be nice to have a "playground mode" where admins can experiment on metadata (references, mappings, so on) without affecting search results for the users before they commit changes.