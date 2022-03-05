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

##### DeleteFile - 删除文件

调用地址 : localhost:5000/SudoIt/FileSystem/DeleteFile?Password=[Password]&Path=[FilePath]

调用方式 : GET

参数 :

| 参数名称 | 作用 | 是否必填 |
| :------------: | :------------: | :------------: |
| Password | 密码 | 是 |
| Path | 文件路径 | 是 |

完整调用路径(示例) : http://localhost:5000/SudoIt/FileSystem/DeleteFile?Password=123456&Path=D:/1.txt

返回值 : Json

返回值示例 : 

`{"status":"Success."}`

##### CopyFile - 复制文件

调用地址 : localhost:5000/SudoIt/FileSystem/MoveFile?Password=[Password]&FromPath=[FromPath]&ToPath=[ToPath]

调用方式 : GET

参数 :

| 参数名称 | 作用 | 是否必填 |
| :------------: | :------------: | :------------: |
| Password | 密码 | 是 |
| FromPath | 起始文件路径 | 是 |
| ToPath | 目标文件路径 | 是 |

完整调用路径(示例) : http://localhost:5000/SudoIt/FileSystem/CopyFile?Password=123456&FromPath=D:/1.txt&ToPath=E:/2.txt

返回值 : Json

返回值示例 : 

`{"status":"Success."}`

##### GetFileInfo - 获取文件信息

调用地址 : localhost:5000/SudoIt/FileSystem/GetFileInfo?Password=[Password]&Path=[FilePath]

调用方式 : GET

参数 :

| 参数名称 | 作用 | 是否必填 |
| :------------: | :------------: | :------------: |
| Password | 密码 | 是 |
| Path | 文件路径 | 是 |

完整调用路径(示例) : http://localhost:5000/SudoIt/FileSystem/GetFileInfo?Password=123456&Path=E:/1.txt

返回值 : Json

返回值示例 : 

`{"CreationTime":"2022-01-16-12:23:43","LastAccess":"2022-01-16-12:23:43","LastWrite":"2022-01-11-22:03:01"}`

##### ReadFile - 获取文件内容(文本)

调用地址 : localhost:5000/SudoIt/FileSystem/ReadFile?Password=[Password]&Path=[FilePath]

调用方式 : GET

参数 :

| 参数名称 | 作用 | 是否必填 |
| :------------: | :------------: | :------------: |
| Password | 密码 | 是 |
| Path | 文件路径 | 是 |

完整调用路径(示例) : http://localhost:5000/SudoIt/FileSystem/GetFileInfo?Password=123456&Path=E:/1.txt

返回值 : 文本

返回值示例 : 

`This is the text of 1.txt.`

##### WriteFile - 写入并覆盖文件(文本)

调用地址 : localhost:5000/SudoIt/FileSystem/WriteFile?Password=[Password]&Path=[FilePath]&Text=[Text]

调用方式 : GET

参数 :

| 参数名称 | 作用 | 是否必填 |
| :------------: | :------------: | :------------: |
| Password | 密码 | 是 |
| Path | 文件路径 | 是 |
| Text | 需写入的内容 | 是 |

完整调用路径(示例) : http://localhost:5000/SudoIt/FileSystem/WriteFile?Password=123456&Path=E:/1.txt&Text=123

返回值 : Json

返回值示例 : 

`{"status":"Success."}`

备注 : 此操作将覆盖文件内原有的所有内容 .

##### WriteToFile - 写入到文件末尾(文本)

调用地址 : localhost:5000/SudoIt/FileSystem/WriteToFile?Password=[Password]&Path=[FilePath]&Text=[Text]

调用方式 : GET

参数 :

| 参数名称 | 作用 | 是否必填 |
| :------------: | :------------: | :------------: |
| Password | 密码 | 是 |
| Path | 文件路径 | 是 |
| Text | 需写入的内容 | 是 |

完整调用路径(示例) : http://localhost:5000/SudoIt/FileSystem/WriteFile?Password=123456&Path=E:/1.txt&Text=123

返回值 : Json

返回值示例 : 

`{"status":"Success."}`

备注 : 若文件原内容为 "1" , 那么如上写入后文件内容为 "1123".

##### DownloadFile - 向客户端传输文件

调用地址 : localhost:5000/SudoIt/FileSystem/DownloadFile?Password=[Password]&Path=[FilePath]&Text=[Text]

调用方式 : GET

参数 :

| 参数名称 | 作用 | 是否必填 |
| :------------: | :------------: | :------------: |
| Password | 密码 | 是 |
| Path | 需传输的文件路径 | 是 |

完整调用路径(示例) : http://localhost:5000/SudoIt/FileSystem/DownloadFile?Password=123456&Path=E:/1.txt&Text=123

返回值 : 文件

返回值示例 : 

浏览器弹出下载 "1.txt" 的文件弹窗.

##### RenameFile - 修改文件名称

调用地址 : localhost:5000/SudoIt/FileSystem/RenameFile?Password=[Password]&Path=[FilePath]&Name=[Name]

调用方式 : GET

参数 :

| 参数名称 | 作用 | 是否必填 |
| :------------: | :------------: | :------------: |
| Password | 密码 | 是 |
| Path | 文件路径 | 是 |
| Name | 重命名后的文件名称 | 是 |

完整调用路径(示例) : http://localhost:5000/SudoIt/FileSystem/RenameFile?Password=123456&Path=E:/1.txt&Name=123.txt

返回值 : Json

返回值示例 : 

`{"status":"Success."}`

##### MkDir - 创建目录

调用地址 : localhost:5000/SudoIt/FileSystem/MkDir?Password=[Password]&Path=[Path]

调用方式 : GET

参数 :

| 参数名称 | 作用 | 是否必填 |
| :------------: | :------------: | :------------: |
| Password | 密码 | 是 |
| Path | 需创建的目录路径 | 是 |

完整调用路径(示例) : http://localhost:5000/SudoIt/FileSystem/MkDir?Password=123456&Path=D:/1/

返回值 : Json

返回值示例 : 

`{"status":"Success."}`

##### MoveDir - 移动目录

调用地址 : localhost:5000/SudoIt/FileSystem/MoveDir?Password=[Password]&FromPath=[FromPath]&ToPath=[ToPath]

调用方式 : GET

参数 :

| 参数名称 | 作用 | 是否必填 |
| :------------: | :------------: | :------------: |
| Password | 密码 | 是 |
| FromPath | 起始目录路径 | 是 |
| ToPath | 目标目录路径 | 是 |

完整调用路径(示例) : http://localhost:5000/SudoIt/FileSystem/MoveDir?Password=123456&FromPath=D:/1/&ToPath=E:/2/

返回值 : Json

返回值示例 : 

`{"status":"Success."}`

##### DeleteDir - 删除目录

调用地址 : localhost:5000/SudoIt/FileSystem/DeleteDir?Password=[Password]&Path=[FilePath]

调用方式 : GET

参数 :

| 参数名称 | 作用 | 是否必填 |
| :------------: | :------------: | :------------: |
| Password | 密码 | 是 |
| Path | 目录路径 | 是 |

完整调用路径(示例) : http://localhost:5000/SudoIt/FileSystem/DeleteDir?Password=123456&Path=D:/1/

返回值 : Json

返回值示例 : 

`{"status":"Success."}`

##### CopyDir - 复制目录

调用地址 : localhost:5000/SudoIt/FileSystem/CopyDir?Password=[Password]&FromPath=[FromPath]&ToPath=[ToPath]

调用方式 : GET

参数 :

| 参数名称 | 作用 | 是否必填 |
| :------------: | :------------: | :------------: |
| Password | 密码 | 是 |
| FromPath | 起始目录路径 | 是 |
| ToPath | 目标目录路径 | 是 |

完整调用路径(示例) : http://localhost:5000/SudoIt/FileSystem/CopyDir?Password=123456&FromPath=D:/1/&ToPath=E:/2/

返回值 : Json

返回值示例 : 

`{"status":"Success."}`

##### GetDirInfo - 获取目录信息

调用地址 : localhost:5000/SudoIt/FileSystem/GetDirInfo?Password=[Password]&Path=[FilePath]

调用方式 : GET

参数 :

| 参数名称 | 作用 | 是否必填 |
| :------------: | :------------: | :------------: |
| Password | 密码 | 是 |
| Path | 目录路径 | 是 |

完整调用路径(示例) : http://localhost:5000/SudoIt/FileSystem/GetDirInfo?Password=123456&Path=E:/1.txt

返回值 : Json

返回值示例 : 

`{"CreationTime":"2022-01-16-12:24:20","Parent":"E:/dir1","LastAccess":"2022-01-19-16:49:20","LastWrite":"2022-01-16-12:24:50","Root":"E:/"}`

##### RenameDir - 修改目录名称

调用地址 : localhost:5000/SudoIt/FileSystem/RenameDir?Password=[Password]&Path=[FilePath]&Name=[Name]

调用方式 : GET

参数 :

| 参数名称 | 作用 | 是否必填 |
| :------------: | :------------: | :------------: |
| Password | 密码 | 是 |
| Path | 文件路径 | 是 |
| Name | 重命名后的目录名称 | 是 |

完整调用路径(示例) : http://localhost:5000/SudoIt/FileSystem/RenameDir?Password=123456&Path=E:/dir1/&Name=dir3

返回值 : Json

返回值示例 : 

`{"status":"Success."}`