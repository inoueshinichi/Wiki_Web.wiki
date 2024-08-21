# Typescriptの基本

## 参考
+ 
+ 

## プロパティ
+ ?オプショナルを付加することで, プロパティなしでも動く
```
function printName(obj: { firstName: string, lastName?: string }) {
  ....
}

printName({ firstName: 'tiny' })
```

## 関数型
+ `(引数名: 型) => 戻り値`
```
function genBirdsInfo(name: string): string[] {
  return name.split(',')
}

function singBirds(birdsInfo: (x: string) => string[]) : string {
  return birdsInfo('hato,kiji')[0] + 'piyo piyo' // 'hato piyo piyo
}
```

