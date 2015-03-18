host: http://localhost:7474 

# Transactional Cypher HTTP endpoint
| method | uri                           |
|--------|-------------------------------|
| POST   | /db/data/transaction/commit   |
| POST   | /db/data/transaction          |
| POST   | /db/data/transaction/9        |
| POST   | /db/data/transaction/1        |
| POST   | /db/data/transaction/2        |
| POST   | /db/data/transaction/4/commit |
| DELETE | /db/data/transaction/3        |
| POST   | /db/data/transaction/commit   |
| POST   | /db/data/transaction/8/commit |

# Authenticating
## REST API Authentication and Authorization
| method | uri         |                                   |
|--------|-------------|-----------------------------------|
| GET    | /db/data/   | Missing authorization             |
| GET    | /user/neo4j | Authenticate to access the server |
| POST   | /db/data/   | Incorrect authentication          |
| GET    | /db/data/   | Required password changes         |
|        |             |                                   |

## User status and password changing
| method | uri                  |                             |
|--------|----------------------|-----------------------------|
| GET    | /user/neo4j          | User status                 |
| GET    | /user/neo4j          | User status on first access |
| POST   | /user/neo4j/password | Changing the user password  |

## Access when auth is disabled
| method | uri       |                       |
|--------|-----------|-----------------------|
| GET    | /db/data/ | When auth is disabled |

# Service root
## Get service root
| method | uri       |                  |
|--------|-----------|------------------|
| GET    | /db/data/ | Get service root |

# Streaming
| method | uri       |
|--------|-----------|
| GET    | /db/data/ |
| n      |           |

# Legacy Cypher HTTP endpoint
| method | uri             |
|--------|-----------------|
| POST   | /db/data/cypher |

1. Use parameters
2. Create a node
3. Create a node with multiple properties
4. Create multiple nodes with properties
5. Set all properties on a node using Cypher
6. Send a query
7. Return paths
8. Nested results
9. Retrieve query metadata
10. Errors

# Property values
| method | uri                   |                        |
|--------|-----------------------|------------------------|
| GET    | /db/data/propertykeys | List all property keys |

# Nodes
| method | uri                      |                                            |
|--------|--------------------------|--------------------------------------------|
| POST   | /db/data/node            | Create node                                |
| POST   | /db/data/node            | Create node with properties                |
| GET    | /db/data/node/10075      | Get node                                   |
| GET    | /db/data/node/1007900000 | Get non-existent node                      |
| DELETE | /db/data/node/5          | Delete node                                |
| DELETE | /db/data/node/12         | Nodes with relationships cannot be deleted |

# Relationships
| method | uri                                             |                                                   |
|--------|-------------------------------------------------|---------------------------------------------------|
| GET    | /db/data/relationship/13                        | Get Relationship by ID                            |
| POST   | /db/data/node/1/relationships                   | Create relationship                               |
| POST   | /db/data/node/11/relationships                  | Create a relationship with properties             |
| DELETE | /db/data/relationship/6                         | Delete relationship                               |
| GET    | /db/data/relationship/9/properties              | Get all properties on a relationship              |
| PUT    | /db/data/relationship/14/properties             | Set all properties on a relationship              |
| GET    | /db/data/relationship/10/properties/cost        | Get single property on a relationship             |
| PUT    | /db/data/relationship/8/properties/cost         | Set single property on a relationship             |
| GET    | /db/data/node/328/relationships/all             | Get all relationships                             |
| GET    | /db/data/node/347/relationships/in              | Get incoming relationships                        |
| GET    | /db/data/node/372/relationships/out             | Get outgoing relationships                        |
| GET    | /db/data/node/303/relationships/all/LIKES&HATES | Get typed relationships                           |
| GET    | /db/data/node/361/relationships/all             | Get relationships on a node without relationships |

# Relationship types
| method | uri                         |                        |
|--------|-----------------------------|------------------------|
| GET    | /db/data/relationship/types | Get relationship types |

# Node properties
| method | uri                               |                                     |
|--------|-----------------------------------|-------------------------------------|
| PUT    | /db/data/node/392/properties/foo  | Set property on node                |
| PUT    | /db/data/node/390/properties      | Update node properties              |
| GET    | /db/data/node/449/properties      | Get properties for node             |
| GET    | /db/data/node/448/properties/foo  | Get property for node               |
| POST   | /db/data/node                     | Property values can not be null     |
| POST   | /db/data/node/                    | Property values can not be nested   |
| DELETE | /db/data/node/379/properties      | Delete all properties from node     |
| DELETE | /db/data/node/378/properties/name | Delete a named property from a node |

# Relationship properties
| method | uri                                             |                                                    |
|--------|-------------------------------------------------|----------------------------------------------------|
| PUT    | /db/data/relationship/60/properties             | Update relationship properties                     |
| DELETE | /db/data/relationship/4/properties              | Remove properties from a relationship              |
| DELETE | /db/data/relationship/7/properties/cost         | Remove property from a relationship                |
| DELETE | /db/data/relationship/5/properties/non-existent | Remove non-existent property from a relationship   |
| DELETE | /db/data/relationship/1234/properties           | Remove properties from a non-existing relationship |
| DELETE | /db/data/relationship/1234/properties/cost      | Remove property from a non-existing relationship   |

# Node labels
| method | uri                                                   |                                     |
|--------|-------------------------------------------------------|-------------------------------------|
| POST   | /db/data/node/10129/labels                            | Adding a label to a node            |
| POST   | /db/data/node/10140/labels                            | Adding multiple labels to a node    |
| POST   | /db/data/node/10147/labels                            | Adding a label with an invalid name |
| PUT    | /db/data/node/10130/labels                            | Replacing labels on a node          |
| DELETE | /db/data/node/10131/labels/Person                     | Removing a label from a node        |
| GET    | /db/data/node/10136/labels                            | Listing labels for a node           |
| GET    | /db/data/label/Actor/nodes                            | Get all nodes with a label          |
| GET    | /db/data/label/Person/nodes?name=%22Clint+Eastwood%22 | Get nodes by label and property     |
| GET    | /db/data/labels                                       | List all labels                     |

# Node degree
| method | uri                                     |                                                 |
|--------|-----------------------------------------|-------------------------------------------------|
| GET    | /db/data/node/46/degree/all             | Get the degree of a node                        |
| GET    | /db/data/node/49/degree/out             | Get the degree of a node by direction           |
| GET    | /db/data/node/43/degree/out/KNOWS&LIKES | Get the degree of a node by direction and types |

# Indexing
| method | uri                                  |                          |
|--------|--------------------------------------|--------------------------|
| POST   | /db/data/schema/index/person         | Create index             |
| GET    | /db/data/schema/index/user           | List indexes for a label |
| DELETE | /db/data/schema/index/SomeLabel/name | Drop index               |

# Constraints
| method | uri                                                  |                                            |
|--------|------------------------------------------------------|--------------------------------------------|
| POST   | /db/data/schema/constraint/Person/uniqueness/        | Create uniqueness constraint               |
| GET    | /db/data/schema/constraint/User/uniqueness/name      | Get a specific uniqueness constraint       |
| GET    | /db/data/schema/constraint/User/uniqueness/          | Get all uniqueness constraints for a label |
| GET    | /db/data/schema/constraint/User                      | Get all constraints for a label            |
| GET    | /db/data/schema/constraint                           | Get all constraints                        |
| DELETE | /db/data/schema/constraint/SomeLabel/uniqueness/name | Drop constraint                            |
|        |                                                      |                                            |

# Traversals
| method | uri                                                                    |                                                 |
|--------|------------------------------------------------------------------------|-------------------------------------------------|
| POST   | /db/data/node/440/traverse/node                                        | Traversal using a return filter                 |
| POST   | /db/data/node/434/traverse/relationship                                | Return relationships from a traversal           |
| POST   | /db/data/node/424/traverse/path                                        | Return paths from a traversal                   |
| POST   | /db/data/node/428/traverse/node                                        | Traversal returning nodes below a certain depth |
| POST   | /db/data/node/297/paged/traverse/node                                  | Creating a paged traverser                      |
| GET    | /db/data/node/330/paged/traverse/node/266ba8038cd14f97ae13bbaa3c81315a | Paging through the results of a paged traverser |
| POST   | /db/data/node/33/paged/traverse/node?pageSize=1                        | Paged traverser page size                       |
| POST   | /db/data/node/807/paged/traverse/node?leaseTime=10                     | Paged traverser timeout                         |

# Graph Algorithms
| method | uri                     |                                                                  |
|--------|-------------------------|------------------------------------------------------------------|
| POST   | /db/data/node/246/paths | Find all shortest paths                                          |
| POST   | /db/data/node/239/path  | Find one of the shortest paths                                   |
| POST   | /db/data/node/252/path  | Execute a Dijkstra algorithm and get a single path               |
| POST   | /db/data/node/258/path  | Execute a Dijkstra algorithm with equal weights on relationships |
| POST   | /db/data/node/232/paths | Execute a Dijkstra algorithm and get multiple paths              |

# Batch operations
| method | uri            |
|--------|----------------|
| POST   | /db/data/batch |

1. Execute multiple operations in batch
2. Refer to items created earlier in the same batch job
3. Execute multiple operations in batch streaming

# Legacy indexing
| method | uri                                                                      |                                                                   |
|--------|--------------------------------------------------------------------------|-------------------------------------------------------------------|
| POST   | /db/data/index/node/                                                     | Create node index                                                 |
| POST   | /db/data/index/node/                                                     | Create node index with configuration                              |
| DELETE | /db/data/index/node/kvnode                                               | Delete node index                                                 |
| GET    | /db/data/index/node/                                                     | List node indexes                                                 |
| POST   | /db/data/index/node/favorites                                            | Add node to index                                                 |
| DELETE | /db/data/index/node/kvnode/271                                           | Remove all entries with a given node from an index                |
| DELETE | /db/data/index/node/kvnode/kvkey2/274                                    | Remove all entries with a given node and key from an index        |
| DELETE | /db/data/index/node/kvnode/kvkey1/value1/267                             | Remove all entries with a given node, key and value from an index |
| GET    | /db/data/index/node/favorites/key/the%2520value                          | Find node by exact match                                          |
| GET    | /db/data/index/node/bobTheIndex?query=Name:Build~0.1%20AND%20Gender:Male | Find node by query                                                |

# Unique Indexing
| method | uri                                                           |                                                                  |
|--------|---------------------------------------------------------------|------------------------------------------------------------------|
| POST   | /db/data/index/node/people?uniqueness=get_or_create           | Get or create unique node (create)                               |
| POST   | /db/data/index/node/people?uniqueness=get_or_create           | Get or create unique node (existing)                             |
| POST   | /db/data/index/node/people?uniqueness=create_or_fail          | Create a unique node or return fail (create)                     |
| POST   | /db/data/index/node/people?uniqueness=create_or_fail          | Create a unique node or return fail (fail)                       |
| POST   | /db/data/index/node/favorites?uniqueness=create_or_fail       | Add an existing node to unique index (not indexed)               |
| POST   | /db/data/index/node/favorites?uniqueness=create_or_fail       | Add an existing node to unique index (already indexed)           |
| POST   | /db/data/index/relationship/MyIndex/?uniqueness=get_or_create | Get or create unique relationship (create)                       |
| POST   | /db/data/index/relationship/rels?uniqueness=get_or_create     | Get or create unique relationship (existing)                     |
| POST   | /db/data/index/relationship/rels?uniqueness=create_or_fail    | Create a unique relationship or return fail (create)             |
| POST   | /db/data/index/relationship/rels?uniqueness=create_or_fail    | Create a unique relationship or return fail (fail)               |
| POST   | /db/data/index/relationship/rels?uniqueness=create_or_fail    | Add an existing relationship to a unique index (not indexed)     |
| POST   | /db/data/index/relationship/rels?uniqueness=create_or_fail    | Add an existing relationship to a unique index (already indexed) |

# Legacy Automatic Indexes
| method | uri                                    |                                                  |
|--------|----------------------------------------|--------------------------------------------------|
| GET    | /db/data/index/auto/node/name/I        | Find node by exact match from an automatic index |
| GET    | /db/data/index/auto/node/?query=name:I | Find node by query from an automatic index       |

# Configurable Legacy Automatic Indexing
| method | uri                                             |                                                            |
|--------|-------------------------------------------------|------------------------------------------------------------|
| POST   | /db/data/index/node/                            | Create an auto index for nodes with specific configuration |
| GET    | /db/data/index/auto/node/status                 | Get current status for autoindexing on nodes               |
| PUT    | /db/data/index/auto/node/status                 | Enable node autoindexing                                   |
| GET    | /db/data/index/auto/node/properties             | Lookup list of properties being autoindexed                |
| POST   | /db/data/index/auto/node/properties             | Add a property for autoindexing on nodes                   |
| DELETE | /db/data/index/auto/node/properties/myProperty1 | Remove a property for autoindexing on nodes                |

# WADL Support
