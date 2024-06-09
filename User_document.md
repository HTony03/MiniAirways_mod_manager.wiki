# 使用者文档
当前版本可使用的管理器指令有：
- addmod
- delmod
- enablemod
- disablemod
- showmods
- refresh_db
- refresh_mod_file_stat
- loadfromdisc
- help
- exit
#### addmod
添加一个mod

使用时，会要求输入下载的zip路径。

___**请保证zip是按照管理器可读样式（see developer's document）**___

（由于当前版本尚未统一zip格式，请再三确认是否符合格式）

如果未安装前置mod，则会提示：需要安装前置mod：<mod名称>

如果安装了前置mod，但未启用，则会自动启用前置mod

（这里可能会有bug）
#### delmod
删除一个mod

使用时，会要求输入mod的索引（见showmods）

请在确认删除的mod名后输入“Confirm”

如果本mod是其他mod的前置则会提示无法删除
#### enablemod
启用一个mod

使用时，会要求输入mod的索引（见showmods）

如果本mod的前置未被启用则会提示：前置mod未启用：<mod名称>

如果本mod的前置不在数据库中则会提示：前置mod不在数据库中：<mod名称>

如确认前置mod安装了但不在数据库中，请使用“loadfromdisc”命令。
#### disablemod
禁用一个mod

使用时，会要求输入mod的索引（见showmods）

如果本mod是其他mod的前置且那个mod处在启用状态是则会提示：本mod是其他mod的前置：<mod名称>

禁用的mod的拓展名为：.dll.disabled
#### showmods
展示所有的mod列表

展示的数据有：
- mod名称
- mod索引
- mod介绍
- mod的前置
- mod的禁/启用状态
#### refresh_db
手动刷新（并重新排序）数据库

在遇到bug时请使用本指令
#### refresh_mod_file_stat
从磁盘中刷新mod状态

如果数据库中mod不存在，则自动删除相关数据
#### loadfromdisc
从磁盘中加载mod
当mod不在数据库中则会自动添加
#### help
展示所有指令的用法
#### exit
退出并保存数据库