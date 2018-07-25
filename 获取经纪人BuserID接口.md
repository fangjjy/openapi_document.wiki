# 获取经纪人BuserID接口

# 地址URL:/Agent/GetAgentBasicInfo

## 输入参数

| 参数                | 类型          | 是否必需 | 说明                                                                                                                                          |
|---------------|----------|----------|----------------------------------------------------------------------------------------------------------------------------------------------------|
|userName|String|是|经纪云通行证用户名|
|pwd|String|是|经纪云通行证密码密文|
|companyId|Int|是|经纪云Key明文ID|
|dataType|String|否|返回的数据可是，默认json(可传递的指json或xml)|


## 输出参数

公共输出参数详见 [接口返回格式说明](https://github.com/fangjjy/openapi_document/wiki/%E6%8E%A5%E5%8F%A3%E8%BF%94%E5%9B%9E%E6%A0%BC%E5%BC%8F%E8%AF%B4%E6%98%8E)

| 参数                | 类型          | 说明                                                                                                                                          |
|---------------|----------|----------------------------------------------------------------------------------------------------------------------------------------------------|
|agentid|Int|经纪人ID|
|buserid|Int|经纪人BuserID|
|username|String|经纪云通行证用户名|

## 请求示例
```
---------Header---------------

POST http://openapi.agentn.fang.com/Agent/GetAgentBasicInfo
Token: 64A55BB06543E11A83E7EB4F2A8066BD7ECD91A6FB2A209F05C8769491436B71E6360660C5AC17A419A1429B0B26C7482F6C2C3106922617F1FC5BED436068F95D70CE2B1A83079EE6BE1ED7CDA931E8D79748DA501AEE59E50A3ACDBCFACADD0F2D7DE0EA8E21F7036F8DA7580C76EBEA3DCD380
Content-Type: application/x-www-form-urlencoded
KeyId: 6356968983123
DataType: json
content-length: 1627


------------Body---------------

userName=zhangsan&pwd=OX3txP6iNQg5ALopDC7LrA%3D%3D&companyId=10273

```

## success返回示例

### Json返回示例

```
{
    "code": 1, 
    "description": "操作成功", 
    "returnmsgs": {
        "agentid": 15519785, 
        "buserid": 963561, 
        "username": "zhangsan"
    }
}

```

### xml返回示例


```xml
<?xml version="1.0" encoding="utf-8"?>
<root> 
  <code>1</code>  
  <description>操作成功</description>  
  <returnmsgs> 
    <AgentinfoModel> 
      <Agentid>15519785</Agentid>  
      <BuserId>963561</BuserId>  
      <UserName>zhangsan</UserName> 
    </AgentinfoModel> 
  </returnmsgs> 
</root>


```