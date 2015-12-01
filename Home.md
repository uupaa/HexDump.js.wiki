HexDump.js は Array や TypedArray をコンソールに HexDump するライブラリです。パターンにマッチする値に CSS スタイルを適用できます。

```js
    var src8 = _makeRndomValue(60).map(function(v) { return v & 0xff });

    HexDump(new Uint8Array(src8), {
        title: "testHexDump_dumpStyle",
        rule: {
            values1: { style: "color:red",  values: [0xEA, 0xE6, 0xAA, 0xB0] },
            values2: { style: "color:blue", values: [0x5E, 0x46, 0x43, 0x2C] },
            range1:  { style: "color:green", begin: 8, end: 10 },
            range2:  { style: "background-color:yellow", begin: 20 },
            // 23byte 以降に 0x50, 0x51, 0x52 があったら blue にする
            valuesWithRange0x50: { bold: true, style: "color:blue", begin: 23, values: [0x50] },
            valuesWithRange0x51: { bold: true, style: "color:blue", begin: 23, values: [0x51] },
            valuesWithRange0x52: { bold: true, style: "color:blue", begin: 23, values: [0x52] },
        }
    });
```

```
▼ testHexDump_dumpStyle: 60 bytes
┃
┃[1] values1
┃[2] values2
┃[3] range1
┃[4] range2
┃[5] valuesWithRange0x50
┃[6] valuesWithRange0x51
┃[7] valuesWithRange0x52

ADDR    0  1  2  3  4  5  6  7  8  9  A  B  C  D  E  F
------ -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- ---- ASCII ----- --- RULE ----
000000 ea e6 aa b0 5e 46 43 2c 58 69 d4 25 f0 e9 74 d5 ....^FC,Xi.%..t. 
000010 34 16 4c 86 a8 0c ac a8 9f 99 5d e0 1a 93 65 88 4.L.......]...e. 
000020 4a 3a 57 8b 50 6c 1b 37 76 8c 72 55 b3 ce f3 50 J:W.Pl.7v.rU...P 
000030 74 51 b2 b9 b9 76 c4 94 29 52 16 a8             tQ...v..)R..
```

![](https://gyazo.com/2aa47292362e6be01c30f6d85a30e687.png)