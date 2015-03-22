**Class SHIN**

## Class Precedence List
upanihad:pool

## Slots
現在、スロットはありません。

そのうちなにか追加するかもしれまえん。

## Description
>万象 ([Weblio](http://www.weblio.jp/content/%E6%A3%AE))
>---
>ばん しょう －しやう
>（天地・宇宙に存在する）さまざまの形。あらゆる事物。 「森羅（しんら）－」

[[Graph]] のスーパークラスです。

### Root Object の概要
システムが管理する Root Object の一覧です。

| root object     | type            | description                              |
|-----------------|-----------------|------------------------------------------|
| ID-COUNTER      | Number          | Object の IDカウンタ。  |
| @vertex-classes | List            | Vertex のクラスリスト。                  |
| @edge-classes   | List            | Edge のクラスリスト。                    |
| @lock-indexes   | List            | 削除不可のインデックスのリスト。 |
| USER-ROOT       | List            | ユーザーのリスト                         |
| USER-ID-INDEX   | HASH-TABLE(EQL) | ユーザーIDのインデックス                 |


Vertex([[shin]]), Edge([[ra]]) の Root Object は以下のようになります。

| root object           | type               | description |
|-----------------------|--------------------|-------------|
| {@SHIN}-ROOT          | List               |             |
| {@SHIN}-ID-INDEX      | HASH-TABLE(EQL)    |             |
| {@RA}-ROOT            | List               |             |
| {@RA}-ID-INDEX        | HASH-TABLE(EQL)    |             |
| {@RA}-FROM-ID-INDEX   | HASH-TABLE(EQUALP) |             |
| {@RA}-TO-ID-INDEX     | HASH-TABLE(EQUALP) |             |
| {@RA}-EDGE-TYPE-INDEX | HASH-TABLE(EQUALP) |             |

## Examples
None.

## See Also
[[shin]] , [[ra]]  
[[make-banshou]]


## Notes
None.
