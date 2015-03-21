**Generic Function [[tx-make-vertex]]**

## Syntax
[[tx-make-vertex]] _**greph vertex-class-symbol**_ &optional _**slots-and-values**_

## Method Signatures
[[tx-make-vertex]] _**(greph [[banshou]]) (vertex-class-symbol [symbol](http://www.lispworks.com/documentation/HyperSpec/Body/t_symbol.htm))**_ &optional _**slots-and-values**_

## Arguments and Values
| arg                 | value                                                                             |
|---------------------|----------------------------------------------------------------------------------- |
| greph               | [[banshou]] instance                                                                  |
| vertex-class-symbol | [symbol](http://www.lispworks.com/documentation/HyperSpec/Body/t_symbol.htm)      |
| slots-and-values    | [plist](http://www.lispworks.com/documentation/HyperSpec/Body/26_glo_p.htm#plist) |


## Description
vertex-class-symbol のインスタンスを生成します。

このオペレータはトランザクションログを出力しません。  
トランザクションログを出力したい場合は [[make-vertex]] を利用してください。

## Examples
None.

## Affected By
None.

## Exceptional Situations
None.

## See Also
[[vertex]] , [[make-vertex]] , [[Vertex Operator]]

## Notes
None.
