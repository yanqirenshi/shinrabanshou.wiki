森羅万象とは Common Lisp On-Memory Objective Graph Database です。  
Common Lisp ネイティブでポータブルかつシンプルな GraphDatabase を目指しています。  
プロジェクトについての(割とどうでも良い)詳細は [[前口上]] を参照してください。

>Contents
>---
> 1. クラス構成
> 2. グラフ操作
> 3. システム：万象([[banshou]]) 
> 4. クラス図  
> 5. 当 Wiki の編集方法

# クラス構成
`G = (V, E)` を表すクラスです。

| name | class   | f | description             |
|------|---------|---|-------------------------|
| 森   | [[shin]]    | V | vertex のスーパークラス |
| 羅   | [[ra]]      | E | edge のスーパークラス   |
| 万象 | [[banshou]] | G | graph のスーパークラス  |

詳細なクラス構成は [[Class Diagram]] を参照してください。

# グラフ操作
グラフ操作の方法は以下表の内容を参照してください。

| Page   | Description                                                                   |
|--------|-------------------------------------------------------------------------------|
| [[Vertex]] |                                                                               |
| [[Edge]]   |                                                                               |
| [[Graph]]  |                                                                               |
| [[Finder]] | [[Query]] で情報を取得します。 [[Traversals]] , [[Graph Algorithms]] もここで実装します。 |

# システム：万象([[banshou]]) 
| Page           | Description            |
|----------------|------------------------|
| [[Index]]          |                        |
| [[Service]]        |                        |
| [[Authenticating]] |                        |
| [[Printer]]        | グラフ情報の印刷機能。 |

# 当 Wiki の編集方法
目下作成中。
- ページのテンプレートは [[Template]] を利用してください。
