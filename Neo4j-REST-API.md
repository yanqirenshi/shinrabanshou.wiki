host: http://localhost:7474 

http://neo4j.com/docs/milestone/rest-api.html

>Contents  
- [_] Transactional Cypher HTTP endpoint  
- [w] Authenticating  
- [_] Service root  
- [_] Streaming  
- [_] Legacy Cypher HTTP endpoint  
- [_] Property values  
- [s] Nodes  
- [s] Relationships  
- [s] Relationship types  
- [s] Node properties  
- [s] Relationship properties  
- [_] Node labels  
- [_] Node degree  
- [w] Indexing  
- [_] Constraints  
- [_] Traversals  
- [_] Graph Algorithms  
- [_] Batch operations  
- [w] Legacy indexing  
- [w] Unique Indexing  
- [_] Legacy Automatic Indexes  
- [_] Configurable Legacy Automatic Indexing  
- [_] WADL Support  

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
|                                   | method | uri         |
|-----------------------------------|--------|-------------|
| Missing authorization             | GET    | /db/data/   |
| Authenticate to access the server | GET    | /user/neo4j |
| Incorrect authentication          | POST   | /db/data/   |
| Required password changes         | GET    | /db/data/   |


## User status and password changing
|                             | method | uri                  |
|-----------------------------|--------|----------------------|
| User status                 | GET    | /user/neo4j          |
| User status on first access | GET    | /user/neo4j          |
| Changing the user password  | POST   | /user/neo4j/password |

## Access when auth is disabled
|                       | method | uri       |
|-----------------------|--------|-----------|
| When auth is disabled | GET    | /db/data/ |

# Service root
## Get service root
|                  | method | uri       |
|------------------|--------|-----------|
| Get service root | GET    | /db/data/ |

# Streaming
| method | uri       |
|--------|-----------|
| GET    | /db/data/ |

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
|                        | method | uri                   |
|------------------------|--------|-----------------------|
| List all property keys | GET    | /db/data/propertykeys |

# Nodes
|                                            | method | uri                      |
|--------------------------------------------|--------|--------------------------|
| Create node                                | POST   | /db/data/node            |
| Create node with properties                | POST   | /db/data/node            |
| Get node                                   | GET    | /db/data/node/10075      |
| Get non-existent node                      | GET    | /db/data/node/1007900000 |
| Delete node                                | DELETE | /db/data/node/5          |
| Nodes with relationships cannot be deleted | DELETE | /db/data/node/12         |

# Relationships
|                                                   | method | uri                                             |
|---------------------------------------------------|--------|-------------------------------------------------|
| Get Relationship by ID                            | GET    | /db/data/relationship/13                        |
| Create relationship                               | POST   | /db/data/node/1/relationships                   |
| Create a relationship with properties             | POST   | /db/data/node/11/relationships                  |
| Delete relationship                               | DELETE | /db/data/relationship/6                         |
| Get all properties on a relationship              | GET    | /db/data/relationship/9/properties              |
| Set all properties on a relationship              | PUT    | /db/data/relationship/14/properties             |
| Get single property on a relationship             | GET    | /db/data/relationship/10/properties/cost        |
| Set single property on a relationship             | PUT    | /db/data/relationship/8/properties/cost         |
| Get all relationships                             | GET    | /db/data/node/328/relationships/all             |
| Get incoming relationships                        | GET    | /db/data/node/347/relationships/in              |
| Get outgoing relationships                        | GET    | /db/data/node/372/relationships/out             |
| Get typed relationships                           | GET    | /db/data/node/303/relationships/all/LIKES&HATES |
| Get relationships on a node without relationships | GET    | /db/data/node/361/relationships/all             |

# Relationship types
|                        | method | uri                         |
|------------------------|--------|-----------------------------|
| Get relationship types | GET    | /db/data/relationship/types |

# Node properties
|                                     | method | uri                               |
|-------------------------------------|--------|-----------------------------------|
| Set property on node                | PUT    | /db/data/node/392/properties/foo  |
| Update node properties              | PUT    | /db/data/node/390/properties      |
| Get properties for node             | GET    | /db/data/node/449/properties      |
| Get property for node               | GET    | /db/data/node/448/properties/foo  |
| Property values can not be null     | POST   | /db/data/node                     |
| Property values can not be nested   | POST   | /db/data/node/                    |
| Delete all properties from node     | DELETE | /db/data/node/379/properties      |
| Delete a named property from a node | DELETE | /db/data/node/378/properties/name |

# Relationship properties
|                                                    | method | uri                                             |
|----------------------------------------------------|--------|-------------------------------------------------|
| Update relationship properties                     | PUT    | /db/data/relationship/60/properties             |
| Remove properties from a relationship              | DELETE | /db/data/relationship/4/properties              |
| Remove property from a relationship                | DELETE | /db/data/relationship/7/properties/cost         |
| Remove non-existent property from a relationship   | DELETE | /db/data/relationship/5/properties/non-existent |
| Remove properties from a non-existing relationship | DELETE | /db/data/relationship/1234/properties           |
| Remove property from a non-existing relationship   | DELETE | /db/data/relationship/1234/properties/cost      |

# Node labels
|                                     | method | uri                                                   |
|-------------------------------------|--------|-------------------------------------------------------|
| Adding a label to a node            | POST   | /db/data/node/10129/labels                            |
| Adding multiple labels to a node    | POST   | /db/data/node/10140/labels                            |
| Adding a label with an invalid name | POST   | /db/data/node/10147/labels                            |
| Replacing labels on a node          | PUT    | /db/data/node/10130/labels                            |
| Removing a label from a node        | DELETE | /db/data/node/10131/labels/Person                     |
| Listing labels for a node           | GET    | /db/data/node/10136/labels                            |
| Get all nodes with a label          | GET    | /db/data/label/Actor/nodes                            |
| Get nodes by label and property     | GET    | /db/data/label/Person/nodes?name=%22Clint+Eastwood%22 |
| List all labels                     | GET    | /db/data/labels                                       |

# Node degree
|                                                 | method | uri                                     |
|-------------------------------------------------|--------|-----------------------------------------|
| Get the degree of a node                        | GET    | /db/data/node/46/degree/all             |
| Get the degree of a node by direction           | GET    | /db/data/node/49/degree/out             |
| Get the degree of a node by direction and types | GET    | /db/data/node/43/degree/out/KNOWS&LIKES |

# Indexing
|                          | method | uri                                  |
|--------------------------|--------|--------------------------------------|
| Create index             | POST   | /db/data/schema/index/person         |
| List indexes for a label | GET    | /db/data/schema/index/user           |
| Drop index               | DELETE | /db/data/schema/index/SomeLabel/name |

# Constraints
|                                            | method | uri                                                  |
|--------------------------------------------|--------|------------------------------------------------------|
| Create uniqueness constraint               | POST   | /db/data/schema/constraint/Person/uniqueness/        |
| Get a specific uniqueness constraint       | GET    | /db/data/schema/constraint/User/uniqueness/name      |
| Get all uniqueness constraints for a label | GET    | /db/data/schema/constraint/User/uniqueness/          |
| Get all constraints for a label            | GET    | /db/data/schema/constraint/User                      |
| Get all constraints                        | GET    | /db/data/schema/constraint                           |
| Drop constraint                            | DELETE | /db/data/schema/constraint/SomeLabel/uniqueness/name |

# Traversals
|                                                 | method | uri                                                                    |
|-------------------------------------------------|--------|------------------------------------------------------------------------|
| Traversal using a return filter                 | POST   | /db/data/node/440/traverse/node                                        |
| Return relationships from a traversal           | POST   | /db/data/node/434/traverse/relationship                                |
| Return paths from a traversal                   | POST   | /db/data/node/424/traverse/path                                        |
| Traversal returning nodes below a certain depth | POST   | /db/data/node/428/traverse/node                                        |
| Creating a paged traverser                      | POST   | /db/data/node/297/paged/traverse/node                                  |
| Paging through the results of a paged traverser | GET    | /db/data/node/330/paged/traverse/node/266ba8038cd14f97ae13bbaa3c81315a |
| Paged traverser page size                       | POST   | /db/data/node/33/paged/traverse/node?pageSize=1                        |
| Paged traverser timeout                         | POST   | /db/data/node/807/paged/traverse/node?leaseTime=10                     |

# Graph Algorithms
|                                                                  | method | uri                     |
|------------------------------------------------------------------|--------|-------------------------|
| Find all shortest paths                                          | POST   | /db/data/node/246/paths |
| Find one of the shortest paths                                   | POST   | /db/data/node/239/path  |
| Execute a Dijkstra algorithm and get a single path               | POST   | /db/data/node/252/path  |
| Execute a Dijkstra algorithm with equal weights on relationships | POST   | /db/data/node/258/path  |
| Execute a Dijkstra algorithm and get multiple paths              | POST   | /db/data/node/232/paths |

# Batch operations
| method | uri            |
|--------|----------------|
| POST   | /db/data/batch |

1. Execute multiple operations in batch
2. Refer to items created earlier in the same batch job
3. Execute multiple operations in batch streaming

# Legacy indexing
|                                                                   | method | uri                                                                      |
|-------------------------------------------------------------------|--------|--------------------------------------------------------------------------|
| Create node index                                                 | POST   | /db/data/index/node/                                                     |
| Create node index with configuration                              | POST   | /db/data/index/node/                                                     |
| Delete node index                                                 | DELETE | /db/data/index/node/kvnode                                               |
| List node indexes                                                 | GET    | /db/data/index/node/                                                     |
| Add node to index                                                 | POST   | /db/data/index/node/favorites                                            |
| Remove all entries with a given node from an index                | DELETE | /db/data/index/node/kvnode/271                                           |
| Remove all entries with a given node and key from an index        | DELETE | /db/data/index/node/kvnode/kvkey2/274                                    |
| Remove all entries with a given node, key and value from an index | DELETE | /db/data/index/node/kvnode/kvkey1/value1/267                             |
| Find node by exact match                                          | GET    | /db/data/index/node/favorites/key/the%2520value                          |
| Find node by query                                                | GET    | /db/data/index/node/bobTheIndex?query=Name:Build~0.1%20AND%20Gender:Male |

# Unique Indexing
|                                                                  | method | uri                                                           |
|------------------------------------------------------------------|--------|---------------------------------------------------------------|
| Get or create unique node (create)                               | POST   | /db/data/index/node/people?uniqueness=get_or_create           |
| Get or create unique node (existing)                             | POST   | /db/data/index/node/people?uniqueness=get_or_create           |
| Create a unique node or return fail (create)                     | POST   | /db/data/index/node/people?uniqueness=create_or_fail          |
| Create a unique node or return fail (fail)                       | POST   | /db/data/index/node/people?uniqueness=create_or_fail          |
| Add an existing node to unique index (not indexed)               | POST   | /db/data/index/node/favorites?uniqueness=create_or_fail       |
| Add an existing node to unique index (already indexed)           | POST   | /db/data/index/node/favorites?uniqueness=create_or_fail       |
| Get or create unique relationship (create)                       | POST   | /db/data/index/relationship/MyIndex/?uniqueness=get_or_create |
| Get or create unique relationship (existing)                     | POST   | /db/data/index/relationship/rels?uniqueness=get_or_create     |
| Create a unique relationship or return fail (create)             | POST   | /db/data/index/relationship/rels?uniqueness=create_or_fail    |
| Create a unique relationship or return fail (fail)               | POST   | /db/data/index/relationship/rels?uniqueness=create_or_fail    |
| Add an existing relationship to a unique index (not indexed)     | POST   | /db/data/index/relationship/rels?uniqueness=create_or_fail    |
| Add an existing relationship to a unique index (already indexed) | POST   | /db/data/index/relationship/rels?uniqueness=create_or_fail    |

# Legacy Automatic Indexes
|                                                  | method | uri                                    |
|--------------------------------------------------|--------|----------------------------------------|
| Find node by exact match from an automatic index | GET    | /db/data/index/auto/node/name/I        |
| Find node by query from an automatic index       | GET    | /db/data/index/auto/node/?query=name:I |

# Configurable Legacy Automatic Indexing
|                                                            | method | uri                                             |
|------------------------------------------------------------|--------|-------------------------------------------------|
| Create an auto index for nodes with specific configuration | POST   | /db/data/index/node/                            |
| Get current status for autoindexing on nodes               | GET    | /db/data/index/auto/node/status                 |
| Enable node autoindexing                                   | PUT    | /db/data/index/auto/node/status                 |
| Lookup list of properties being autoindexed                | GET    | /db/data/index/auto/node/properties             |
| Add a property for autoindexing on nodes                   | POST   | /db/data/index/auto/node/properties             |
| Remove a property for autoindexing on nodes                | DELETE | /db/data/index/auto/node/properties/myProperty1 |

# WADL Support

