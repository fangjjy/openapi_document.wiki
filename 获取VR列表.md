# VR查询接口

# 地址URL: /House/GetVrList

## 输入参数

| 参数                | 类型          | 说明                                                                                                                                          |
|---------------|----------|----------------------------------------------------------------------------------------------------------------------------------------------------|
|purposeType|String|物业类型（说明：物业类型 全部：All 住宅：House 别墅：Villa 商铺：Shop 写字楼：Office）|
|houseType|String|房源类型 售:Sale; 租:Lease|
|projName|String|楼盘名称|
|projcode|String|楼盘编号|

## 输出参数

公共输出参数详见 [接口返回格式说明](https://github.com/fangjjy/openapi_document/wiki/%E6%8E%A5%E5%8F%A3%E8%BF%94%E5%9B%9E%E6%A0%BC%E5%BC%8F%E8%AF%B4%E6%98%8E)

## 请求示例
```
---------Header---------------

GET /House/GetVrList?projName=xxx&purposeType=House&houseType=Sale&projcode=1111 HTTP/1.1
Host: openapi.agentn.fang.com
Token: 64A55BB06543E11A83E7EB4F2A8066BD7ECD91A6FB2A209F05C8769491436B71E6360660C5AC17A419A1429B0B26C7482F6C2C3106922617F1FC5BED436068F95D70CE2B1A83079EE6BE1ED7CDA931E8D79748DA501AEE59E50A3ACDBCFACADD0F2D7DE0EA8E21F7036F8DA7580C76EBEA3DCD380
DataType: json
KeyId: 6356968983123

```

## success返回示例

### Json返回示例

```json
{
	"code": 1,
	"description": "操作成功",
	"returnmsgs": [{
		"AreaName": "",
		"ProjName": "",
		"HouseType": "",
		"VrURL": "",
                "VrId": "",
                "CoverImg": "",
                "HouseSummary": "",
                "Source" : "",
                "Scope": ""
	}, {
		"AreaName": "",
		"ProjName": "",
		"HouseType": "",
		"VrURL": "",
                "VrId": "",
                "CoverImg": "",
                "HouseSummary": "",
                "Source" : "",
                "Scope": ""
	}]
}

```