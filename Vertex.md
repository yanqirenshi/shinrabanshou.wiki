>Contents
>---
>1. Vertex  
>   1.1. Create vertex  
>   1.2. Create vertex with properties  
>   1.3. Get vertex  
>   1.4. Get non-existent vertex  
>   1.5. Delete vertex  
>   1.6. Vertexs with relationships cannot be deleted  
>2. Vertex properties  
>   2.1. Set property on vertex  
>   2.2. Update vertex properties  
>   2.3. Get properties for vertex  
>   2.4. Get property for vertex  
>   2.5. Property values can not be null  
>   2.6. Property values can not be nested  
>   2.7. Delete all properties from vertex  
>   2.8. Delete a named property from a vertex  
>3. Dictionary  

# Vertex
## Create vertex
## Create vertex with properties
## Get vertex
## Get non-existent vertex
## Delete vertex
## Vertexs with relationships cannot be deleted
# Vertex properties
## Set property on vertex
## Update vertex properties
## Get properties for vertex
## Get property for vertex
## Property values can not be null
## Property values can not be nested
## Delete all properties from vertex
## Delete a named property from a vertex
# Dictionary
| 内容         | non exec-tran  | with exec-tran |
|--------------|----------------|----------------|
| ノードの作成 | tx-make-node   | make-node      |
| ノードの削除 | tx-delete-node | delete-node    |