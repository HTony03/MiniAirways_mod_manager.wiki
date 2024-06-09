# 可被识别的zip格式
当前版本下，管理器可识别的zip格式如下：
![zip样式](https://github.com/HTony03/MiniAirways_mod_manager/assets/80151962/71be9703-964c-41bc-93f8-aefb35cf5f17)
![meta-inf.json中的数据](https://docs.qq.com/aio/DYW9Gd1l5VXpMTWJO?p=q89h7SHWLqZL4631nYFlt1&client_hint=0#06t1IIKIJXuzJ3V7pgyEm5)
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