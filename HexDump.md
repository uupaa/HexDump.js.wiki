## Namespace

Spec exists into the WebModule namespace.
see: [publish to global](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global)


## HexDump

HexDump(**source**:TypedArray|Array, **options**:Object = null):void は **source** を console.log に ダンプします。

- **source** の型(1byte, 2byte, 4byte)によって、ダンプ幅も変化します
- **source** が Array の場合は 1byte の数値としてダンプします
- **source** が 1byte型(Unit8Array)の場合は、右側に ASCII コードダンプと適用した STYLE の一覧も表示します

以下のオプションを指定できます

| options                               |                   |
|---------------------------------------|-------------------|
| **options.title**:String = ""             | タイトルの指定  |
| **options.begin**:UINT32 = 0              | ダンプ範囲の先頭を指定  |
| **options.end**:UINT32 = source.length    | ダンプ範囲の末尾を指定  |
| **options.style**:Object = null           | スタイル適用対象の指定   |


## TypedArray and Array

**source** には、Uin32Array, Uint16Array, Uint8Array と 数値要素からなる Array を指定できます。

```js
HexDump( new Uint32Array([12354, 12356, 12358, 12360, 12362]) );

> ADDR          0        1        2        3
> ------ -------- -------- -------- --------
> 000000 00003042 00003044 00003046 00003048
> 000004 0000304a
```

```js
HexDump( new Uint16Array([12354, 12356, 12358, 12360, 12362]) );

> ADDR      0    1    2    3    4    5    6    7
> ------ ---- ---- ---- ---- ---- ---- ---- ----
> 000000 3042 3044 3046 3048 304a
```

```js
HexDump( new Uint8Array([66, 68, 70, 72, 74]) );

> ADDR    0  1  2  3  4  5  6  7  8  9  A  B  C  D  E  F
> ------ -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
> 000000 42 44 46 48 4a                                  BDFHJ
```

```js
HexDump( [66, 68, 70, 72, 74] );

> ADDR    0  1  2  3  4  5  6  7  8  9  A  B  C  D  E  F
> ------ -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
> 000000 42 44 46 48 4a                                  BDFHJ
```

## Range

options.begin と options.end でダンプする範囲を指定できます。

```js
var source = new Uint8Array( mp4boxBinary );
var begin = 0x00;
var end   = 0x20;

HexDump(source, { begin: begin, end: end });

> ADDR    0  1  2  3  4  5  6  7  8  9  A  B  C  D  E  F
> ------ -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
> 000000 00 00 00 20 66 74 79 70 69 73 6f 6d 00 00 02 00 ･･･ ftypisom････
> 000010 69 73 6f 6d 69 73 6f 32 61 76 63 31 6d 70 34 31 isomiso2avc1mp41
```

## Style

**options.style** に Object を指定すると、**values** と一致する連続した数値や **begin** 〜 **end** で指定した区間にスタイルを適用できます。  
**values** と **begin**, **end** は混在指定が可能です。

```js
var source = new Uint8Array( mp4boxBinary );

HexDump(source, {
    style: {
        values1: { css: "color:red",  values: [0xEA, 0xE6, 0xAA, 0xB0] },
        values2: { css: "color:blue", values: [0x5E, 0x46, 0x43, 0x2C] },
        range1:  { css: "color:green", begin: 8, end: 10 },
        range2:  { css: "color:pink", begin: 20 },
        // 23byte 以降に 0x50, 0x51, 0x52 があったら blue にする
        valuesWithRange0x50: { css: "color:blue", begin: 23, values: [0x50] },
        valuesWithRange0x51: { css: "color:blue", begin: 23, values: [0x51] },
        valuesWithRange0x52: { css: "color:blue", begin: 23, values: [0x52] },
    }
});
```

![](https://gyazo.com/bb97426e67b0ec3a73fd1781220070cc.png)

