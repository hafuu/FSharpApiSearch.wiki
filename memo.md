# CompilerServiceで取得できないシグネチャが存在する
[例えばこの辺り](https://github.com/Microsoft/visualfsharp/blob/master/src/fsharp/FSharp.Core/prim-types.fs#L5181)

int等の最適化があるが、実際にCompilerServiceで取得できるのは
```fsharp
when ^T : ^T = ((^T or ^U): (static member (+) : ^T * ^U -> ^V) (x,y))
```
のみ。しかも、`System.Int32`構造体には`(+)`演算子が定義されていない。このあたりはハードコードで定義しないとダメかも。