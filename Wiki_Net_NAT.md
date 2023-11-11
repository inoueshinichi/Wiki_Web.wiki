# NAT(ルーター)のマッピング方式
+ 外部ホストの{Address}:{Port}とNATの外向け{Address}:{Port}のマッピング方式

| タイプ | 略式 | 名称 | 日本語 | アドレスとポートの関係 |
| :-- | :-- | :-- | :-- | :-- |
| A | EIM | Endpoint Independent Mapping | エンドポイント非依存マッピング | X1':x1'=X2':x2' {Y1}も{Y2}も同じ(アドレス,ポート)に向かう. |
| B | ADM | Address Dependent Mapping | アドレス依存マッピング | x1'=x2', X1'!=X2' {Y1}も{Y2}も同じPortに向かう.アドレスは異なる. |
| C | APDM | Address and Port Dependent Mapping | アドレス&ポート依存マッピング | X1':x1'!=X2':x2' {Y1},{Y2}ごとにNATが異なる(アドレス,ポート)の組を設定する. | 

```
  
  {Y1}                  {Y2}
     | Y1:y1       Y2:y2 |
     --------|   |--------
     X1':x1' |___| X2':x2'   Internet or WAN
  -----------|NAT|---------------------------
             -----           Internal or LAN
        X1:x1 | | X2:x2
           {X1} {X2}
```