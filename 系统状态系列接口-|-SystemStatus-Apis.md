### 系统状态系列接口

控制器地址 : localhost:5000/SudoIt/Service/

此控制器下有以下接口可供使用 :

##### Test - 测试接口连通性

调用地址 : localhost:5000/SudoIt/Service/Test

调用方式 : GET

参数 : 无

返回值 : 

若服务正常运行 , 则结果为 {"status":"服务在线"} .

若服务未运行或异常 , 则不会产生返回值 .

##### Status - 获取系统状态与部分硬件指标

调用地址 : localhost:5000/SudoIt/Service/Status

调用方式 : GET

参数 : 

| 参数名称 | 作用 | 是否必填 |
| :------------: | :------------: | :------------: |
| Password   | 密码 | 是 |

完整调用路径 : localhost:5000/SudoIt/Service/Status?Password=[Password]

返回值实例 :

`{
"MacName":"LENOVO",
"OS":"Windows",
"OSBit":"64Bit",
"UserName":"Administrator",
"FreeRAM":"1.02 GB",
"FullRAM":"6.93 GB",
"UsedRAM":"5.92 GB",
"CPUUsage":"100%"
}`

### System status series interface

Controller address : localhost:5000/SudoIt/Service/

The following interfaces are available under this controller :

##### Test - Test interface connectivity

Call address : localhost:5000/SudoIt/Service/Test

Calling method : GET

Parameters : None

Return Value : 

If the service is running normally, the result will be {"status": "Service is online"} .

If the service is not running or is abnormal, no return value is generated.

##### Status - Obtain system status and some hardware indicators

Called from: localhost:5000/SudoIt/Service/Status

Call method : GET

Parameters : 

| Parameter Name | Function | Required |
| :------------: | :------------: | :------------: |
| Password | Password | Yes |

Full call path : localhost:5000/SudoIt/Service/Status?Password=[Password]

Example of return value :

`{
"MacName": "LENOVO",
"OS": "Windows",
"OSBit": "64Bit",
"UserName": "Administrator",
"FreeRAM": "1.02 GB",
"FullRAM": "6.93 GB",
"UsedRAM": "5.92 GB",
"CPUUsage": "100%"
}`

Translated with www.DeepL.com/Translator (free version)