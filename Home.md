Common Lisp On-Memory Objective Graph Database.

Common Lisp ネイティブでポータブルかつシンプルな GraphDatabase を目指しています。

プロジェクト名は [キルラキル](http://www.kill-la-kill.jp/) に強く影響を受けています。

詳細な情報は各ページを参照してください。

| Page       | Description            |
|------------|------------------------ |
| [[前口上]]     | 細かい事をとうとうと。 |
| [[shinra]]     |                        |
| [[banshou]]    |                        |
| [[Edge]]       |                        |
| [[Index]]      |                        |
| [[Finder]]     |                        |
| [[Traversals]] |                        |
| [[Service]]    |                        |
| [[Query]]      |                        |
| [[Printer]]    |                        |


# オペレータ ※Old(整理中)
## ノード/エッジの作成/削除
| 内容                                     | non exec-tran  | with exec-tran |
|------------------------------------------|----------------|----------------|
| エッジの作成                             | tx-make-edge   | make-edge      |
| エッジの削除                             | tx-delete-edge | @dev           |
| エッジの開始or終点のノードを変更します。 | tx-change-node | @dev           |
| エッジのエッジタイプを変更します。       | tx-change-type | @dev           |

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
