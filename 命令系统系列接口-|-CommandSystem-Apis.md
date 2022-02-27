### 命令系列接口

控制器地址 : localhost:5000/SudoIt/Command/

此控制器下有以下接口可供使用 :

##### ExecuteCommand - 执行命令 , 返回结果

调用地址 : localhost:5000/SudoIt/Command/ExecuteCommand?Command=[CommandText]&Password=[Password]

调用方式 : GET

参数 :

| 参数名称 | 作用 | 是否必填 |
| :------------: | :------------: | :------------: |
| Password   | 密码 | 是 |
| Command | CMD命令文本 | 是 |

完整调用路径(示例) : localhost:5000/SudoIt/Command/ExecuteCommand?Command=Help&Password=123456

返回值示例 : 

`

Microsoft Windows

(c) Microsoft Corporation。保留所有权利。

C:\Users\Administrator\source\repos\SudoItApi\SudoItApi>1.exe&exit

`

注意事项 : 为防止命令系统出现错误 , 程序会自动在命令末尾添加 "&exit" .

##### SafeExecute - 安全执行命令 , 不接收结果

调用地址 : localhost:5000/SudoIt/Command/SafeExecute?Command=[CommandText]&Password=[Password]

调用方式 : GET

参数 :

| 参数名称 | 作用 | 是否必填 |
| :------------: | :------------: | :------------: |
| Password   | 密码 | 是 |
| Command | CMD命令文本 | 是 |

完整调用路径(示例) : localhost:5000/SudoIt/Command/ExecuteCommand?Command=Help&Password=123456

返回值示例 : 

`{"status":"OK","msg":"Done."}`

注意事项 : 为防止命令系统出现错误 , 程序会自动在命令末尾添加 "&exit" .

说明 : 使用 SafeExecute 可以避免由于命令执行时间太长或递归导致的服务端不响应 . 

##### PostApi - POST接口模式

调用地址 : localhost:5000/SudoIt/Command/PostApi

调用方式 : POST

参数 :

| 参数名称 | 作用 | 是否必填 |
| :------------: | :------------: | :------------: |
| Password   | 密码 | 是 |
| Command | CMD命令文本 | 是 |
| WaitForExit | 是否等待返回值 | 是 |

头部 : `Content-Type:Text/Json` (必需)

示例传入Json : `{"Password":"123456","Command":"Help","WaitForExit":"False"}`

完整调用路径(示例) : localhost:5000/SudoIt/Command/PostApi

返回值示例 : 

`{"status":"OK","msg":"Done."}`

注意事项 : 为防止命令系统出现错误 , 程序会自动在命令末尾添加 "&exit" .

### Command Series Interface

Controller address : localhost:5000/SudoIt/Command/

The following interfaces are available under this controller :

##### ExecuteCommand

Call address : localhost:5000/SudoIt/Command/ExecuteCommand?Command=[CommandText]&Password=[Password]

Call method : GET

Parameters :

| Parameter Name | Function | Required or not |
| :------------: | :------------: | :------------: |
| Password | Password | Yes |
| Command | CMD command text | Yes |

Full call path (example) : localhost:5000/SudoIt/Command/ExecuteCommand?Command=Help&Password=123456

Return value example : 

`

Microsoft Windows

(c) Microsoft Corporation. all rights reserved.

C:\Users\Administrator\source\repos\SudoItApi\SudoItApi>1.exe&exit

`

Note : To prevent errors in the command system, the program will automatically add "&exit" to the end of the command .

##### SafeExecute

Call address : localhost:5000/SudoIt/Command/SafeExecute?Command=[CommandText]&Password=[Password]

Call method : GET

Parameters :

| Parameter name | Function | Required or not |
| :------------: | :------------: | :------------: |
| Password | Password | Yes |
| Command | CMD command text | Yes |

Full call path (example) : localhost:5000/SudoIt/Command/ExecuteCommand?Command=Help&Password=123456

Return value example : 

`{"status": "OK", "msg": "Done."}`

Note: To prevent the command system from errors, the program will automatically add "&exit" at the end of the command.

Note : Using SafeExecute can avoid unresponsiveness of the server due to long execution time or recursion of the command. 

##### PostApi

Call address : localhost:5000/SudoIt/Command/PostApi

Calling method : POST

Parameters :

| Parameter Name | Function | Required or not |
| :------------: | :------------: | :------------: |
| Password | Password | Yes |
| Command | CMD command text | yes |
| WaitForExit | Whether to wait for the return value | Yes |

Header : `Content-Type:Text/Json` (required)

Example incoming Json : `{"Password": "123456", "Command": "Help", "WaitForExit": "False"}`

Full call path (example) : localhost:5000/SudoIt/Command/PostApi

Return value example : 

`{"status": "OK", "msg": "Done."}`

Note: To prevent the command system from errors, the program will automatically add "&exit" at the end of the command.


Translated with www.DeepL.com/Translator (free version)