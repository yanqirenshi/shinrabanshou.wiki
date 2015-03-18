>Contents
>---
>1. Edges  
>   1.1. Get edge by ID  
>   1.2. Create edge  
>   1.3. Create a edge with properties  
>   1.4. Delete edge  
>   1.5. Get all properties on a edge  
>   1.6. Set all properties on a edge  
>   1.7. Get single property on a edge  
>   1.8. Set single property on a edge  
>   1.9. Get all edges  
>   1.10. Get incoming edges  
>   1.11. Get outgoing edges  
>   1.12. Get typed edges  
>   1.13. Get edges on a node without edges  
>2. Edge properties  
>   2.1. Update edge properties  
>   2.2. Remove properties from a edge  
>   2.3. Remove property from a edge  
>   2.4. Remove non-existent property from a edge  
>   2.5. Remove properties from a non-existing edge  
>   2.6. Remove property from a non-existing edge  
>3. Dictionary

# Edges
## Get edge by ID
## Create edge
## Create a edge with properties
## Delete edge
## Get all properties on a edge
## Set all properties on a edge
## Get single property on a edge
## Set single property on a edge
## Get all edges
## Get incoming edges
## Get outgoing edges
## Get typed edges
## Get edges on a node without edges

# Edge properties
## Update edge properties
## Remove properties from a edge
## Remove property from a edge
## Remove non-existent property from a edge
## Remove properties from a non-existing edge
## Remove property from a non-existing edge

# Dictionary
| 内容                                     | non exec-tran  | with exec-tran |
|------------------------------------------|----------------|----------------|
| エッジの作成                             | tx-make-edge   | make-edge      |
| エッジの削除                             | tx-delete-edge | @dev           |
| エッジの開始or終点のノードを変更します。 | tx-change-node | @dev           |
| エッジのエッジタイプを変更します。       | tx-change-type | @dev           |

| operator       | description                              |
|----------------|------------------------------------------|
| get-from-node  | エッジの開始ノードを返します。           |
| get-to-node    | エッジの終点ノードを返します。           |
