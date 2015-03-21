>Contents
>---
>1. Vertex  
>   1.1. クラス  
>   1.2. 述語  
>   1.3. vertexの作成  
>   1.4. vertexの作成とプロパティの設定  
>   1.5. vertexの取得  
>   1.6. Get non-existent vertex  
>   1.7. Delete vertex  
>   1.8. Vertexs with relationships cannot be deleted  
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
## クラス
[[vertex]]

## 述語
[[vertexp]]

## vertexの作成
[[tx-make-vertex]],[[make-vertex]]

## vertexの作成とプロパティの設定

## vertexの取得
[[v]]

[[V]](g) = {v1, v2, v3}

```lisp
(defun [[v]] (g &keyword query)
```

## Get non-existent vertex
[[existp]]

## vertexの削除
[[tx-delete-vertex]] , [[delete-vertex]] 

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
| type             | symbol                          |
|------------------|---------------------------------|
| generic function | [[vertexp]]                         |
| generic function | [[existp]]                          |
| generic function | [[tx-make-vertex]], [[make-vertex]]     |
| generic function | [[tx-delete-vertex]], [[delete-vertex]] |
