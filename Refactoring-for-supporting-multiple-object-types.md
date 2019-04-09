## Apr 9, 2019
### Present: Dmytro, Sveinung

# Crawling
1. When we crawl data, we store it as is, potentially multiple object-types (e.g. "dataset" and "sample" in IHEC). Object-types should be distinguished ("raw" vs. "standard") using some indicator (maybe boolean flag). 

# Versioning
1. We will use one-number version instead of three-numbers. 
2. There should be separate versions table with some metadata about versions (e.g. user, date, etc.).
3. We tag a version with a type of operation (crawling, mapping, curation, etc.).

# Object-types
1. We have a table for object-types.
2. There are "standard" (defined by the schema) object-types and "dynamic" object-types (defined by the hub).

# References
1. We have a table for references.
2. References table contains 4 columns: "from object-type", "from attribute", "to object-type", "to attribute".
3. _Should we version references?_

# Process of mapping
1. We use the same table for raw data and standard data. All object-types are there.
2. We use table per hub.
3. 
