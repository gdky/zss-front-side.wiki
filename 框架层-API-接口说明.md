#获取导航菜单
获取模块菜单的列表数据，以id、path描述树形结构
###URL
[api/fw/asidemenu](api/fw/asidemenu)
###HTTP请求方式
GET、POST、PUT、DEL
###身份验证需要
是
###请求参数
参数名 | 是否必选 | 类型及范围 | 适用请求方式 | 说明
----|------|----|----|----|
q | 否  | 'all'| get |请求所有菜单数据|
###正确返回示例
```javascript
{
    dataset: [
        {id: 1, path: 0 - 1, name: '模块一'},
        {id: 2, path: 0 - 2, name: '模块二'}
    ]
 }
```
###无数据示例
```javascript
{
    dataset: []
}
```
###错误返回结果示例
```javascript
{
    "errcode": 1002,//没登录状态码
    "errmsg":"登录超时",//可选
    "url": "/login" //登录页url
}
}
```