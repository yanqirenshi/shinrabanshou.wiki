>Contents
>---
> 1. Indexing  
>    1.1. Create index  
>    1.1. List indexes for a label  
>    1.1. Drop index  
> 2.Legacy indexing  
>    2.1. Create node index  
>    2.1. Create node index with configuration  
>    2.1. Delete node index  
>    2.1. List node indexes  
>    2.1. Add node to index  
>    2.1. Remove all entries with a given node from an index  
>    2.1. Remove all entries with a given node and key from an index  
>    2.1. Remove all entries with a given node, key and value from an index  
>    2.1. Find node by exact match  
>    2.1. Find node by query  
> 3. Unique Indexing  
>    3.1. Get or create unique node (create)  
>    3.1. Get or create unique node (existing)  
>    3.1. Create a unique node or return fail (create)  
>    3.1. Create a unique node or return fail (fail)  
>    3.1. Add an existing node to unique index (not indexed)  
>    3.1. Add an existing node to unique index (already indexed)  
>    3.1. Get or create unique relationship (create)  
>    3.1. Get or create unique relationship (existing)  
>    3.1. Create a unique relationship or return fail (create)  
>    3.1. Create a unique relationship or return fail (fail)  
>    3.1. Add an existing relationship to a unique index (not indexed)  
>    3.1. Add an existing relationship to a unique index (already indexed)  
> 4. Legacy Automatic Indexes  
>    4.1. Find node by exact match from an automatic index  
>    4.1. Find node by query from an automatic index  
> 5. Configurable Legacy Automatic Indexing  
>    5.1. Create an auto index for nodes with specific configuration  
>    5.1. Get current status for autoindexing on nodes  
>    5.1. Enable node autoindexing  
>    5.1. Lookup list of properties being autoindexed  
>    5.1. Add a property for autoindexing on nodes  
>    5.1. Remove a property for autoindexing on nodes  
> a. Dictionary

# Indexing
## Create index
## List indexes for a label
## Drop index
# Legacy indexing
## Create node index
## Create node index with configuration
## Delete node index
## List node indexes
## Add node to index
## Remove all entries with a given node from an index
## Remove all entries with a given node and key from an index
## Remove all entries with a given node, key and value from an index
## Find node by exact match
## Find node by query
# Unique Indexing
## Get or create unique node (create)
## Get or create unique node (existing)
## Create a unique node or return fail (create)
## Create a unique node or return fail (fail)
## Add an existing node to unique index (not indexed)
## Add an existing node to unique index (already indexed)
## Get or create unique relationship (create)
## Get or create unique relationship (existing)
## Create a unique relationship or return fail (create)
## Create a unique relationship or return fail (fail)
## Add an existing relationship to a unique index (not indexed)
## Add an existing relationship to a unique index (already indexed)
# Legacy Automatic Indexes
## Find node by exact match from an automatic index
## Find node by query from an automatic index
# Configurable Legacy Automatic Indexing
## Create an auto index for nodes with specific configuration
## Get current status for autoindexing on nodes
## Enable node autoindexing
## Lookup list of properties being autoindexed
## Add a property for autoindexing on nodes
## Remove a property for autoindexing on nodes
# Dictionary
## インデックス(全面実装中)
| operator      | arg                                 |
|---------------|-------------------------------------|
| create-index  | banshou user class-symbol slot-list |
| remove-index  | banshou user class-symbol index     |
| rebuild-index | banshou user class-symbol index     |
