HexDump.js は Array や TypedArray をコンソールに HexDump するライブラリです。パターンにマッチする値に CSS スタイルを適用できます。

```js
HexDump([66, 68, 70, 72, 74]);

> ADDR    0  1  2  3  4  5  6  7  8  9  A  B  C  D  E  F
> ------ -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
> 000000 42 44 46 48 4a                                  BDFHJ
```

![](https://gyazo.com/bb97426e67b0ec3a73fd1781220070cc.png)