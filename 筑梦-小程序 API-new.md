# 筑梦-小程序 API

## 零、规约

- 除登录接口外，所有的接口调用需要token参数做身份验证；

- 作为服务器的响应，'result'参数是必备的，它有以下三种取值：

  - 'ok' => 表示请求成功，可以根据接口文档获取响应参数
  - 'fail' => 表示请求失败，可以从'message'参数中获取错误信息
  - 'no-data' => 表示响应结果无数据
  - 'token-invalid' => 表示请带入的参数是无效的（未传入/错误/过期）
  - 'permission-deny' => 表示当前用户无权请求相应的接口

* 客户端参数 " :client " =>【xapp|op|partner】

## 一、登录

### 1、小程序登录

post-request: /v1/xapp/login

```json
{
    "wxxid":"",
    "jscode":""
}
```

response: success

```json
{
    "result":"ok",
    "token":"",
    "staff_id":"",
    "name":"",
    "avatar":"",
    "services_for_shops":[
        {
            "shop_id":"",
            "is_master":"",
            "is_sales":"",
            "is_store_keeper":"",
            "deal_30days":0,
            "turnover_30days":0,
            "living_customs_now":0
        },
        {
            "...":"..."
        }
    ]
}
```

response: error

```json
{
    "result":"fail",
    "redirect_to_apply":"",
    "token":"",
    "message":""
}
```

### 2、后台用户/代理商登录

post-request: /v1/op/login

```json
{
    "username":"",
    "password":""
}
```

response: success

```json
{
    "result":"ok",
    "token":"",
    "id":"",
    "type": "manager",
    "base_access": 1,
    "shop_management": 1,
    "schema_management": 1,
    "order_management": 1,
    "storage_management": 1,
    "shop_ids":["1", "2"]		// Field appear when `type` is 'agency'
}
```

response: error

```json
{
    "result":"fail",
    "message":""
}
```



### 4、后台用户/代理商登出

post-request: /v1/op/login_out

```json
{
  "token":"",
  "id":""
}
```

response: success

```json
{
  "result":"ok"
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



## 二、店铺

### 1、店铺列表

get-request: /v1/partner/shops

```json
{
    "page":"1",
    "size":"20",
    "agency_id":"",//合作商id 未分配:none_agencies
    "start_time":"", //开始时间 0000-00-00 00-00-00
    "end_time":"",//结束时间
    "address":"",//城市名
    "keyword":"",//城市、店铺名、店长名或手机
    "order":"",//排序字段
    "sort":""//asc:升序；desc:降序
}
```

response: success

```json
{
    "result": "ok",
    "meta": {
        "page": 1,
        "size": 20,
        "total": 10
    },
    "models": [
        {
            "id": 91,
            "shop_name": "北京第一店",
            "phone": "18628280866",
            "logo": "",
            "city": "北京 ",
            "apply_time": "2018-02-22 09:49:15",//申请时间
            "create_time": "2018-02-22 09:50:52",//创建时间
            "type": "shop",//店铺类型 零售门店:shop 业务团队:team 平台零售门店:ss_shop  平台业务团队:ss_team
            "master_name": "赖店长",
            "avatar": "",
            "entity_name": "撒旦法" //代理商名称
        }
		//......
    ]
}
```

response: error

```json
{
    "result":"fail",
    "message":""
}
```

### 2、获取通过审核店铺详情

get-request: v1/:client/shops/:id

```json
{
	"token":"03cd0f9bf3fd705731b731af6d063b02",
	"id":"9"
}
```

response: success

```json
{
    "result": "ok",
    "id": 21,
    "master_staff_id": 33,
    "shop_name": "奔腾一汽",
    "master_name": "曾小小",
    "city": "四川省成都市高新区",
    "address": "高新区天府三街",
    "phone": "18111674220",
    "logo": "https://wx.qlogo.cn/mmopen/vi_32/H9rLPuz4FpphVvGfrLia0LpPCFozd6N2lWtnElTg9iaKkb8ptlCUiasfKhkz63Cka4IgSzVnWqCGBMuN2dvZyLgtA/0",
    "create_time": "2017-12-22 18:42:24",
    "is_head_shop": 0
}
```

response: error

```json
{
  	"result":"fail",
  	"message":"",
}
```

### 3、修改店铺

post-request: v1/partner/shops/:id

```json
{
	"result":"ok",
	"id":91,
	"shop_name":"北京第一店",
	"phone":"18628280866",
	"city":"北京 ",
	"address":"北京东路",
	"introduction":"的发生",
	"master_name":"赖店长",
	"logo":"https://wx.qlogo.cn/mmopen/vi_32/IBK29XEnJYhAGe13DVEibUXhYib1ib8WrRnwWI8QCUX4lu2ibFC1bamrhvdvicncb0lkNHZfibvicWPzJicGHdGheFcUicQ/0",
	"type":"team", //shop  team  ss_shop  ss_team
    "agency_id":""
}
```

response: success

```json
{
    "result": "ok",
}
```

response: error

```json
{
  	"result":"fail",
  	"message":""
}
```

### 4、删除店铺

delet-request: v1/partner/shops/:id

```json
{
	"token":"03cd0f9bf3fd705731b731af6d063b02",
	"id":"9"
}
```

response: success

```json
{
    "result": "ok",
}
```

response: error

```json
{
  	"result":"fail",
    "message":""
}
```

### 5、店铺搜索建议

get-request: /v1/:client/shops/suggestions

```json
{
	"wxxid":"11"
}
```

response: success

```json
{
    "result": "ok",
    "meta": {
        "page": 1,
        "size": 20,
        "total": 10
    },
    "models": [
        {
            "id": 58,
            "shop_name": "总店",
            "phone": "",
            "logo": null,
            "is_head_shop": 1,
            "master_name": "",
            "avatar": null,
            "sales_number": 0
        },
        {
            "id": 68,
            "shop_name": "赖店铺",
            "phone": "18628280266",
            "logo": "",
            "is_head_shop": 0,
            "master_name": "赖敏",
            "avatar": "",
            "sales_number": 0
        }
		......
    ]
}
```

response: error

```json
{
  result:"fail",
}
```



### 6、申请店铺

post-request: /v1/xapp/shops/apply

```json
{
  "token":"",
  "wxxid":"",
  "shop_name":"",
  "master_name":"",
  "avatar":"",
  "shop_phone":"",
  "city":"",
  "address":"",
  "latitude":"",
  "longitude":"",
  "introduction":"",
  "form_id":""
}
```

response: success

```json
{
  "result":"ok"
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```

### 7、店铺申请列表

get-request: /v1/op/shops/applies

```json
{
	"page":"",
	"size":"",
	"status":"wait",//wait待审核 pass通过 refuse拒绝
	"keyword":"",//店长名或手机
	"start_time":"",//开始时间  默认:0000-00-00 00:00:00
	"end_time":"",//结束时间 默认:当前时间
	"type":"",//shop零售门店 team业务团队 ss_shop平台零售门店 ss_team平台业务团队
	"address":"成都",//地区
	"order":"id",//排序字段
	"sort":"id"//asc:升序；desc:降序
}
```

response: success

```json
{
    "result": "ok",
    "meta": {
        "page": 1,
        "size": 20,
        "total": 2
    },
    "models": [
        {
            "id": 69,
            "avatar": "https://wx.qlogo.cn/mmopen/vi_32/IBK29XEnJYhAGe13DVEibUXhYib1ib8WrRnwWI8QCUX4lu2ibFC1bamrhvdvicncb0lkNHZfibvicWPzJicGHdGheFcUicQ/0",
            "name": "赖店长",
            "phone": "18628280866",
            "shop_name": "北京第一店",
            "city": "北京 ",
            "create_time": "2018-02-22 09:49:15",
            "process_time": "2018-02-22 09:49:15",//操作时间
            "status": "pass",
            "type": "shop"
        }
		//......
    ]
}
```

response: error

```json
{
    "result":"fail"
}
```



### 8、店铺申请详情

get-request:/v1/:client/shops/applies/:id

```json
{
	"token":"03cd0f9bf3fd705731b731af6d063b02",
	"id":"8"
}
```

response: success

```json
{
    "result": "ok",
    "id": 8,
    "create_time": "2018-01-25 11:05:06",
    "shop_name": "南方梦想车",
    "city": "广东省深圳市福田区",
    "master_name": "赖敏",
    "avatar": "",
    "phone": "18628280266",
    "address": "副天店",
    "introduction": "基地及覅"
}
```

response: error

```json
{
  	"result":"fail",
  	"message":""
}
```

### 9、店铺申请审核

post-request:/v1/partner/shops/applies/:id/audit

```json
{
	"token":"03cd0f9bf3fd705731b731af6d063b02",
	"id":"7", //审核表id
	"approved":"0" //审核状态 0:拒绝 1通过
}
```

response: success

```json
{
    "result": "ok",
}
```

response: error

```json
{
  	"result":"fail",
  	"message":""
}
```



### 10、店铺的仓库列表

get-request: /v1/:client/shops/stores

```json
{
    "shop_ids":[91,54,44],
    "page":1,
    "size":20
}
```

response: success

```json
{
    "result": "ok",
    "meta": {
        "page": 1,
        "size": 20,
        "total": 4
    },
    "models": [
        {
            "id": 164,
            "shop_id": 91,
            "name": "北京第一店",
            "logo": "http://mtapi.kq47.xxx/https://wx.qlogo.cn/mmopen/vi_32/IBK29XEnJYhAGe13DVEibUXhYib1ib8WrRnwWI8QCUX4lu2ibFC1bamrhvdvicncb0lkNHZfibvicWPzJicGHdGheFcUicQ/0",
            "city": "北京 ",
            "address": "北京东路",
            "latitude": null,
            "longitude": null,
            "introduction": ""
        }
        //......
    ]
}
```

response: error

```json
{
    "result":"fail",
    "message":""
}
```

###	11、店员列表

get-request: /v1/:client/shops/:shop_id/staff

```json
{
  "token":"",
  "shop_id":"",
  "staff_id":"",
  "page_size":"",
  "page_index":""
}
```

response: success

```json
{
  "result":"ok",
  "page_size":"",
  "page_index":"",
  "staffs":[
    {
      "id":"",
      "name":"",
      "avatar":"",
      "phone":"",
      "is_master":"",
      "is_sales":"",
      "is_store_keeper":""
    },
    {
      "...":"..."
    }
  ]
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



### 12、删除店员

delete-request: /v1/:client/shops/:shop_id/staff/:id

```json
{
  "token":"",
  "staff_id":"",
  "shop_id":"",
  "target_staff_id":""
}
```

response: success

```json
{
  "result":"ok"
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



### 13、店员申请列表

get-request: /v1/xapp/shops/:shop_id/staff/applies

```json
{
  "token":"",
  "shop_id":"",
  "page_size":"",
  "page_index":""
}
```

response: success

```json
{
  "result":"ok",
  "page_size":"",
  "page_index":"",
  "applies":[
    {
      "apply_id":"",
      "name":"",
      "avatar":"",
      "phone":"",
      "is_sales":"",
      "is_store_keeper":"",
      "introduction":"",
      "submit_time":""
    },
    {
      "...":"..."
    }
  ]
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



### 14、店员申请

post-request: /v1/xapp/shops/staff/apply

```json
{
  "token":"",
  "wxxid":"",
  "name":"",
  "avatar":"",
  "phone":"",
  "shop_phone":"",
  "is_sales":"",
  "is_store_keeper":"",
  "introduction":"",
  "form_id":""
}
```

response: success

```json
{
  "result":"ok"
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



### 15、通过店铺店员申请

post-request: /v1/xapp/shops/staff/process

```json
{
  "token":"",
  "wxxid":"",
  "staff_id":"",
  "apply_id":"",
  "agree":""
}
```

response: success

```json
{
  "result":"ok"
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



## 三、店员

### 1、店员认证绑定

post-request: /v1/xapp/staff/wechat/bind

```json
{
	"key":"",  
	"name":"",
	"js_code":"",
	"avatar":""
}
```

response: success

```json
{
  	"result":"ok"
}
```

response: error

```json
{
  	"result":"fail",
  	"message":""
}
```



### 2、店员身份绑定提示消息

post-request: /v1/xapp/staff/wechat/bind_message

```json
{
	"key":"0615f6047f7fc12ebfa953d5bf7bc03d"
}
```

response: success

```json
{
    "result": "ok",
    "operator_name": "新江啼",
    "shop_name": "总店"
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



### 3、店员信息

get-request: /v1/xapp/staff

```json
{
  "token":"",
  "staff_id":"",
  "shop_id":""
}
```

response: success

```json
{
  "result":"ok",
  "shop_id":"",
  "staff":{
    "id":"",
    "name":"",
    "avatar":"",
    "phone":"",
    "is_master":"",
    "is_sales":"",
    "is_store_keeper":"",
    "shop_name":"",
    "sales_achievement":{
      "relation_thread":"",
      "deal_count":"",
      "deal_rate":"",
      "deal_price_total":"",
      "in_store_times":"",
      "following_threads":"",
      "follow_up_times":"",
      "give_back_times":""
    },
    "store_keeper_achievement":{
      "add_vehicle":"",
      "update_vehicle":""
    },
     "authstr_count":1,//待审核店员数量
  }
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



### 4、扫码二维码关联店长

post-request: /v1/xapp/staff/upgraded_manager

```json
{
	"token":"",
  	"unionid":""
  	"shop_id":""
  	"wxxid":""
  	"name":""
  	"avatar":""
}
```

response: success

```json
{
    "result": "ok"
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



## 四、仓库

###1、仓库添加修改

post-request: /v1/:client/store

```json
{
  "token":"",
  "wxxid":"",
  "shop_id":"",
  "staff_id":"",
  "store_id":"", // just for update
  "name":"",
  "logo":"",//文件
  "city":"",
  "address":"",
  "latitude":"",
  "longitude":"",
  "introduction":""
}
```

response: success

```json
{
  "result":"ok"
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



### 2、删除仓库

delete-request:/v1/:client/store

```json
{
  "token":"",
  "staff_id":"",
  "store_id":""
}
```

response: success

```json
{
  "result":"ok"
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



## 五、货源

### 1、获取首页货源列表(xapp)

get-request: /v1/xapp/supplies

```json
{
	"page":"1",
	"size":"6",
	"model_id":"",
	"city":"成都",
  	"brand_name":"奥迪",
  	"vehicle_name_like":"A3"
}
```

response: success

```json
{
    "result": "ok",
    "meta": {
        "page": 1,
        "size": 20,
        "total": 40
    },
    "models": [
        {
            "id": 178,
            "store_name": "河北第一店铺",
            "model_name": "2017款 奥迪A3 Limousine 35 TFSI 时尚型",
            "price": "350000",
            "outer_color": "红色",
            "inner_color": "卡其",
            "city": "四川省,成都市",
            "stock": 10,
            "status": 0,
            "invoice_type": "ZZP",
            "create_time": "2018-03-14 09:39:41",
            "invoice_price": "360000",
            "formalities_delay_days": 3,
            "sales_area": "全国",
            "profit_financing": "8888",
            "decoration": "88",
            "freight": "88",
            "purchase_tax": "88",
            "vav_tax": "88",
            "strong_insurance": "88",
            "commercial_insurance": "88",
            "model_price": 218600,
            "series_pic": "http://seriespic.che300.com/60c821b0392deac4334266471e20aeac",
            "shop_name": "赖店铺",
            "model_id": 1128957,
            "model_info": "红色/卡其",
            "is_normal": 1
        }
        //......
    ]
}
```

response error:

```json
{
    "result":"fail",
    "message":""
}
```

### 2、货源列表(partner)

get-request: /v1/partner/supplies

```json
{
  	"token"="03cd0f9bf3fd705731b731af6d063b02",
	"page"=1,
  	"page_size"=20,
  	"city"="成都",
  	"model_id"=21,
  	"is_my_goods"=0 //是否是我的店铺 0 1
}
```

response: success

```json
{
    "result": "ok",
    "meta": {
        "page": 1,
        "page_size": 20,
        "total": 9
    },
    "models": [
    	{
            "id": 71,
            "store_name": "成都第一店铺",
            "model_name": "2017款 奥迪A6L 30 FSI 舒适型",
            "price": "45000",
            "outer_color": "黑色",
            "inner_color": "棕色",
            "city": "成都市",
            "stock": 1,
            "status": 1,
            "invoice_type": "ZZP", //发票类型 ZZP:增值税发票  LHP:落户发票
            "invoice_price": "35000",
            "formalities_delay_days": 10,
            "series_pic": "http://seriespic.che300.com/6f792c0181bf43a6af288ba926c657fa",
            "shop_name": null,
            "model_info": "黑色/棕色"
        },
		......
    ]
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



### 3、货源列表（op）

get-request: /v1/op/supplies

```json
{
	"page":9,
	"size":20, //默认20
  	"address":"成都",
  	"car_model_id":"", //车型id
  	"status":"", //0上架 1下架 2待审核 3已拒绝
  	"keyword":"" //关键字
}
```

response: success

```json
{
    "result": "ok",
    "meta": {
        "page": 1,
        "size": 20,
        "total": 9
    },
    "models": [
        {
            "id": 161,
            "store_name": "河北第一店铺", //店铺名
            "model_name": "2017款 奥迪A3 Limousine 35 TFSI 时尚型", //车型名称
            "price": "350000", //批发价
            "outer_color": "红色",
            "inner_color": "卡其",
            "city": "四川省,成都市",
            "stock": 10, //库存
            "status": 0, //0上架 1下架 2待审核 3已拒绝
            "invoice_type": "ZZP", //发票类型 ZZP:增值税发票  LHP:落户发票
            "create_time": "2018-02-05 17:12:26", //创建时间
            "invoice_price": "3600", //最终落户发票价
            "formalities_delay_days": 3, //手续延迟天数
            "profit_financing": "0",//利润加融
            "purchase_tax": "0",//购置税
            "vav_tax": "0",//车船税
            "strong_insurance": "0",//交强险
            "commercial_insurance": "0",//商业保险
            "sales_area": "全国",//销售区域
            "model_price": 218600,
            "series_pic": "http://seriespic.che300.com/60c821b0392deac4334266471e20aeac",
            "shop_name": "赖店铺",
            "model_id": 1128957,
            "model_info": "红色/卡其",
            "is_normal": 0,
            "last_update":"",//最后更新时间
            "audit_notice_time":"",//审核通知时间
        
        }
		//......
    ]
}
```

response: error

```json
{
    "result":"fail",
    "message":""
}
```

### 4、我的货源列表

get-request:/v1/xapp/supplies/my

```json
{
	"staff_id":"19",
  	"shop_id":"12",
	"store_id":"9",
	"page":"1",
	"size":"2",
	"status":"",//0上架 1下架
  	"brand_name":"奥迪",
  	"vehicle_name_like":"2017款"
}
```

response: success

```json
{
    "result": "ok",
    "supplies":[
        {
            "id": 8,
            "series_pic": "",
            "model_name": "2017款 奥迪A3 Sportback 35 TFSI 进取型",
            "price": "350000",
            "outer_color": "红色",
            "inner_color": "卡其",
            "city": "成都",
          	"status":"0"
        },
      //...
    ]
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



### 5、货源详情

get-request:/v1/:client/supplies/:id

```json
{
	"supply_id":"3"
}
```

response: success

```json
{
    "result": "ok",
    "id": 164,
    "wxxid": 37,
    "model_id": 1128953,
    "shop_id": 68,
    "staff_id": 0,
    "store_id": 153,
    "model_name": "2017款 奥迪A3 Sportback 40 TFSI 运动型",
    "city": "四川省,成都市",
    "supplier_name": "王五",
    "supplier_phone": "13000000011",
    "outer_color": "绿色",
    "inner_color": "卡其",
    "price": "350000",
    "stock": 20,
    "invoice_type": "ZZP",
    "invoice_price": "3600",
    "formalities_delay_days": 0,
    "create_time": "2018-02-05 17:12:26",
    "status": 0,
    "query_number": 0,
    "profit_financing": "0",
    "purchase_tax": "0",
    "vav_tax": "0",
    "strong_insurance": "0",
    "commercial_insurance": "0",
    "sales_area": "全国",
    "model_price": "24.95",
    "series_pic": "http://seriespic.che300.com/60c821b0392deac4334266471e20aeac",
    "shop_name": "赖店铺",
    "model_info": "绿色/卡其",
    "is_normal": 0
}
```

response: error

```json
{
    "result":"fail",
    "message":""
}
```

### 6、添加货源

post-request: /v1/:client/supplies

```json
{
    "model_id": 32939,//车型id
    "shop_id": 32,//店铺id
    "staff_id": 67,//店铺成员id
    "store_id": 50,//仓库id
    "model_name": "2017款 奥迪A6L 30 FSI 技术型",//车型名称
    "city": "成都市",
    "supplier_name": "张三",//供应商名称
    "supplier_phone": "13000000008",//供应人电话
    "outer_color": "红色",
    "inner_color": "绿色",
    "price": "874110",//批发价
    "stock":"32",//库存
    "invoice_type": "ZZP",//发票类型 ZZP:增值税发票  LHP:落户发票 默认:ZZP
    "invoice_price": "1514545",//最终落户发票价
    "formalities_delay_days": 3,//手续延迟天数
    "stauts": 0,//0上架 1下架 2待审核 3已拒绝 默认为2
    "profit_financing": 0,//利润加融
    "decoration": 0,//装饰费
    "freight": 0,//运输费
    "purchase_tax": 0,//购置税
    "vav_tax": 0,//车船税
    "strong_insurance": 0,//交强险
    "commercial_insurance": 0,//商业保险
    "first_payment": 0,//首付
    "month_supply_1st_year": 0,//首年月供
    "month_supply_retainage_36m": 0,//36期月供
    "sales_area": "全国",//销售区域
    "examine": "wait"//审核状态  wait等待 pass通过 refuse拒绝 默认:wait
}
```

response: success

```json
{
    "result": "ok"
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```

### 7、编辑货源

put-request: /v1/:client/supplies/:id

```json
{
	"id": 70,
    "model_id": 32939,//车型id
    "shop_id": 32,//店铺id
    "staff_id": 67,//店铺成员id
    "store_id": 50,//仓库id
    "model_name": "2017款 奥迪A6L 30 FSI 技术型",//车型名称
    "city": "成都市",
    "supplier_name": "张三",//供应商名称
    "supplier_phone": "13000000008",//供应人电话
    "outer_color": "红色",
    "inner_color": "绿色",
    "price": "874110",//批发价
    "stock":"32",//库存
    "invoice_type": "ZZP",//发票类型 ZZP:增值税发票  LHP:落户发票 默认:ZZP
    "invoice_price": "1514545",//最终落户发票价
    "formalities_delay_days": 3,//手续延迟天数
    "status": 0,//0上架 1
    "profit_financing": 0,//利润加融
    "decoration": 0,//装饰费
    "freight": 0,//运输费
    "purchase_tax": 0,//购置税
    "vav_tax": 0,//车船税
    "strong_insurance": 0,//交强险
    "commercial_insurance": 0,//商业保险
    "first_payment": 0,//首付
    "month_supply_1st_year": 0,//首年月供
    "month_supply_retainage_36m": 0,//36期月供
    "sales_area": "全国",//销售区域
    "examine": "wait"//审核状态  wait等待 pass通过 refuse拒绝 默认:wait
}
```

response: success

```json
{
    "result": "ok",
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```

### 8、批量上下架货源

post-request: /v1/:client/supplies/muti/publish

```json
{
	"token":"03cd0f9bf3fd705731b731af6d063b02",
	"supply_ids":["1","2"],
	"status":"1"
}
```

response: success

```json
{
  "result":"ok"
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



### 9、批量删除货源

delete-request: /v1/:client/supplies/muti/delete

```json
{
	"token":"03cd0f9bf3fd705731b731af6d063b02",
	"supply_ids":["1","2"]
}
```

response: success

```json
{
  "result":"ok"
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



### 10、上传excel

post-request: /v1/:client/supplies/excel

```json
{
	"token":"03cd0f9bf3fd705731b731af6d063b02",
	"excel": 
}
```

response: success

```json
{
    "result": "ok",
}
```

response: error

```json
{
    "result": "fail",
    "message": "信息匹配有误",
    "details": [
        "第2行未查找到匹配店铺!",
        "第2行未查找到匹配仓库!",
        "第3行未查找到匹配店铺!",
        "第3行未查找到匹配仓库!",
        "第4行未查找到匹配店铺!",
        "第4行未查找到匹配仓库!",
        "第5行未查找到匹配店铺!",
        "第5行未查找到匹配仓库!"
    ]
}
```



### 11、按车型查找货源

get-request: /v1/:client/supplies/storage

```json
{
  "token":"",
  "model_id":"",
  "city":""
}
```

response normal:

```json
{
  "result":"ok",
  "supplies":[
    {
      "id":"",
      "city":"",
	  "outer_color":"",
      "inner_color":"",
	  "stock":"",
	  "price":"",
      "invoice_type":"",
      "invoice_price":"",
	  "supplier_name":"",
	  "supplier_phone":"",
      "freight_cost":"",
  	},
    {
      "...":""
    }
  ]
}
```

response error:

```json
{
  "result":"fail",
  "message":""
}
```



## 六、统计

### 1、首页获取基础统计(op)

get-request: /v1/op/statistics/base

```json
{
	"token":"03cd0f9bf3fd705731b731af6d063b02"
}
```

response: success

```json
{
    "result": "ok",
    "shop_num": 10,//店铺
    "applies_shop_num": 0,//申请店铺数（代理商不显示）
    "living_threads_num": 156,//跟进客户
    "audit_schemas_num":111,//待审核方案
     "audit_pass_order_num":111,//待跟进订单
    "sure_threads_num": 19,//可分配线索
    "supplies_num": 4,//货源
    "deal_num_7days":11,//7日成交量
    "turnover_7days":11,//7日成交额
}
```

response: error

```json
{
  	"result":"fail",
  	"message":""
}
```



### 2、业绩表格统计(op)

get-request: /v1/op/statistics/table（admin用户才显示）

```json
{
    "token": "4499f503537a52b179f67591a06e81c3",
}
```

response: success

```json
{
    "result": "ok",
    "meta": {
        "page": 1,
        "size": 5,
        "total": 9
    },
    "models": [
        {
            "id": 9,//代理商id
            "entity_name": "代理商",//代理商名称
            "living_threads_num": 0,//跟进线索
            "orders_number": 0,//成交订单
            "orders_deal_total": 0,//成交额
            "shop_num": 2//店铺数量
        }]
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



### 3、店铺销售业绩详情(xapp)

get-request: /v1/xapp/statistics/shop_performance

```json
{
    "token":"",
    "staff_id":"",
    "shop_id":""
}
```

response: success

```json
{
    "result": "ok",
  	"sales":{
        "living_customs_now": "10",//当前跟进客户数量
    	"turnover_ratio": "12",//成交率%
        "deal_30days":"11",//30天内成交
        "living_customs_30days":"40",//30天内跟进的客户
        "to_shop_count_30days":"25",//30天内到店客户数量
        "give_back_thread_30days":"30",//30天内返还线束
      	"follow_up_records_30days":"",//30天内跟进人次
        "thread_missing_30days":"",//30天内丢失的线索条数
    },
   "store_keeper":{
       "putaway_car_30days":"",//30天内上架车品
     	"update_car_30days":"",//30天内更新车品
   }
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



### 4、代理商统计

get-request: /v1/op/statistics/agencies

```json
{
	 "time_type":1, //1七天 2 十五天 3 三十天月
  	 "agency_id":""，//代理商id；无此字段或者为0,表示全部
     "page":"",
  	 "size":"", 
   
}
```

response: success

```json
{
    "result": "ok",
    "meta":{
        "page":"",
		"size":"",
		"total:"",
     },
    "models":[{
        "shop_name":"",  //店铺名
        "sales_number:"", //销售顾问数
        "customs_number //当前客户数
        "orders_number":"", //成交订单数
        "orders_deal_total":"", //成交额
        "customs_following_numbers":"", //跟进次数
    }]
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



### 5、店铺统计详情接口

get-request: /v1/op/statistics/shop

```json
{
	 "time_type":1, //1七天 2 十五天 3 三十天月
  	 "shop_id":""，//店铺id
     "page":"",
  	 "size":"", 
   
}
```

response: success

```json
{
    "result": "ok",
    "meta": {
        "page": 1,
        "size": 20,
        "total": 0
    },
    "models": [
        {
            "living_threads_number": 0,//跟进线索数量
            "orders_number": 0,//成交订单数
            "orders_deal_total": 0,//成交额
            "customs_following_number": 0,//跟进次数
            "give_back_thread_number": 0,//返还线索次数
            "sales_name": ""//销售名字
        }
    ]
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



## 七、线索

###1、线索详情

get-request:  :version/:client/threads/:id

```json
{
	"id":"49",
}
```

response: success

```json
{
    "result": "ok",
    "id": 109,
    "avatar": "",
    "name": "赖总",
    "create_time": "2017-12-23 14:26:24",
    "sales_id": 0,
    "intention_level": "",
    "shop_id": 32,
    "shop_name": "奔腾一汽",
    "phone": "13985869999",
    "model_name": "2017款 奔驰C级 改款 C180L 动感型运动版",
    "demand": null,
    "clue_source": "",
    "give_back_times": 6,
    "follow_up_records": [
        {
            "avatar": "",
            "sales_name": "测试",
            "intention_level": "none",
            "method": "phone",
            "create_time": "2017-12-15 11:01:13",
            "message": "测试好运抢到了此条线索"
        },
		......
    ]
}    
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



### 2、线索列表

get-request: /v1/xapp/threads

```json
{
	"token":"03cd0f9bf3fd705731b731af6d063b02",
	"shop_ids":[36, 37],
    "for_give_back":"0", // 0新线索, 1返还线索
	"page":1,
	"size":20,
	"order":"",//排序字段
	"sort":""//asc:升序；desc:降序
}
```

response: success

```json
{
    "result": "ok",
    "meta": {
        "page": 1,
        "size": 20,
        "total": 6
    },
    "models": [
     	{
            "id": 109,
            "avatar": "",
            "name": "赖总",
            "phone": "13985869999",
            "model_name": "2017款 奔驰C级 改款 C180L 动感型运动版",
            "clue_source": "", //in-store到店  wechat微信  activity活动   expansion拓展
            "give_back_times": 6,  //返还次数
            "intention_level": "", //意向等级  h a b c
            "create_time": "2017-12-23 14:26:24",
            "last_update": "2018-01-17 10:40:21",
            "sales_id": null,
            "sales_name": null,
            "sales_phone": null,
            "shop_name": "奔腾一汽",
            "credit_name": "曾玺睿",
            "credit_phone": "15608227259"
        },
		......
    ]
}
```

response: error

```json
{
    "result":"fail",
    "message":""
}
```

### 3、线索(客户)列表(op)

get-request: /v1/partner/threads

```json
{
	"token":"03cd0f9bf3fd705731b731af6d063b02",
	"agency_id":"",//合作商id 未分配:none_agencies
	"shop_id":36,
	"page":1,
	"size":10,
  	"start_time":"", // 0000-00-00 00:00:00
  	"end_time":"",
  	"thread_type":"", //0线索 1客户 默认:线索
  	"is_new":"1",  //是否是新线索 
	"give_back_times":2, // <=该数值 最小为1 
  	"intention_level":"", //意向等级
  	"status":"",  //状态 living deal closed
    "order":"",//排序字段
    "sort":"",//asc:升序；desc:降序
    "clue_source":""//'in-store','wechat','activity','expansion'
}
```

response: success

```json
{
    "result": "ok",
    "meta": {
        "page": 1,
        "size": 20,
        "total": 6
    },
    "models": [
     	{
            "id": 109,
            "avatar": "",
            "name": "赖总",
            "phone": "13985869999",
            "model_name": "2017款 奔驰C级 改款 C180L 动感型运动版",
            "clue_source": "", //in-store到店  wechat微信  activity活动   expansion拓展
            "give_back_times": 6,  //返还次数
            "intention_level": "", //意向等级  h a b c
            "create_time": "2017-12-23 14:26:24",
            "last_update": "2018-01-17 10:40:21",
            "sales_id": null,
            "sales_name": null,
            "sales_phone": null,
            "shop_name": "奔腾一汽",
            "credit_name": "曾玺睿",
            "credit_phone": "15608227259"
        }
		//......
    ]
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



### 4、线索数量

get-request:/v1/xapp/threads/amount

```json
{
  "token":"",
  "shop_ids":[],
  "for_give_back":""
}
```

response: success

```json
{
  "result":"ok",
  "amount":""
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



### 5、手动返还线索

post-request: /v1/xapp/threads/:thread_id/back

```json
{
  "token":"",
  "shop_id":"",
  "sales_id":"",
  "thread_id":""
}
```

response: success

```json
{
  "result":"ok"
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



### 6、指派店铺

post-request: /v1/:client/threads/assign

```json
{
	"token":"03cd0f9bf3fd705731b731af6d063b02",
	"target_shop_id":"15",
	"thread_ids":[106,109,117,121]
}
```

response: success

```json
{
    "result": "ok"
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```

### 7、线索收到服务费

post-request: /v1/:client/threads/:thread_id/deal

```json
{
    "token":"",
    "wxxid":"",
    "sales_id":"",
    "thread_id":"",
    "schema_id":"",
    "order_no":""
}
```

response: success

```json
{
    "result":"ok"
}
```

response: error

```json
{
    "result":"fail",
    "message":""
}
```

### 8、关闭线索

post-request: /v1/:client/threads/:thread_id/close

```json
{
  "token":"",
  "sales_id":"",
  "thread_id":""
}
```

response: success

```json
{
  "result":"ok"
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



### 9、切换线索的销售顾问

post-request: /v1/:client/threads/:thread_id/change_sales

```json
{
  "token":"",
  "staff_id":"",
  "thread_id":"",
  "origin_sales_id":"",
  "target_sales_id":""
}
```

response: success

```json
{
  "result":"ok"
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



### 10、切换计算方案

post-request: /v1/:client/threads/:thread_id/change_schemas

```json
{
  "token":"",
  "staff_id":"",
  "thread_id":"",
  "schema_id":""
}
```

response: success

```json
{
  "result":"ok"
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



### 11、抢线索

post-request: /v1/xapp/threads/:thread_id/snatching

```json
{
  "token":"",
  "sales_id":"",
  "thread_id":""
}
```

response: success

```json
{
  "result":"ok"
}
```

response: error

```json
{
  "result":"fail",
  "request_refresh":"",
  "message":""
}
```



## 八、客户

### 1、跟进的客户列表

get-request: /v1/:client/customs/following

```json
{
    "page":"",
    "size":"",
    "sales_id":"",
    "custom_name_like":"",
    "intention_level":""  //c,b,a,h
}
```

response: success

```json
{
    "result": "ok",
    "meta": {
        "page": 1,
        "size": 10,
        "total": 2
    },
    "models": [
        {
            "id": 569,
            "sales_id": 128,
            "name": "刘德华",
            "avatar": null,
            "phone": "18628280566",
            "model_name": "2018款 奔驰C级 C 180 L 动感型运动版",
            "intention_level": "a",
            "last_update": "2018-03-13 16:20:58",
            "last_message": "切换意向车型为：2018款 奔驰C级 C 180 L 动感型运动版",
            "clue_source": "",
            "sales_name": "赖店长"
        }
        //......
    ]
}
```

response: error

```json
{
    "result":"fail",
    "message":""
}
```



### 2、历史客户列表

get-request: /v1/:client/customs/history

```json
{
    "token":"",
    "sales_id":"",
    "page":"",
    "size":"",
    "custom_name_like":"",//客户名称模糊查询
    "date_range":"",//时间段查询 data range: yesterday, last-3days, last-week, last-month
    "req_all_customs":"",			// 1: request all following customs of shop by master
  								// 0: request customs following by sales
}
```

response: success

```json
{
    "result": "ok",
    "meta": {
        "page": 1,
        "size": 10,
        "total": 3
    },
    "models": [
        {
            "id": 124,  //历史客户id
            "thread_id": 568, //线索(客户)id
            "sales_id": 128,//当前线索(客户)销售人员id
            "release_time": "2018-02-22 17:50:12",//历史客户生成时间
            "release_type": "close",//历史客户状态
            "name": "周润发",//线索人名称
            "avatar": null,//线索人头像
            "phone": "18654545788",//先说人电话
            "model_name": "2018款 奔驰C级 C 180 L 动感型运动版",//车型
            "last_update": "2018-02-22 17:50:12",//线索最后跟新时间
            "last_message": "赖店长关闭线索！",//线索最后跟新状态
            "clue_source": "",//线索来源 'in-store','wechat','activity','expansion'
            "thread_status": "closed" //当前线索状态
        }
        // ......
    ]
}
```

response: error

```JSON
{
    "result":"fail",
    "message":""
}
```



### 3、实名认证图片上传

post-request: /v1/:client/customs/auth/photo

```json
{
    "token":"",
    "wxxid":"",
    "credit_register_id":"",	// if has
    "custom_unionid":"",
    "image_for":"",			// id_card / driver_license / bank_card / application_form
    "file":""
}
```

response: success

```json
{
  "result":"ok",
  "credit_register_id":""
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



### 4、实名认证申请

 post-request: /v1/xapp/customs/auth/apply

```json
{
    "credit_info_id":"",//信用登记_id(存在跟新,不存在为添加) 
    "wxxid":"",
    "custom_unionid":"",
    "name":"",
    "phone":"",
    "id_card_no":"",
    "bank_card_no":"",
    "id_card_photo":"",
    "driver_license_photo":"",
    "bank_card_photo":"",
    "mcb_id_card_photo":"",
    "mcb_driver_license_photo":"",
    "mcb_bank_card_photo":"",
    "other_photo_1":"",
    "other_photo_2":"",
    "other_photo_3":"",
    "other_photo_4":"",
    "other_photo_5":"",
    "approved":"",//批准通过 0否,发送验证码 1是,不发送验证码
    "code":""//短信验证码
}
```

response: success

```json
{
  "result":"ok"
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



###5、实名认证记录

 get-request: /v1/:client/customs/auth/history

```json
{
  "token":"",
  "wxxid":"",
  "custom_unionid":""
}
```

response: success

```json
{
  "result":"ok",
  "wxxid":"",
  "custom_unionid":""
  "credit_register_id":"",
  "name":"",
  "phone":"",
  "id_card_no":"",
  "bank_card_no":"",
  "id_card_photo":"",
  "bank_card_photo":"",
  "driver_license_photo":"",
  "application_form_photo":""
}
```

response: no-record

```json
{
  "result":"no-data"
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



### 6、实名认证确认

 post-request: /v1/xapp/customs/auth/affirm

```json
{
  "token":"",
  "credit_register_id":"",
}
```

response: success

```json
{
  "result":"ok"
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```

### 7、客户详情

get-request: /v1/:client/customs/:thread_id

```json
{
  "token":"",
  "sales_id":"",
  "thread_id":""
}
```

response: success

```json
{
    "result":"ok",
    "id":"",
    "sales_id": 128,
    "custom_unionid": "09c65515aecd0e3c506d4e7e0e5c7632",
    "name": "周杰伦",
    "avatar": null,
    "phone": "18628195054",
    "schema_id": 410,
    "status": "living",
    "sex": null,//性别 0：女，1男
    "age": null,//年级
    "marrige_info": null,//C:已婚有子女,M:已婚无子女,S:未婚,W:丧偶,D:离异
    "fixed_phone": "028-65983265",//固定电话
    "resident_addr": "",//居住地址
    "driver_license": "",//驾驶证号码
    "driver_type": null,//准驾车型A1/A2/A3/B1/B2/C1/C2/C3/C4/D/E/FM/N/P
    "company_name": "",//单位名称
    "company_addr": "",//单位地址
    "company_phone": "",//单位电话
    "company_post": "",//公司职务
    "income_after_tax": "0.00",//税后月工资
    "purpose": "wy",//网约车(wy)/家用(jy)/企业租赁(qyzl)/其他(qt)/
    "use_city": "北京",//用车城市
    "nation": "1",//民族
    "model_name": "2017款 奥迪A3 Limousine 35 TFSI 时尚型",
    "demand": "",//客户需求
    "create_time": "2018-02-23 14:06:09",
    "shop_name":"",//店铺名称
    "sales_name":"",//销售名称
    "sales_phone":"",//销售电话
    "is_realname_audited": true,//是否实名认证
    "intentional_vehicle":{
        "model_id":1128957,
        "full_name":"2017款 奥迪A3 Limousine 35 TFSI 时尚型"
    },
    "audit_notice":{
        "audit_id": 38,
        "result": "pass",
        "reason": "测试环境信审驳回测试5",
        "message": "审核通过！",
        "show_tips": 1
    },
    "credit_info": {
        "credit_info_id": 827,
        "name": "蒲贤春",
        "phone": "18628195054",
        "bank_card_no": "6212264402060977224",
        "id_card_no": "511502198601252295",
        "approved": 0,//1 表批准通过
        "mcb_id_card_photo": null,//铭车绑身份证正面
        "mcb_id_card_back_photo": null,//身份证反面
        "mcb_bank_card_photo": null,//银行卡照片
        "mcb_driver_license_photo": null,//驾照
        "mcb_residence_permit_photo": null,//居住证照片
        "mcb_credit_report_photo": null,//征信报告
        "mcb_bank_water_photo_1": null,//银行流水
        "mcb_bank_water_photo_2": null,//银行流水
        "mcb_bank_water_photo_3": null,//银行流水
        "bank_addr": "",//银行所在地
        "bank_name": "",//银行名称
        "bank_sub_name": ""//银行代扣用开户支行名称
    },
    "follow_up_records": [
        {
            "id": 661,
            "sales_id": 128,
            "name": "赖店长",
            "avatar": "https://wx.qlogo.cn/mmopen/vi_32/IBK29XEnJYhAGe13DVEibUXhYib1ib8WrRnwWI8QCUX4lu2ibFC1bamrhvdvicncb0lkNHZfibvicWPzJicGHdGheFcUicQ/0",
            "create_time": "2018-03-09 09:50:08",
            "method": "ex-schema",
            "intention_level": "",
            "message": "切换意向车型为：2018款 奔驰C级 C 180 L 动感型运动版"
        }
        //......
    ],
    "contacts": [
        {
            "id": 26,
            "type": 1,//1:联系人 2:共同承租人 3:担保人
            "contact_rela": "ES",//MA(配偶)/PA(父母)/BR(兄弟)/SI(姐妹)/ES(其他)
            "contact_name": "12313",//联系人姓名
            "contact_mobile": "1312",//联系人手机号
            "contact_idno": "123231",//联系人证件号码
            "contact_addr": "",//联系人地址
            "contact_bank_card_no": "1323",//银行卡号
            "thread_id": 570,
            "bank_card_photo": null,
            "id_card_photo": null,
            "id_card_back_photo": null,
            "driver_license_photo": null,
            "residence_permit_photo": null,
            "credit_report_photo": null,
            "bank_water_photo_1": null,
            "bank_water_photo_2": null,
            "bank_water_photo_3": null,
            "mcb_id_card_photo": null,
            "mcb_id_card_back_photo": null,
            "mcb_bank_card_photo": null,
            "mcb_driver_license_photo": null,
            "mcb_residence_permit_photo": null,
            "mcb_credit_report_photo": null,
            "mcb_bank_water_photo_1": null,
            "mcb_bank_water_photo_2": null,
            "mcb_bank_water_photo_3": null
        }
    ],
    "schemas_status": { //当前翻案状态
        "is_schema_computed": 1, //是否计算(产生首付)
        "is_audit": 1, //是否提交审核
        "is_auditing": 1, //是否在审核中
        "not_pass_reason": "",//驳回提示
        "is_order": 0,//是否产生订单(审核通过产生,失败没有)
        "order_no": "",//订单号
        "order_status": ""
        //订单状态
        //审核通过（待收服务费）	audit_pass
        //待收首付（收到服务费）	wait_first_payment
        //待采车				wait_purchasing
        //待付运（待发车）		wait_shipment
        //运输中				in_transit
        //待交车				wait_handover
        //交易完成				deal
        //交易关闭				closed
    }
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```

### 8、客户图片上传(梦想车)

 post-request: /v1/:client/customs/auth/upload_credit_pic

```json
{
    "file":"",//必填 图片文件
    "type_name":"",//必填  类型名称:bank_card_photo,id_card_photo,id_card_back_photo,driver_license_photo,residence_permit_photo,credit_report_photo,bank_water_photo_1,bank_water_photo_2,bank_water_photo_3
    "audit_schemas_id":"", //必填 审核方案 id 
    "credit_info_id":""//非必填 信用登记 id (非存在的情况下自动更新到数据库)
}
```

response: success

```json
{
    "result": "ok",
    "bank_card_photo": "\\uploads\\11\\bank_card_photo\\2018-02-23\\6a0e35a34afb87406b8001b6a3a03409.jpg",
    "mcb_bank_card_photo": ""
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



### 8、手动添加客户

post-request: /v1/xapp/customs

```json
{
	"token":"0615f6047f7fc12ebfa953d5bf7bc03d",
	"wxxid":"11",
	"name":"张三",
	"phone":"13000000000",
    "sales_id":"",
  	"shop_id":"22",
	"model_id":"30452",
	"model_name":"2016款 奥迪A3 Sportback 35 TFSI 进取型",
	"demand":"想买车的很",
    "clue_source":'in-store' //'in-store','wechat','activity','expansion'   
}
```

response: success

```json
{
    "result": "ok",
  	"thread_id":"106"
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



### 9、修改客户补充资料

 post-request: /v1/op/customs/:thread_id

```json
{
    "thread_id":"",
    "name":"", 
    "phone":"",   
    "schema_id":"",
    "sex": null,//性别 0：女，1男
    "age": null,//年级
    "marrige_info": null,//C:已婚有子女,M:已婚无子女,S:未婚,W:丧偶,D:离异
    "fixed_phone": "",//固定电话
    "resident_addr": "",//居住地址
    "driver_license": "",//驾驶证号码
    "driver_type": null,//准驾车型A1/A2/A3/B1/B2/C1/C2/C3
    "company_name": "",//单位名称
    "company_addr": "",//单位地址
    "company_phone": "",//单位电话
    "company_post": "",//公司职务
    "income_after_tax": "0.00",//税后月工资
    "purpose": "",//网约车(wy)/家用(jy)/企业租赁(qyzl)/其他(qt)/
    "use_city": "",//用车城市
    "nation": "01",//民族 
    "credit_info": {
        "credit_info_id": "",
        "name": "",
        "phone": "",
        "bank_card_no": "",
        "id_card_no": "", 
        "id_card_photo": null,//身份证正面
        "id_card_back_photo": null,//身份证反面
        "bank_card_photo": null,//银行卡照片
        "driver_license_photo": null,//驾照
        "residence_permit_photo": null,//居住证照片
        "credit_report_photo": null,//征信报告
        "bank_water_photo_1": null,//银行流水
        "bank_water_photo_2": null,//银行流水
        "bank_water_photo_3": null,//银行流水
        
        "mcb_id_card_photo": null,//铭车绑身份证正面
        "mcb_id_card_back_photo": null,//身份证反面
        "mcb_bank_card_photo": null,//银行卡照片
        "mcb_driver_license_photo": null,//驾照
        "mcb_residence_permit_photo": null,//居住证照片
        "mcb_credit_report_photo": null,//征信报告
        "mcb_bank_water_photo_1": null,//银行流水
        "mcb_bank_water_photo_2": null,//银行流水
        "mcb_bank_water_photo_3": null,//银行流水
        "bank_addr": "",//银行所在地
        "bank_name": "",//银行名称
        "bank_sub_name": ""//银行代扣用开户支行名称
    },
    "contacts":[
        {
            "type":1,//1:联系人 2:共同承租人 3:担保人
            "contact_rela":"",//MA(配偶)/PA(父母)/BR(兄弟)/SI(姐妹)/ES(其他)
            "contact_name":"",//联系人姓名
            "contact_mobile":"",//联系人手机号
            "contact_idno":"",//联系人证件号码 
            "contact_bank_card_no":"",//银行卡号
        },
        {
            "type":2,//1:联系人 2:共同承租人 3:担保人
            "contact_rela":"",//MA(配偶)/PA(父母)/BR(兄弟)/SI(姐妹)/ES(其他)
            "contact_name":"",//联系人姓名
            "contact_mobile":"",//联系人手机号
            "contact_idno":"",//联系人证件号码 
            "contact_bank_card_no":"",//银行卡号
             "id_card_photo": null,//身份证正面
            "id_card_back_photo": null,//身份证反面
            "bank_card_photo": null,//银行卡照片
            "driver_license_photo": null,//驾照
            "residence_permit_photo": null,//居住证照片
            "credit_report_photo": null,//征信报告
            "bank_water_photo_1": null,//银行流水
            "bank_water_photo_2": null,//银行流水
            "bank_water_photo_3": null,//银行流水
            
            "mcb_id_card_photo": null,//铭车绑身份证正面
            "mcb_id_card_back_photo": null,//身份证反面
            "mcb_bank_card_photo": null,//银行卡照片
            "mcb_driver_license_photo": null,//驾照
            "mcb_residence_permit_photo": null,//居住证照片
            "mcb_credit_report_photo": null,//征信报告
            "mcb_bank_water_photo_1": null,//银行流水
            "mcb_bank_water_photo_2": null,//银行流水
            "mcb_bank_water_photo_3": null,//银行流水
        }
    ]
}
```

response: success

```json
{
    "result": "ok"
}
```

response: error

```json
{
    "result":"fail",
    "message":""
}
```





## 九、方案

### 1、方案列表

get-request: :version/:client/schemas

```json
{
    "model_name_like":"",
    "thread_id":""
}
```

response: success

```json
{
    "result": "ok",
    "meta": {
        "page": 1,
        "size": 20,
        "total": 17
    },
    "models": [
        {
            "id": 436,
            "thread_id": "569",
            "is_current": 0,
            "model_id": "1134870",
            "model_price": "0",
            "market_price": "0",
            "first_payment": "0",
            "update_time": "2018-03-13 17:15:22",
            "month_supply_1st_year": "0",
            "model_name": "2018款 奔驰C级 C 180 L 动感型运动版",
            "series_pic": "http://seriespic.che300.com/10d85d2cf3091e4a9083103dd0557157",
            "brand_name": "奔驰",
            "series_name": "奔驰C级"
        }
        //......
    ]
  
}
```

response: error

```json
{
    "result":"fail",
    "message":""
}
```

### 1、提交方案审核

post-request: /v1/xapp/schemas/:schema_id/audits/apply

```json
{
    "wxxid":"",
    "sales_id":"",
    "thread_id":"",
    "credit_info_id":"",
    "schema_id":""
}
```

response: success

```json
{
  "result":"ok"
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



### 2、方案详情

get-request: /v1/:client/schemas/:schema_id

```json
{
  "token":"",
  "schema_id":""
}
```

response: success

```json
{
  "result":"ok",
  "thread_id":"",                         	// 关联的线索ID
  "vehicle":{
    "brand":"",								// 品牌
    "serial":"",							// 车系
    "model_id":"",							// 车型ID
    "model_name":"",						// 车型名
    "seat":"",								// 座位数
    "liter":"",								// 排量
    "model_price":"",						// 指导价
    "market_price":"",						// 采购行情价
    "logo":""								// 车型图片
  },
   "sales": {
        "staff_id": 44,						//销售id
        "staff_name": "曾小小",			  //销售名称
        "avatar": "",					    //头像
        "phone": "18111674220",             //手机号
        "shop_name": "奔腾一汽"				 //店铺名称
    },
  "schema":{
    "settled_city":"",                    	// 落户地
    "invoice_type":"",						// 经销商开票类型
    "invoice_price":"",						// 经销商开票价
    "settled_invoice_price":"",				// 最终落户发票价
    
    "first_payment":"",                   	// 首付
    "retainage":"",                       	// 一年后的尾款
    "retainage_of_evaluation":"",           // 一年后的尾款评估值

    // 采购附加费加融，除下列项外，还要计算：实际销售价超过最终落户票的金额部分
    
    "profit_financing":"",                	// 经销商利润加融
    "freight":"",                         	// 运费
    "freight_invoice":"",                 	// 运费发票
    "decoration":"", 	                	// 附加装饰费
    "decoration_invoice":"",              	// 装饰费发票
    
    "financial_cost":"",                  	// 财务成本
    
    "purchase_tax":"",                    	// 购置税
    "vav_tax":"",                         	// 车船税
    "strong_insurance":"",                	// 交强险
    "commercial_insurance":"",
    
    // 其它附加费加融
    
    "gps_installation_fee":"",            	// GPS安装费
    "etc_fee":"",                         	// ETC费用
    "loss_contact_insurance":"",          	// 失联险
    
    // 运营成本费加融
    
    "reserve_profit":"",                  	// 预留利润
    "vehicle_license_regist":"",            // 上牌费，不用于显示给销售的上牌费
    "open_shop_subsidy":"",               	// 建店补贴
    "marketing_reward":"",                	// 营销奖励
    
    "financing_addition":"",               	// 新增加融（优化月供）
    
    // 合计项
    
    "buying_saling_fee_addition":"",		// 采购附加费
    "other_fee_addition":"",				// 其它附加费
    "operation_fee_addition":"",			// 运营成本附加费
    "buying_selling_tax":"",              	// 进销税费成本加融：自动计算

    // 校验
    
    "vehicle_price_validate":"",			// 裸车价校验结果
    "vehicle_price_add_space":"",			// 裸车价可提高空间

    "insurance_validate":"",				// 保险校验结果
    "insurance_diff":"",					// 差额

    "financing_validate":"",				// 加融校验结果
    "financing_diff":"",					// 差额

    "financing_addition_validate":"",		// 新增加融校验结果
    "financing_addition_diff":"",			// 差额

    "month_supply_1st_year":"",				// 首年月供
    "gross_profit":"",						// 毛利润
    
    "need_financing_price":"",				// 期望融资
    "total_financing_price_in_limit":"",	// 限制内容融资额
    "month_supply_1st_year":""				// 首年月供
    
    // 杂项
    
    "insurance_profit":"",					// 保险收益
    "services_fee":"",                      // 线下服务费
	"fee_total_for_show":"",                // 方案购车总额
	"financing_total_for_show":"",          // 方案融资总额
	"interest_total_for_show":"",           // 48期利息总额
	"rate_for_show":"",                     // 48期结算利率（月）
	"rate_include_profit_for_show":"",      // 加融后显示利率（月）
	"rate_addition_for_show":"",            // 利率提高
    "vehicle_license_regist":""				// 显示给车商看到的上牌服务费，不同于真正计算的上牌服务费
  }
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



### 3、方案分期计算

get-request: /v1/:client/schemas/:schema_id/plan

```json
{
  "token":"",
  "schema_id":"",
  "first_payment":"",
  "retainage":"",
  "last_adjust_factor":"",				// first_payment / retainage
  "average_monthly_supply_phase":"36"
}
```

response normal:

```json
{
  "result":"ok",
  "first_payment":"",
  "retainage":"";
  "retainage_range":["<min>", "<max>"],
  "month_supply_1st_year":"",
  "month_supply_retainage_36m":"",
  "month_supply_retainage_48m":""
}
```

response error:

```json
{
  "result":"fail",
  "message":""
}
```



### 4、添加或更新方案

post-request: /v1/:client/schemas

```json
{
  "token":"",
  "wxxid":"",
  "for_validate":"",					// 1: for price validate, otherwise for upsert
  "sales_id":"",
  "thread_id":"",
  "schema_id":"", 						// just set it when update
  "is_current":"",

  "model_id":"",						// 车型ID
  
  "settled_city":"",					// 落户地
  "model_price":"",						// 指导价
  "market_price":"",					// 采购行情价
  
  "invoice_type":"",					// 经销商开票类型
  "invoice_price":"",					// 经销商开票价
  
  "profit_financing":"",				// 经销商利润加融
  
  "freight":"",							// 运费
  "freight_invoice":"",					// 运费发票
  "decoration":"",						// 装饰费
  "decoration_invoice":"",				// 装饰费发票
  
  "purchase_tax":"",                  	// 购置税
  "vav_tax":"",                       	// 车船税
  "strong_insurance":"",              	// 交强险
  "commercial_insurance":"",			// 商业险

  "first_payment":"",					// 首付
  "retainage":"",						// 尾款
  "average_month_supply_phase"			// 平均月供的尾款期数
}
```

response: success

```json
{
  "result":"ok",
  "schema_detail":{
  
    "id":"",
    
    "settled_city":"",                    	// 落户地

    "invoice_type":"",						// 经销商开票类型
    "invoice_price":"",						// 经销商开票价
    "settled_invoice_price":"",				// 最终落户发票价
    
    "first_payment":"",                   	// 首付
    "retainage":"",                       	// 一年后的尾款
    
    // 采购附加费加融，除下列项外，还要计算：实际销售价超过最终落户票的金额部分
    
    "profit_financing":"",                	// 经销商利润加融
    "freight":"",                         	// 运费
    "freight_invoice":"",                 	// 运费发票
    "decoration":"", 	                	// 附加装饰费
    "decoration_invoice":"",              	// 装饰费发票
    
    "financial_cost":"",                  	// 财务成本
    
    "purchase_tax":"",                    	// 购置税
    "vav_tax":"",                         	// 车船税
    "strong_insurance":"",                	// 交强险
    "commercial_insurance":"",
    
    // 其它附加费加融
    
    "gps_installation_fee":"",            	// GPS安装费
    "etc_fee":"",                         	// ETC费用
    "loss_contact_insurance":"",          	// 失联险
    
    // 运营成本费加融
    
    "reserve_profit":"",                  	// 预留利润
    "vehicle_license_regist":"",            // 上牌费，不同于直接显示给车商的费用
    "open_shop_subsidy":"",               	// 建店补贴
    "marketing_reward":"",                	// 营销奖励
    
    "financing_addition":"",               	// 新增加融（优化月供）
    
    // 合计项
    
    "buying_saling_fee_addition":"",		// 采购附加费
    "other_fee_addition":"",				// 其它附加费
    "operation_fee_addition":"",			// 运营成本附加费
    "buying_selling_tax":"",              	// 进销税费成本加融：自动计算

    // 校验
    
    "vehicle_price_validate":"",			// 裸车价校验结果
    "vehicle_price_add_space":"",			// 裸车价可提高空间

    "insurance_validate":"",				// 保险校验结果
    "insurance_diff":"",					// 差额

    "financing_validate":"",				// 加融校验结果
    "financing_diff":"",					// 差额

    "financing_addition_validate":"",		// 新增加融校验结果
    "financing_addition_diff":"",			// 差额

    "month_supply_1st_year":"",				// 首年月供
    "gross_profit":"",						// 毛利润
    
    "need_financing_price":"",				// 期望融资
    "total_financing_price_in_limit":"",	// 限制内容融资额
    "month_supply_1st_year":""				// 首年月供
        
    // 杂项
    
    "insurance_profit":"",					// 保险收益
    "services_fee":"",                      // 线下服务费
	"fee_total_for_show":"",                // 方案购车总额
	"financing_total_for_show":"",          // 方案融资总额
	"interest_total_for_show":"",           // 48期利息总额
	"rate_for_show":"",                     // 48期结算利率（月）
	"rate_include_profit_for_show":"",      // 加融后显示利率（月）
	"rate_addition_for_show":"",            // 利率提高
    "vehicle_license_regist":""				// 显示给车商看到的上牌服务费，不同于真正计算的上牌服务费
  }
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



### 5、删除方案

delete-request: /v1/:client/schemas/:schema_id

```json
{
  "token":"",
  "staff_id":"",
  "thread_id":"",
  "schema_id":""
}
```

response: success

```json
{
  "result":"ok"
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```

### 6、获取审核详情

get-request:  /v1/:client/schemas/audited/:id

```json
{
	"id":"1"
}
```

response: success

```json
{
    "result": "ok",
    "wxxid": 11,
    "shop_name": "奔腾一汽",
    "sales_name": "曾小小",
    "entity_name": "啊啊啊",//合作商名称
    "sales_phone": "18111674220",
    "custom_unionid": "6",
    "thread_id": 99,
    "schemas_id": 79,
    "credit_info_id": 48,
    "submit_time": "2018-01-08 16:36:03",
    "status":"",//auditing_1st'一审,'auditing_2nd'二审,'pass'通过,'refuse'直拒,'reject'驳回
    "not_pass_reason":"",//反馈信息
    "for_review_time":"",//送审时间
    "last_update":""//最后更新时间（反馈时间）
}
```

response: error

```json
{
  	"result":"fail",
  	"message":""
}
```



### 7、获取审核列表

get-request:  /v1/:client/schemas/audited

```json
{
	"token":"1f51463912691b80032a38d9d6ba0063",
	"page":"1",
  	"size":"20",
  	"status":"",  // auditing_1st / auditing_2nd / pass / reject
	"wxxid":"11",
	"shop_id":"",
	"keyword":"",  //销售人员名称/客户名称/渠道名
    "agency_id":""，//代理商id；无此字段或者为0,表示全部
}
```

response: success

```json
{
    "result": "ok",
    "meta": {
        "page": "1",
        "size": 20,
        "total": 5
    },
    "models": [
        {
            "id": 15,
            "submit_time": "2018-01-16 18:30:11",
            "status": "prepare",
            "thread_name": "张小凡",
            "thread_phone": "18200321768",
            "model_name": "2017款 奔驰GLA级 GLA200 动感型",
            "operator_name": "新江啼",
            "shop_name": "奔腾一汽",
            "first_payment": "27200",
            "month_supply_1st_year": "9739",
            "status_name": "待审核",
            "sales_name":"",//销售姓名
        },
	......
    ]
}
```

response: error

```json
{
  	"result":"fail",
  	"message":""
}
```

### 8、修改审核状态(一审驳回)

post-request:  /v1/:client/schemas/audited/:id

```json
{
    "id":"1",
    "refuse_reason":"" //驳回消息
}
```

response: success

```json
{
  "result": "ok"
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```

### 9、梦想车二审回调处理接口

post-request: /v1/:client/schemas/audited/callback

```json
{
	"audit_schema_id":"9",
	"status":"pass" //pass通过 refuse拒绝
}
```

response: success

```json
{
    "result": "ok"
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



### 10、额外利润配置查询

get-request: /v1/:client/profit_financing

```json
{
	"shop_id":""
}
```

response: success

```json
{
    "result": "ok",
    "price_less_10w":"",
    "price_less_20w":"",
    "price_less_30w":"",
    "price_over_30w":""
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```

### 11、额外利润配置修改

put-request: /v1/:client/profit_financing

```json
{
	"shop_id":""
    "price_less_10w":"",
    "price_less_20w":"",
    "price_less_30w":"",
    "price_over_30w":""
}
```

response: success

```json
{
    "result": "ok"
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```


## 十、消息

###1、未读消息条数

get-request: /v1/:xapp/messages/unread

```json
{
  "token":"",
  "staff_id":""
}
```

response: success

````json
{
  "result":"ok",
  "amount":10
}
````

response: error

```json
{
  "result":"fail",
  "message":""
}
```

### 2、消息列表

get-request: /v1/:client/messages

```json
{
    "staff_id":"",
    "size":10,
    "page":0
}
```

response: success

```json
{
    "result": "ok",
    "meta": {
        "page": 1,
        "size": 10,
        "total": 23
    },
    "models": [
        {
            "id": 56,
            "sender": "赖店长",
            "sender_avatar": "https://wx.qlogo.cn/mmopen/vi_32/IBK29XEnJYhAGe13DVEibUXhYib1ib8WrRnwWI8QCUX4lu2ibFC1bamrhvdvicncb0lkNHZfibvicWPzJicGHdGheFcUicQ/0",
            "title": "实名认证通过",
            "message": "你的客户哈哈，已通过实名认证！",
            "is_new": 1,
            "create_time": "2018-03-10 13:48:50"
        }
      //......
    ]
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



### 3、删除消息

delete-request: /v1/:client/messages/:id

```json
{
  "token":""，
  "message_ids":[10,145],
  "staff_id":40
}
```

response: success

```json
{
  "result":"ok"
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



### 4、标记消息已读状态

post-request: /v1/xapp/messages/mark

```json
{
  "token":"",
  "id":433,
  "staff_id":40
}
```

response: success

```json
{
  "result":"ok"
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



## 十一、车型

### 1、品牌列表

get-request: /v1/:client/vehicles/brands

```json
{
  "token":"",
  "hot":""
}
```

response normal:

```json
{
  "result":"ok",
  "brands":[
    {
      "id":"",
      "name":"",
      "logo":"",
      "letter_head":""
    },
    {
      "...":"..."
    }
  ]
}
```

response error:

```json
{
  "result":"fail",
  "message":""
}
```



### 2、车系列表

get-request: /v1/:client/vehicles/serials

```json
{
  "token":"",
  "brand_id":""
}
```

response normal:

```json
{
  "result":"ok",
  "groups":[
    {
      "id":"",
      "name":"",
      "letter_head":"",
      "serials":[
        {
          "id":"",
          "name":"",
          "letter_head":""
        },
        {
          "...":"..."
        }
      ]
    },
    {
      "...":"..."
    }
  ]
}
```

response error:

```json
{
  "result":"fail",
  "message":""
}
```



### 3、车型信息

get-request: /v1/:client/vehicles/model

```json
{
  "token":"",
  "model_id":"",
  "city":""			// just for local price
}
```

response normal:

```json
{
  "result":"ok",
  "id":"",
  "brand":"",
  "serial":"",
  "seriel_image":"",                      // 车系图片
  "model_name":"",
  "liter":"",
  "gear":"",
  "model_price":"",
  "model_year":"",
  "in_sale_years":["<from-year>","<to-year>"],
  "discharge_standard":"",              // 排放标准
  "seat_number":"",
  "market_price":"",
  "purchase_tax":"",					// 购置税
  "vav_tax":"",							// 车船税
  "strong_insurance":"",				// 交强险
  "retainage_of_evaluation":""			// 1年后的估算残值
}
```

response error:

```json
{
  "result":"fail",
  "message":""
}
```



### 4、车型列表

get-request: /v1/:client/vehicles/models

```json
{
  "token":"",
  "serial_id":"",
  "liter":"",
  "gear":""
}
```

response normal:

```json
{
	"result":"ok",
	"year_groups":[
		{
			"year":"2017",
			"models":[
				{
					"id":"",
					"model_name":"",
					"model_price":"",
					"gear_type":"",
					"liter":""
				},
				{
					"...":""
				}
			]
		},
		{
		"...":""
		}
	]
}
```

response error:

```json
{
  "result":"fail",
  "message":""
}
```



### 5、车型参数 

get-request: /v1/:client/vehicles/params

```json
{
  "token":"",
  "model_id":""
}
```

response normal:

```json
{
  "result":"ok",
  "params": {
    "基本参数":{
      "最高车速km/h":"217",
      "厂商":"奥迪",
      "...":"..."
    },
    "...":{
      "...":"..."
    }
  }
}
```

response error:

```json
{
  "result":"fail",
  "message":""
}
```



## 十二、订单

###1、订单列表(op)

get-request: /v1/op/orders

```json
{
    "agency_id":"",//代理商id
    "shop_id":"",//店铺id
	"page":"",
	"size":"",
    "start_time":"",//开始时间 默认0000-00-00 00:00:00
    "end_time":"",//结束时间  默认当前时间
  	"keyword":"", //店铺名称 汽车名称 客户姓名 客户电话
  	"order":"",//排序字段
  	"sort":"",//asc:升序；desc:降序
    "status":""
    //状态
    //审核通过（待收服务费）	audit_pass
    //待收首付（收到服务费）	wait_first_payment
    //待采车				wait_purchasing
    //待付运（待发车）		wait_shipment
    //运输中				in_transit
    //待交车				wait_handover
    //交易完成				deal
    //交易关闭				closed
  
}
```

response: success

```json
{
    "result": "ok",
    "meta": {
        "page": 1,
        "size": 20,
        "total": 2
    },
    "models": [
        {
            "id": 28,
            "wxxid": 37,
            "shop_id": 91,
            "sales_id": 128,
            "thread_id": 570,
            "audit_schema_id": 38,
            "wxapp_name": "猫图梦享车",
            "shop_name": "北京第一店",
            "model_name": "2017款 卡罗拉 改款 1.2T 手动GL",
            "first_payment": "11000",
            "month_supply_1st_year": "4981",
            "invoice_price": "90000",
            "sales_name": "赖店长",
            "sales_phone": "18628280866",
            "thread_name": "周杰伦",
            "thread_phone": "18313132323",
            "create_time": "2018-02-26 10:00:20",
            "service_charge_accept": 0,
            "service_charge_accept_time": null,
            "first_payment_accept": 0,
            "first_payment_accept_time": null,
            "thread_avatar": null
        }
		//......
    ]
}
```

response: error

```json
{
    "result":"fail",
    "message":""
}
```

###2、订单详情(op)

get-request: :version/:client/orders/:id

```json
{

}
```

response: success

```json
{
    "result": "ok",
    "id": 32,
    "order_no": "20180223685380013187",
    "wxxid": 37,
    "shop_id": 91,
    "sales_id": 128,
    "thread_id": 570,
    "agency_id": 16,
    "model_id": 1128993,
    "audit_schema_id": 38,
    "wxapp_name": "",
    "agency_name": "士大夫撒噶56",
    "shop_name": "北京第一店",
    "shop_master_name": "赖店长",
    "shop_master_phone": "18628280866",
    "model_series_pic": "http://seriespic.che300.com/989d03822cc1905a62eac0718277f3fc",
    "model_name": "2017款 卡罗拉 改款 1.2T 手动GL",
    "model_price": "109800",
    "invoice_price": "90000",
    "first_payment": "11000",
    "retainage": "79400",
    "month_supply_1st_year": "4981",
    "month_supply_retainage_36m": "2714",
    "month_supply_retainage_48m": "2170",
    "sales_name": "赖店长",
    "sales_phone": "18628280866",
    "thread_name": "周杰伦",
    "thread_phone": "18628195054",
    "id_card_no": "511502198601252295",
    "bank_card_no": "6212264402060977224",
    "create_time": "2018-03-08 15:01:23",
    "service_charge_accept": 0,
    "service_charge_accept_time": null,
    "first_payment_accept": 0,
    "first_payment_accept_time": null,
    "last_update": null,
    "status": "audit_pass"
}
```

response: error

```json
{
    "result":"fail",
    "message":""
}
```
###3、修改订单状态

post-request: :version/:client/orders/:id/status

```json
{
    "id":"12",
    "status":""
    //状态
    //审核通过（待收服务费）	audit_pass
    //待收首付（收到服务费）	wait_first_payment
    //待采车				wait_purchasing
    //待付运（待发车）		wait_shipment
    //运输中				in_transit
    //待交车				wait_handover
    //交易完成				deal
    //交易关闭				closed
}
```

response: success

```json
{
    "result": "ok"
}
```

response: error

```json
{
    "result":"fail",
    "message":""
}
```


## 十三、后台用户

### 1、列表

get-request: /v1/op/users

```json
{
    "type":"", //supermanager  manager
    "page":"",
    "size":"",
    "staus":""
}
```

response: success

```json
{
    "result": "ok",
    "meta": {
        "page": 1,
        "size": 20,
        "total": 2
    },
    "models": [
        {
            "id": 4,
            "username": "test",
            "phone": "0",
            "base_access": 1,
            "schema_audit": 0,
            "user_management": 0,
            "order_management": 0,
            "storage_management": 0,
            "status": "enable"
        }
   		//.......
    ]
}
```

response: error

```json
{
    "result":"fail",
    "message":""
}
```

### 2、详情

get-request: /v1/op/users/:id

```json
{
    "token":"",
    "id":""
}
```

response: success

```json
{
    "result": "ok",
    "id": 1,
    "username": "admin",//账号（原手机号）
    "type": "manager",
    "nickname":"",//昵称    
    "base_access": 1,
    "shop_management": 1,
    "schema_management": 1,
    "order_management": 1,
    "storage_management": 1
}
```

response: error

```json
{
    "result":"fail",
    "message":""
}
```

### 3、添加操作员

post-request: /v1/op/users

```json
{
    "phone":"",//注册手机号 必填 唯一
    "type":"",//账号类型 manager:后台管理员,agency:代理商管理员
    "username":"",//用户名 唯一 
    "password":"",//电话后6位 MD5 加密后
    "contact_name":"",//联系人名称
    "entity_name":"",//实体名称
    "address":"",//地区
    "base_access":0,//基础权限
    "shop_management":1,//店铺权限
    "schema_management":1,//方案权限
    "user_management":1,//用户管理
    "order_management":1,//订单管理
    "storage_management":0,//仓库管理
    "status":"" //enable 启用(默认)   disable 关闭 
}
```

response: success

```json
{
    "result": "ok"
}
```

response: error

```json
{
    "result":"fail",
    "message":""
}
```

### 4、修改操作员

put-request: /v1/op/users

```json
{
    "id":"22"
    "phone":"",//注册手机号 唯一
    "type":"",//账号类型 manager:后台管理员,agency:代理商管理员
    "username":"",//用户名 唯一 
    "password":"",//电话后6位 MD5 加密后
    "contact_name":"",//联系人名称
    "entity_name":"",//实体名称
    "address":"",//地区
    "base_access":0,//基础权限
    "shop_management":1,//店铺权限
    "schema_management":1,//方案权限
    "user_management":1,//用户管理
    "order_management":1,//订单管理
    "storage_management":0,//仓库管理
    "status":"" //enable 启用(默认)   disable 关闭 
}
```

response: success

```json
{
    "result": "ok"
}
```

response: error

```json
{
    "result":"fail",
    "message":""
}
```

### 5、删除操作员

delete-request: /v1/op/users/:id

```json
{
  "id":""
}
```

response: success

```json
{
  "result":"ok"
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```

### 6、修改/重置密码

post-request: /v1/op/modify_password

```json
{
	"id":23,
	"require_reset":1,	//0修改密码 1重置密码
	"old_password":"4401de33b7ff32692b7e6cf9f68fbab0",
	"new_password":"e10adc3949ba59abbe56e057f20f883e"
}
```

response: success

```json
{
    "result":"ok"
}
```

response: error

```json
{
    "result":"fail",
    "message":""
}
```

## 十四、工具

### 1、开通业务的城市

get-request: /v1/:client/tools/cities

```json
{
  "token":""
}
```

response normal:

```json
{
  "result":"ok",
  "cities":[
    {
      "name":"",
      "letter_head":"",
      "supply_contact":"",
      "supply_contact_phone":""
    },
    {
      "...":"..."
    }
  ]
}
```

response error:

```json
{
  "result":"fail",
  "message":""
}
```



### 2、市场价格

get-request: /v1/:client/tools/price

```json
{
  "token":"",
  "model_id":"",
  "city":""
}
```

response normal:

```json
{
  "result":"ok",
  "market_price": ""
}
```

response error:

```json
{
  "result":"fail",
  "message":""
}
```



### 3、获取微信access_token

post-request: /v1/:client/tools/wechat/token

```json
{
	"token":"03cd0f9bf3fd705731b731af6d063b02"
}
```

response: success

```json
{
    "result": "ok",
    "access_token": "5_AuySGHcNTnChl49VWzbs3bNYGEF-7a7zsf0uL-Z8ny4FJ2IhguM4hq2MDterGJgdNs3DVK8pHL5gq0RJ2s9Ltxy1v3ztIJDDA6M63yEQCH-4zqgNpU2KJhRUBy6RfRT2zvebrewQ9fvmh4zTTRHcAFAHFV"
}
```

response: error

```json
{
  	"result":"fail",
  	"message":""
}
```



### 4、获取小程序二维码

post-request: v1/:client/tools/wechat/qrcode

```json
{
	"token":"03cd0f9bf3fd705731b731af6d063b02",
	"scene":"staff_id=15",
	"page":"pages/index/index"
}
```

response: success

```json
{
    "result": "ok",
    "path": ""
}
```

response: error

```json
{
  	"result":"fail",
  	"message":""
}
```



### 5、发送短信验证码

post-request: v1/:client/tools/smscode

```json
{
	"token":"",
  	"phone":"",
  	"type":"auth" //验证码类型 auth：实名认证等，后续补充
}
```

response: success

```json
{
    "result": "ok",
}
```

response: error

```json
{
  	"result":"fail",
  	"message":""
}
```



### 6、送审

post-request: v1/:client/tools/forreview

```json
{
	"token":"",  	
  	"audit_schemas_id":"" //审核表id
}
```

response: success

```json
{
    "result": "ok",
}
```

response: error

```json
{
  	"result":"fail",
  	"message":""
}
```



### 7、修改金额方案

post-request: v1/:client/tools/financial_plan_info

```json
{
	"token":"",  	
  	"schema_id":"" //方案id
}
```

response: success

```json
{
    "result": "ok",
}
```

response: error

```json
{
  	"result":"fail",
  	"message":""
}
```

### 8、关闭铭车帮订单

post-request: v1/:client/tools/mcb/close_order

```json
{
  "audit_schemas_id":"", //审核方案id
  "reason":"" //关闭原因
}
```

response: success

```json
{
    "result": "ok"
}
```

response: error

```json
{
  	"result":"fail",
  	"message":""
}
```



### 9、运费查询

post-request: version/:client/tools/costs/transportation

old_Route: api/v1.supplies/get_transportation_costs

```json
{
	"token":"03cd0f9bf3fd705731b731af6d063b02",
	"from_city":"成都",
	"to_city":"北京"
}
```

response: success

```json
{
    "result": "ok",
    "base_fee": "800"
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```

### 图片上传






## 十五、跟进

### 1、删除跟进记录

delete-request: v1/xapp/records

```json
{
  "token":"",
  "sales_id":"",
  "thread_id":"",
  "follow_up_id":""
}
```

response: success

```json
{
    "result": "ok",
}
```

response: error

```json
{
  	"result":"fail",
  	"message":""
}
```



### 2、添加跟进记录

post-request:  /v1/xapp/records

```json
{
  "token":"",
  "wxxid":"",
  "sale_id":"",
  "thread_id":"",
  "method":"",
  "intention_level":"",
  "message":"",
  "next_follow_time":""
}
```

response: success

```json
{
    "result": "ok",
}
```

response: error

```json
{
  	"result":"fail",
  	"message":""
}
```


## 十六、合作商

###1、合作商列表

get-request:  /v1/op/applications

```
{
  
}
```

response: success

```json
{
    "result": "ok",
    "data": [
        {
            "wxxid": 9,
            "name": "新江啼筑梦商城"
        },
        {
            "wxxid": 10,
            "name": "test_admin"
        },
      ......
    ]
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



### 2、获取店铺列表

get-request:  /v1/op/applications/shops

```json
{
	"wxxid":"11"
}
```

response: success

```json
{
    "result": "ok",
    "data": [
        {
            "shop_id": 26,
            "name": "总店"
        },
        {
            "shop_id": 27,
            "name": "长安街1号"
        },
    	......
    ]
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



## 十七、代理商

### 1、代理商详情

get-request:  /v1/:client/agencies/:id

```json
{	
  	"id":"",//
}
```

response: success

```json
{
    "result": "ok", 
    "username":"", //手机号
	"entity_name":"", //代理商名
	"contact_name":"", //联系人姓名
	"password:"", //密码
	"address":"", //地区
	"agencie_type":"", //代理商类型 （Individual:个人代理 、city：城市独立代理、direct：直营代理）
    "shops_number":""//店铺数量
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```

### 2、代理商列表

get-request:  /v1/:client/agencies

```json
{
  	"page":"",
  	"size":"",
 	"keyword":"",//姓名，电话
    "order":"",//排序字段
    "sort":""//asc:升序；desc:降序 
}
```

response: success

```json
{
    "result": "ok",
    "meta": {
        "page": 1,
        "size": 20,
        "total": 9
    },
    "models":[
        {
            "id": 17,
            "username": "13566998855", //用户名
            "phone": "13566998855", //电话
            "entity_name": "三大丰富的",//代理商名
            "contact_name": "撒旦法国定是",//联系人姓名
            "address": "成都",//地区
            "agencie_type": "direct",//代理商类型
            "shops_number": 0 //店铺数量(暂无法排序)
        }
        //.....
    ]
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```



### 3、添加代理商

post-request:  /v1/:client/agencies

```json
{
    "phone":"", //手机号(用户名)
    "entity_name":"", //代理商名
    "contact_name":"", //联系人姓名
    "password:"", //密码
    "address":"", //地区
    "agencie_type":"", //代理商类型 （Individual:个人代理 、city：城市独立代理、direct：直营代理）
}
```

response: success

```json
{
    "result": "ok"   
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```

### 4、修改代理商

post-request:  /v1/:client/agencies/:id

```json
{
    "id":""//id
    "phone":"", //手机号
    "entity_name":"", //代理商名
    "contact_name":"", //联系人姓名
    "address":"", //地区
    "agencie_type":"", //代理商类型 （Individual:个人代理 、city：城市独立代理、direct：直营代理）
}

```

response: success

```json
{

    "result": "ok"  
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```

### 5、删除代理商

delete-request:  /v1/:client/agencies/:id

```json
{
    "id":""//id
}
```

response: success

```json
{
    "result": "ok"   
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```

### 6、重置代理商密码

post-request:  /v1/:client/agencies/repassword/:id

```json
{
    "id":""//id
}
```

response: success

```json
{
    "result": "ok"   
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```


## 十八、方案联系人

### 图片上传

post-request:  :version/:client/contacts/pic/upload

```json

{
  "type_name":"bank_card_photo", //图片类型名称
  "audit_schemas_id":38 //审核方案ID
}

```

response: success

```json
{

     "result": "ok",
    "type_name": "bank_card_photo",
    "photo_url": "",
    "mcb_photo_url": ""
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```

## 十九、分类

### 列表

get-request:  :version/:client/categories

```json
{
	"type":"article", //类别  文章article 活动activity
    "page":"",
    "size":""
}
```

response: success

```json
{
    "result": "ok",
    "meta": {
        "page": 1,
        "size": 9999,
        "total": 3
    },
    "models": [
        {
            "id": 30,
            "type": "article",
            "pid": 0,
            "name": "科技资讯",
            "image_url": "",
            "create_time": "2018-03-28 10:34:45"
        }
        //......
    ]
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```

### 详情

get-request:  :version/:client/categories/:id

```json
{
	"id":"30"
}
```

response: success

```json
{
    "result": "ok",
    "id": 30,
    "type": "article",
    "pid": 0,
    "name": "科技资讯",
    "image_url": "",
    "create_time": "2018-03-28 10:34:45"
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```

### 添加

post-request:  :version/:client/categories

```json
{
	"type":"article", //类别  文章article 活动activity
	"pid":0,  //父级id
	"name":"科技资讯", //名称 必填
	"image_url":"" //图片地址
}
```

response: success

```json
{
    "result": "ok"
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```

### 编辑

put-request:  :version/:client/categories/:id

```json
{
	"id":"30",
	"type":"article", //类别  文章article 活动activity
	"pid":0,  //父级id
	"name":"科技资讯", //名称
	"image_url":"" //图片地址
}
```

response: success

```json
{
    "result": "ok"
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```

### 删除

delete-request:  :version/:client/categories

```json
{
	"ids":[20,30,40]
}
```

response: success

```json
{
    "result": "ok"
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```

## 十九、文章

### 列表

get-request:  :version/:client/articles

```json
{
    "category_id":0,//分类id
    "keyword":"设计", // 关键字搜素
	"type":"article", //类别  文章article 活动activity
    "page":"",
    "size":""
}
```

response: success

```json
{
    "result": "ok",
    "meta": {
        "page": 1,
        "size": 20,
        "total": 4
    },
    "models": [
        {
            "id": 41,
            "type": "article",
            "title": "标题",
            "author": "张三",
            "image_url": "",
            "video_url": "",
            "commend": 0,
            "tags": "热门,社会,编程",
            "description": "这是一段描述",
            "content": "正文正文正文正文正文正文正文",
            "start_time": "2018-03-28 17:23:45",
            "end_time": "2019-03-28 17:23:45",
            "create_time": "2018-03-28 17:44:47",
            "update_time": "2018-03-28 17:56:40",
            "is_del": 0,
            "categories": [
                {
                    "id": "30",
                    "name": "科技"
                },
                {
                    "id": "31",
                    "name": "新闻"
                },
                {
                    "id": "32",
                    "name": "运动"
                }
            ]
        }
       //......
    ]
}
```

response: error

```json
{
    "result":"fail",
    "message":""
}
```
### 详情

get-request:  :version/:client/articles/:id

```json
{
	"id":"article" //类别  文章article 活动activity
}
```

response: success

```json
{
    "result": "ok",
    "id": 41,
    "type": "article",
    "title": "标题",
    "author": "张三",
    "image_url": "",
    "video_url": "",
    "commend": 0,
    "tags": "热门,社会,编程",
    "description": "这是一段描述",
    "content": "正文正文正文正文正文正文正文",
    "start_time": "2018-03-28 17:23:45",
    "end_time": "2019-03-28 17:23:45",
    "create_time": "2018-03-28 17:44:47",
    "update_time": "2018-03-28 17:56:40",
    "is_del": 0,
    "categories": [
        {
            "id": "30",
            "name": "科技"
        },
        {
            "id": "31",
            "name": "新闻"
        },
        {
            "id": "32",
            "name": "运动"
        }
    ]
}
```

response: error

```json
{
    "result":"fail",
    "message":""
}
```

### 添加

post-request:  :version/:client/articles

```json
{
	"category_ids":[30,31], //分类id
	"type":"article",  //分类
	"title":"标题",   // 标题
	"author":"张三",  //作者
	"image_url":"",   
	"video_url":"",
	"commend":"0",    //推销
	"tags":"热门,社会,编程",  //标签  
	"description":"这是一段描述", //描述
	"content":"正文正文正文正文正文正文正文",  //正文
	"start_time":"2018-3-28 17:23:45", //开始时间
	"end_time":"2019-3-28 17:23:45"   //结束时间
}
```

response: success

```json
{
    "result": "ok"
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```

### 修改

post-request:  :version/:client/articles/:id

```json
{
	"id":"41",
	"category_ids":[30,31], //分类id
	"type":"article",  //分类
	"title":"标题",   // 标题
	"author":"张三",  //作者
	"image_url":"",   
	"video_url":"",
	"commend":"0",    //推销
	"tags":"热门,社会,编程",  //标签  
	"description":"这是一段描述", //描述
	"content":"正文正文正文正文正文正文正文",  //正文
	"start_time":"2018-3-28 17:23:45", //开始时间
	"end_time":"2019-3-28 17:23:45"   //结束时间
}
```

response: success

```json
{
    "result": "ok"
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```

### 删除

delete-request:  :version/:client/articles

```json
{
	"ids":[20,30,40]
}
```

response: success

```json
{
    "result": "ok"
}
```

response: error

```json
{
  "result":"fail",
  "message":""
}
```
