# 可被识别的zip格式
当前版本下，管理器可识别的zip格式如下：
![图片](https://docimg1.docs.qq.com/image/AgAACvFWQfpcgEyp41xHk5sWxyIec9HE.png?w=1419&h=608)
![图片](https://docimg3.docs.qq.com/image/AgAACvFWQfoEfe8QczpG24XISKZge6zd.png?w=651&h=280)
meta-inf.json的数据有：
- "name"：mod名称
- "ver"：mod版本（可选，暂无用处）
- "desc"：mod介绍/说明
- "file_name"：mod对应的.dll文件名称
- "dependencies"：mod的前置mod
### "dependencies"部分样式：
```json
"dependencies": [
      {
        "name": "<前置mod名称>",
        "file": "<前置mod对应的文件>"
      }
]
```
```json
"dependencies": 0
```
### meta-inf.json样例：
```json
{
    "name": "AircraftRouteDisplayMod",
    "desc": "Aircraft Route Display Mod",
    "file_name": "AircraftRouteDisplayMod.dll",
    "dependencies": 0
}
```
```json
{
    "name": "MiniRealisticAirways",
    "desc": "Mini Realistic Airways",
    "file_name": "MiniRealisticAirways.dll",
    "dependencies": [
      {
        "name": "VerticalLevel",
        "file": "VerticalLevel.dll"
      }
    ]
  }
```