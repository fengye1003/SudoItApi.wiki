### 文件系统接口

**注意 : 为了兼容 Linux 等系统 , 文件系统的路径标识将使用 "/" 代替 "\\"**

注意 : 为了开发方便 , 程序会在文件列表最上方添加返回选项 . 

控制器地址 : localhost:5000/SudoIt/FileSystem/

此控制器下有以下接口可供使用 :

##### GetDrives - 获取所有磁盘

调用地址 : localhost:5000/SudoIt/FileSystem/GetDrives?Password=[Password]

调用方式 : GET

参数 :

| 参数名称 | 作用 | 是否必填 |
| :------------: | :------------: | :------------: |
| Password | 密码 | 是 |

完整调用路径(示例) : http://localhost:25565/SudoIt/FileSystem/GetDrives?Password=123456

返回值 : 数组

返回值示例 : 

`[
"C:/",
"D:/",
"E:/"
]`

##### GetList - 获取文件列表

调用地址 : localhost:5000/SudoIt/FileSystem/GetList?Password=[Password]&Path=[Path]&Num=\<PageNum\>&Page=\<Page\>

调用方式 : GET

参数 :

| 参数名称 | 作用 | 是否必填 |
| :------------: | :------------: | :------------: |
| Password | 密码 | 是 |
| Path | 需要查询的路径 | 是 |
| Num | 每页个数 | 否 - 默认不分页 |
| Page | 页码 | 否 |

完整调用路径(示例) : http://localhost:5000/SudoIt/FileSystem/GetList?Password=123456&Path=C:/&Num=3&Page=1

返回值 : Json

返回值示例 : 

`{
"..":"Back",
"bootmgr":"File",
"BOOTNXT":"File",
"DumpStack.log":"File"
}`

##### MkFile - 创建文件

调用地址 : localhost:5000/SudoIt/FileSystem/MkFile?Password=[Password]&Path=[Path]

调用方式 : GET

参数 :

| 参数名称 | 作用 | 是否必填 |
| :------------: | :------------: | :------------: |
| Password | 密码 | 是 |
| Path | 需创建的文件路径 | 是 |

完整调用路径(示例) : http://localhost:5000/SudoIt/FileSystem/MkFile?Password=123456&Path=D:/1.txt

返回值 : Json

返回值示例 : 

`{"status":"Success."}`

##### MoveFile - 移动文件

调用地址 : localhost:5000/SudoIt/FileSystem/MoveFile?Password=[Password]&FromPath=[FromPath]&ToPath=[ToPath]

调用方式 : GET

参数 :

| 参数名称 | 作用 | 是否必填 |
| :------------: | :------------: | :------------: |
| Password | 密码 | 是 |
| FromPath | 起始文件路径 | 是 |
| ToPath | 目标文件路径 | 是 |

完整调用路径(示例) : http://localhost:5000/SudoIt/FileSystem/MoveFile?Password=123456&FromPath=D:/1.txt&ToPath=E:/2.txt

返回值 : Json

返回值示例 : 

`{"status":"Success."}`
