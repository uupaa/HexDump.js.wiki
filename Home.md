HexDump.js は Array や TypedArray をコンソールに HexDump するライブラリです。パターンにマッチする値に CSS スタイルを適用できます。

```js
HexDump([66, 68, 70, 72, 74]);

> ADDR    0  1  2  3  4  5  6  7  8  9  A  B  C  D  E  F
> ------ -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
> 000000 42 44 46 48 4a                                  BDFHJ
```

![](https://gyazo.com/327e87a299f3f74e03270bb9410858a9.png)