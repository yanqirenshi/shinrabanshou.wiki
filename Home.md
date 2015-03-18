# 神衣万象(shinrabanshou)

Common Lisp On-Memory Objective Graph Database.

Common Lisp ネイティブでポータブルかつシンプルな GraphDatabase を目指しています。

>Contents
>---
>1. [[前口上]]
>2. [[Vertex]]  
>3. [[Edge]]  
>4. [[Index]]  
>5. [[Finder]]  
>6. [[Traversals]]  
>7. [[Service]]  
>8. [[Query]]  
>9. [[Printer]]  


# オペレータ ※Old(整理中)
## ノード/エッジの作成/削除
| 内容                                     | non exec-tran  | with exec-tran |
|------------------------------------------|----------------|----------------|
| ノードの作成                             | tx-make-node   | make-node      |
| ノードの削除                             | tx-delete-node | delete-node    |
| エッジの作成                             | tx-make-edge   | make-edge      |
| エッジの削除                             | tx-delete-edge | @dev           |
| エッジの開始or終点のノードを変更します。 | tx-change-node | @dev           |
| エッジのエッジタイプを変更します。       | tx-change-type | @dev           |

## 述語
| 対象                 | ノード | エッジ |
|----------------------|--------|--------|
| オブジェクトの型確認 | nodep  | edgep  |
| pool上での存在確認   | existp | 同左   |

## エッジ
| operator       | description                              |
|----------------|------------------------------------------|
| get-from-node  | エッジの開始ノードを返します。           |
| get-to-node    | エッジの終点ノードを返します。           |

## インデックス(全面実装中)
| operator      | arg                                 |
|---------------|-------------------------------------|
| create-index  | banshou user class-symbol slot-list |
| remove-index  | banshou user class-symbol index     |
| rebuild-index | banshou user class-symbol index     |
