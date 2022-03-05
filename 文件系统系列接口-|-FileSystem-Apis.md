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



### File system interface

**Note: For compatibility with systems such as Linux, the path identifier of the file system will be "/" instead of "\\"**.

Note: For development convenience, the program will add a return option at the top of the file list. 

Controller address : localhost:5000/SudoIt/FileSystem/

The following interfaces are available under this controller :

##### GetDrives - Get all disks

Called from : localhost:5000/SudoIt/FileSystem/GetDrives?Password=[Password]

Call method : GET

Parameters :

| Parameter Name | Function | Required or not |
| :------------: | :------------: | :------------: |
| Password | Password | Yes|

Full call path (example): http://localhost:25565/SudoIt/FileSystem/GetDrives?Password=123456

Return Value : Array

Return value example : 

`[
"C:/",
"D:/",
"E:/"
]`

##### GetList - Get a list of files

Called from : localhost:5000/SudoIt/FileSystem/GetList?Password=[Password]&Path=[Path]&Num=\<PageNum\>&Page=\<Page\>

Call method : GET

Parameters :

| Parameter Name | Function | Required or not |
| :------------: | :------------: | :------------: |
| Password | Password | Yes|
| Path | Path to be queried | Yes |
| Num | Number of items per page | No - no paging by default |
| Page | page | no |

Full call path (example) : http://localhost:5000/SudoIt/FileSystem/GetList?Password=123456&Path=C:/&Num=3&Page=1

Return Value : Json

Return Value Example : 

`{
"..." : "Back",
"bootmgr": "File",
"BOOTNXT": "File",
"DumpStack.log": "File"
}`

##### MkFile - create file

Called from : localhost:5000/SudoIt/FileSystem/MkFile?Password=[Password]&Path=[Path]

Call method : GET

Parameters :

| Parameter Name | Function | Required or not |
| :------------: | :------------: | :------------: |
| Password | Password | Yes|
| Path | Path of the file to be created | Yes|

Full call path (example) : http://localhost:5000/SudoIt/FileSystem/MkFile?Password=123456&Path=D:/1.txt

Return Value : Json

Return value example : 

`{"status": "Success."}`

##### MoveFile - Move a file

Called from : localhost:5000/SudoIt/FileSystem/MoveFile?Password=[Password]&FromPath=[FromPath]&ToPath=[ToPath]

Call method : GET

Parameters :

| Parameter Name | Function | Required or not |
| :------------: | :------------: | :------------: |
| Password | Password | Yes|
| FromPath | From file path | Yes |
| ToPath | Destination file path | Yes|

Full call path (example) : http://localhost:5000/SudoIt/FileSystem/MoveFile?Password=123456&FromPath=D:/1.txt&ToPath=E:/2.txt

Return Value : Json

Return value example : 

`{"status": "Success."}`

##### DeleteFile - Delete a file

Called from : localhost:5000/SudoIt/FileSystem/DeleteFile?Password=[Password]&Path=[FilePath]

Call method : GET

Parameters :

| Parameter Name | Function | Required or not |
| :------------: | :------------: | :------------: |
| Password |  Password | Yes|
| Path | file path | yes |

Full call path (example) : http://localhost:5000/SudoIt/FileSystem/DeleteFile?Password=123456&Path=D:/1.txt

Return Value : Json

Return value example : 

`{"status": "Success."}`

##### CopyFile - Copy a file

Called from : localhost:5000/SudoIt/FileSystem/MoveFile?Password=[Password]&FromPath=[FromPath]&ToPath=[ToPath]

Call method : GET

Parameters :

| Parameter Name | Function | Required or not |
| :------------: | :------------: | :------------: |
| Password | Password | Yes|
| FromPath | From file path | Yes |
| ToPath | Destination file path | Yes|

Full call path (example) : http://localhost:5000/SudoIt/FileSystem/CopyFile?Password=123456&FromPath=D:/1.txt&ToPath=E:/2.txt

Return Value : Json

Return value example : 

`{"status": "Success."}`

##### GetFileInfo - Get file information

Called from : localhost:5000/SudoIt/FileSystem/GetFileInfo?Password=[Password]&Path=[FilePath]

Call method : GET

Parameters :

| Parameter Name | Function | Required or not |
| :------------: | :------------: | :------------: |
| Password | Yes | Password | Yes|
| Path | file path | yes |

Full call path (example) : http://localhost:5000/SudoIt/FileSystem/GetFileInfo?Password=123456&Path=E:/1.txt

Return Value : Json

Return value example : 

`{"CreationTime": "2022-01-16-12:23:43",`"LastAccess": "2022-01-16-12:23:43",`"LastWrite": "2022-01-11-22:03:01"}`

##### ReadFile - Get the contents of a file (text)

Called from : localhost:5000/SudoIt/FileSystem/ReadFile?Password=[Password]&Path=[FilePath]

Call method : GET

Parameters :

| Parameter Name | Function | Required or not
| :------------: | :------------: | :------------: |
| Password |  Password | Yes|
| Path | file path | yes |

Full call path (example) : http://localhost:5000/SudoIt/FileSystem/GetFileInfo?Password=123456&Path=E:/1.txt

Return Value : Text

Return value example : 

`This is the text of 1.txt.`

##### WriteFile - Writes and overwrites a file (text)

Call address : localhost:5000/SudoIt/FileSystem/WriteFile?Password=[Password]&Path=[FilePath]&Text=[Text]

Call method : GET

Parameters :

| Parameter Name | Function | Required or not |
| :------------: | :------------: | :------------: |
| Password | Password | Yes|
| Path | file path | yes |
| Text | Content to be written | Yes |

Full call path (example) : http://localhost:5000/SudoIt/FileSystem/WriteFile?Password=123456&Path=E:/1.txt&Text=123

Return Value : Json

Return value example : 

`{"status": "Success."}`

Remarks : This operation will overwrite all the contents of the file .

##### WriteToFile - Write to the end of the file (text)

Call address : localhost:5000/SudoIt/FileSystem/WriteToFile?Password=[Password]&Path=[FilePath]&Text=[Text]

Call method : GET

Parameters :

| Parameter Name | Function | Required or not |
| :------------: | :------------: | :------------: |
| Password |  Password | Yes |
| Path | file path | yes |
| Text | Content to be written | Yes |

Full call path (example) : http://localhost:5000/SudoIt/FileSystem/WriteFile?Password=123456&Path=E:/1.txt&Text=123

Return Value : Json

Return value example : 

`{"status": "Success."}`

Remarks : If the original content of the file is "1", then the content of the file will be "1123" after writing as above.

##### DownloadFile - Transfer a file to the client

Call address : localhost:5000/SudoIt/FileSystem/DownloadFile?Password=[Password]&Path=[FilePath]&Text=[Text]

Call method : GET

Parameters :

| Parameter Name | Function | Required or not |
| :------------: | :------------: | :------------: |
| Password | Password|Yes|
| Path | Path of the file to be transferred | Yes|

Full call path (example) : http://localhost:5000/SudoIt/FileSystem/DownloadFile?Password=123456&Path=E:/1.txt&Text=123

Return Value : File

Return Value Example : 

Browser popup for downloading the "1.txt" file.

##### RenameFile - Modify the file name

Called from : localhost:5000/SudoIt/FileSystem/RenameFile?Password=[Password]&Path=[FilePath]&Name=[Name]

Call method : GET

Parameters :

| Parameter Name | Function | Required or not |
| :------------: | :------------: | :------------: |
| Password |  Password | Yes|
| Path | file path | yes |
| Name | Renamed file name | Yes|

Full call path (example) : http://localhost:5000/SudoIt/FileSystem/RenameFile?Password=123456&Path=E:/1.txt&Name=123.txt

Return Value : Json

Return value example : 

`{"status": "Success."}`

##### MkDir - Create a directory

Called from : localhost:5000/SudoIt/FileSystem/MkDir?Password=[Password]&Path=[Path]

Call method : GET

Parameters :

| Parameter Name | Function | Required or not
| :------------: | :------------: | :------------: |
| Password | Password | Yes |
| Path | Path of the directory to be created | Yes |

Full call path (example) : http://localhost:5000/SudoIt/FileSystem/MkDir?Password=123456&Path=D:/1/

Return Value : Json

Return value example : 

`{"status": "Success."}`

##### MoveDir - Move directory

Called from : localhost:5000/SudoIt/FileSystem/MoveDir?Password=[Password]&FromPath=[FromPath]&ToPath=[ToPath]

Call method : GET

Parameters :

| Parameter Name | Function | Required or not |
| :------------: | :------------: | :------------: |
| Password | Password | Yes|
| FromPath | From directory path | Yes |
| ToPath | Destination path | Yes|

Full call path (example) : http://localhost:5000/SudoIt/FileSystem/MoveDir?Password=123456&FromPath=D:/1/&ToPath=E:/2/

Return Value : Json

Return value example : 

`{"status": "Success."}`

##### DeleteDir - Deletes a directory

Called from : localhost:5000/SudoIt/FileSystem/DeleteDir?Password=[Password]&Path=[FilePath]

Call method : GET

Parameters :

| Parameter Name | Function | Required or not |
| :------------: | :------------: | :------------: |
| Password | Password | Yes|
| Path | directory path | yes |

Full call path (example) : http://localhost:5000/SudoIt/FileSystem/DeleteDir?Password=123456&Path=D:/1/

Return Value : Json

Return value example : 

`{"status": "Success."}`

##### CopyDir - Copy directory

Called from : localhost:5000/SudoIt/FileSystem/CopyDir?Password=[Password]&FromPath=[FromPath]&ToPath=[ToPath]

Call method : GET

Parameters :

| Parameter Name | Function | Required or not |
| :------------: | :------------: | :------------: |
| Password | Password | Yes|
| FromPath | From directory path | Yes |
| ToPath | Destination path | Yes|

Full call path (example) : http://localhost:5000/SudoIt/FileSystem/CopyDir?Password=123456&FromPath=D:/1/&ToPath=E:/2/

Return Value : Json

Return value example : 

`{"status": "Success."}`

##### GetDirInfo - Get directory information

Called from : localhost:5000/SudoIt/FileSystem/GetDirInfo?Password=[Password]&Path=[FilePath]

Call method : GET

Parameters :

| Parameter Name | Function | Required or not |
| :------------: | :------------: | :------------: |
| Password |  Password | Yes|
| Path | directory path | yes |

Full call path (example) : http://localhost:5000/SudoIt/FileSystem/GetDirInfo?Password=123456&Path=E:/1.txt

Return Value : Json

Return value example : 

`{"CreationTime": "2022-01-16-12:24:20", "Parent": "E:/dir1", "LastAccess": "2022-01-19-16:49:20", "LastWrite": "2022-01-16-12:24:50"," Root": "E:/"}`

##### RenameDir - Change directory name

Called from : localhost:5000/SudoIt/FileSystem/RenameDir?Password=[Password]&Path=[FilePath]&Name=[Name]

Call method : GET

Parameters :

| Parameter Name | Function | Required or not |
| :------------: | :------------: | :------------: |
| Password |  Password | Yes|
| Path | file path | yes |
| Name | Name of the renamed directory | Yes|

Full call path (example) : http://localhost:5000/SudoIt/FileSystem/RenameDir?Password=123456&Path=E:/dir1/&Name=dir3

Return Value : Json

Return value example : 

`{"status": "Success."}`

Translated with www.DeepL.com/Translator (free version)