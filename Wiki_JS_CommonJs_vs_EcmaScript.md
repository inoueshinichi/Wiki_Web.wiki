# CommonJSとEcmaScriptの差異

## 参考
+
+

## CommonJSのExport
+ 1または2を使用する. 併用不可.
1. `exports.{your_object} = {your_object}`
2. `exports.module = { ... }`

## EcmaScriptのExport
+ 1または2を使用する. 併用可能.
1. `export {your_object}`
2. `default export {your_object}`


## ES Moduleにおいて`__dirname`,`__filename`を利用する方法
```
// ES module js
import path from 'node:path';
import { fileURLToPath } from 'node:url';

const __filename = fileURLToPath(import.meta.url);
const __dirname = path.dirname(__filename);
```