>Contents
>---
>1. Vertex  
>   1.1. クラス / 述語  
>   1.2. 作成  				       
>   1.3. 取得  				       
>   1.4. Get non-existent vertex  		       
>   1.5. 削除  
>   1.6. プロパティの設定  	       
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
## クラス / 述語
|        | operetor | description |
|--------|----------|-------------|
| クラス | [[vertex]]   |             |
| 述語   | [[vertexp]]  |             |

## 作成
[[tx-make-vertex]],[[make-vertex]] を利用して [[vertex]] を作成します。

## 取得
[[v]] を利用して [[vertex]] を取得します。

optional で query を指定することにより特定の [[vertex]] を取得することができます。

## Get non-existent vertex
[[existp]] で [[vertex]] が存在するかを確認できます。(って必要か？これ)

## vertexの削除
[[tx-delete-vertex]] , [[delete-vertex]] を利用して [[vertex]] を削除することが出来ます。

現時点(2015-3-21) では [[edge]] を持つ [[vertex]] は削除することは出来ません。  
今後、関係を持つ [[edge]] も併せて削除するような機能を実装予定です。※[issue/39](https://github.com/yanqirenshi/shinrabanshou/issues/39)

## プロパティの設定
執筆中。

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
| generic function | [[v]]                               |
