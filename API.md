# API 接口详细信息
1.Daemon对于外界的请求提供了一系列的管理接口，在本文档中将详细地说明这些接口<br />
2.对于本文有任何意见或建议，请提交Issues并Assigness我(Axoford12) <br />
## 请求模式
1.Daemon对于所有的连接请求均采用原生socket,请使用socket直接连接Daemon! <br />
2.一个标准的API调用应该符合 <br />
>    (1)请求发出，发送json格式的请求体<br />
>    (2)Daemon解析请求<br />
>    (3)处理请求<br />
>    (4)返回结果<br />
>    (5)关闭接口<br />
## 请求体和返回体
请求应包含两个部分，第一为Auth部分，用于鉴权，第二为请求体结构。<br />
整体请求结构如下：
```go 
type InterfaceRequest struct {
	Auth string
	Req  Request
}
```
Req是什么呢？
```go
type Request struct {
	Method    string
	OperateID int
	Message   string
}
```
所以，在通讯过程中发送的json可能为如下格式
```json
{
    "Auth":"gQF2bEcssHY4ew5qF2biOWxnZORdYs0wlBepYSelG6sNlUTxHttQvOLjiwdDDEth",
    "Req":{
        "Method":"List",
        "OperateID":0,
        "Message":""
    }
}
```
返回体为Response格式，包含Status和Message.Message可能是另外一个json格式，也可能是字符串
```json
{
    "Status": 0,
    "Message": "{\"0\":{\"ID\":0,\"Name\":\"test\",\"Executable\":\"Minecraft\",\"Status\":0,\"MaxCpuUtilizatioRate\":20,\"MaxMem\":120,\"MaxHardDiskCapacity\":10240,\"MaxHardDiskReadSpeed\":50,\"MaxHardDiskWriteSpeed\":50,\"MaxUnusedUpBandwidth\":100,\"MaxUsingUpBandwidth\":100,\"Expire\":1503097141}}"
}
```
