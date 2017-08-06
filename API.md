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
