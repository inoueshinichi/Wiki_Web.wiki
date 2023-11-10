# JSONの基本

## 参考
+ RapidJson https://rapidjson.org


## RapidJson ライブラリ
```
std::ifstream file(name);
std::stringstream fileStream;
filestream << file.rdbuf(); // バイナリでファイル内全てを読み込む
std::string contents = fileStream.str();
rapidjson::StringStream jsonStr(contents.c_str());
rapidjson::Document doc;
doc.ParseStream(jsonStr);

// e.g
doc.IsObject();
int val = doc["version"].GetInt();
std::string str = doc["shader"].GetString();
const rapidjson::Value &texture = doc["texture"];
textures.IsArray();
textures.Size(); // rapidjson::SizeType (uint32)
doc["specularPower"].GetDougle();
const rapidjson::Value &indice = doc["indice"];
indice[0].GetUint(); // uint32
```
