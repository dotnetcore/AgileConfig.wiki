## Restful API
agileconfig支持json restful api来维护配置 。   
本API入参跟出参为json格式，所以请求的时候需设置Content-Type头部为application/json 。    
使用basic简单认证，设置Authorization头部为Basic base64(userName:password) 。    
### 节点
对节点进行操作
#### model
```
    {
        "address": "http://localhost:5000",
        "remark": "this",
        "status": 0, // 1=online 0=offile
        "lastEchoTime": null
    }
```
#### 获取所有节点
| 参数名 | 值 |   
| ---- | ---- |   
| url | /api/node |   
| method | GET |   
| status code| 200 |    
| response content | [model] |        
#### 添加节点
| 参数名 | 值 |   
| ---- | ---- |   
| url | /api/node |   
| method | POST |   
| status code | 201 |    
| request body | model |   
| response content | 空 |    
#### 删除节点
| 参数名 | 值 |   
| ---- | ---- |   
| url | /api/node?address={address} |   
| method | DELETE |   
| status code | 204 |    
| response content | 空 |    
### 应用
对应用进行操作
#### model
```
   {
        "id": "xxx",
        "name": "测试程序3",
        "secret": "",
        "enabled": true, //是否启用
        "inheritanced": true, //是否可以继承
        "inheritancedApps": null //继承的app列表
    }
```
#### 获取所有应用
| 参数名 | 值 |   
| ---- | ---- |   
| url | /api/app |   
| method | GET |   
| status code | 200 |    
| response content | [model] |    
#### 获取单一应用
| 参数名 | 值 |   
| ---- | ---- |   
| url | /api/app/{appid} |   
| method | GET |   
| status code | 200 |    
| response content | model |    
#### 添加应用
| 参数名 | 值 |   
| ---- | ---- |   
| url | /api/app |   
| method | POST |   
| status code | 201 |    
| request body | model |    
| response content | 空 |   
#### 修改应用
| 参数名 | 值 |   
| ---- | ---- |   
| url | /api/app |   
| method | PUT |   
| status code | 200 |    
| request body | model |    
| response content | 空 |   
#### 删除应用
| 参数名 | 值 |   
| ---- | ---- |   
| url | /api/app/{id} |   
| method | DELETE |   
| status code | 204 |     
| response content | 空 |  
### 配置
对配置进行操作
#### model
```
    {
        "id": "0986e7ed33c447618f28e92360394cea",
        "appId": "xxx",
        "group": "", //组
        "key": "key1", 
        "value": "3333",
        "description": null, //描述
        "onlineStatus": 0, //是否在线 0=等待上线 1=在线
        "status": 1 // 0=删除 1=正常
    }
```
#### 获取某个app的配置
| 参数名 | 值 |   
| ---- | ---- |   
| url | /api/config?appId={appid} |   
| method | GET |   
| status code | 200 |    
| response content | [model] |   
#### 获取单一配置
| 参数名 | 值 |   
| ---- | ---- |   
| url | /api/config/{id} |   
| method | GET |   
| status code | 200 |    
| response content | model | 
#### 新建配置
| 参数名 | 值 |   
| ---- | ---- |   
| url | /api/config |   
| method | POST |   
| status code | 201 |    
| request body | model |   
| response content | 空 |   
#### 修改配置
| 参数名 | 值 |   
| ---- | ---- |   
| url | /api/config/{id} |   
| method | PUT |   
| status code | 200 |    
| request body | model |   
| response content | 空 |   
#### 删除配置
| 参数名 | 值 |   
| ---- | ---- |   
| url | /api/config/{id} |   
| method | DELETE |   
| status code | 204 |    
| response content | 空 | 
#### 上线配置
| 参数名 | 值 |   
| ---- | ---- |   
| url | /api/config/publish/{id} |   
| method | POST |   
| status code | 200 |    
| response content | 空 |
#### 下线配置
| 参数名 | 值 |   
| ---- | ---- |   
| url | /api/config/offline/{id} |   
| method | POST |   
| status code | 200 |    
| response content | 空 |