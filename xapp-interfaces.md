# 筑梦-小程序 API



[TOC]



## 一、基础事务



### 1. 登陆请求

post-request: /api/v1/login

```json
{
  wxxid:"",
  jscode:""
}
```

response: success

```json
{
  result:"ok",
  token:"",
  staff_id:"",
  name:"",
  avatar:"",
  services_for_shops:[
    {
      shop_id:"",
      is_master:"",
      is_sales:"",
      is_store_keeper:""
    },
    ...
  ]
}
```

response: error

```json
{
  result:"fail",
  redirect_to_apply:"",
  token:"",
  message:""
}
```



### 2. 店铺申请

put-request: /api/v1/shop/apply

```json
{
  token:"",
  wxxid:"",
  shop_name:"",
  master_name:"",
  avatar:"",
  shop_phone:"",
  city:"",
  address:"",
  latitude:"",
  longitude:"",
  introduction:"",
  form_id:""
}
```

response: success

```json
{
  result:"ok"
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



### 3. 店员申请

put-request: /api/v1/staff/apply

```json
{
  token:"",
  wxxid:"",
  name:"",
  avatar:"",
  phone:"",
  shop_phone:"",
  is_sales:"",
  is_store_keeper:"",
  introduction:"",
  form_id:""
}
```

response: success

```json
{
  result:"ok"
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



### 4. 店员列表

get-request: /api/v1/staffs

```json
{
  token:"",
  shop_id:"",
  page_size:"",
  page_index:""
}
```

response: success

```json
{
  result:"ok",
  page_size:"",
  page_index:"",
  staffs:[
    {
      id:"",
      name:"",
      avatar:"",
      phone:"",
      is_master:"",
      is_sales:"",
      is_store_keeper:""
    },
    ...
  ]
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



### 5. 店员申请列表

get-request: /api/v1/staff/applies

```json
{
  token:"",
  shop_id:"",
  page_size:"",
  page_index:""
}
```

response: success

```json
{
  result:"ok",
  page_size:"",
  page_index:"",
  applies:[
    {
      apply_id:"",
      name:"",
      avatar:"",
      phone:"",
      is_sales:"",
      is_store_keeper:"",
      introduction:"",
      submit_time:""
    },
    ...
  ]
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



### 6. 审核店员申请

post-request: /api/v1/staff/apply/process

```json
{
  token:"",
  wxxid:"",
  staff_id:"",
  apply_id:"",
  agree:""
}
```

response: success

```json
{
  result:"ok"
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



### 7. 删除店员

delete-request: /api/v1/staff/delete

```json
{
  token:"",
  staff_id:"",
  shop_id:"",
  target_staff_id:""
}
```

response: success

```json
{
  result:"ok"
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



### 8. 获取店员信息

get-request: /api/v1/staff

```json
{
  token:"",
  staff_id:"",
  shop_id:""
}
```

response: success

```json
{
  result:"ok",
  shop_id:"",
  staff: {
    id:"",
    name:"",
    avatar:"",
    phone:"",
    is_master:"",
    is_sales:"",
    is_store_keeper:"",
    sales_achievement: {
      relation_thread:"",
      deal_count:"",
      deal_rate:"",
      in_store_times:"",
      follow_up_times:"",
      give_back_times:""
    },
    store_keeper_achievement: {
      add_vehicle:"",
      update_vehicle:""
    }
  }
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



### 9. 店员授权

post-request: /api/v1/staff/grant

```json
{
  token:"",
  staff_id:"",
  shop_id:"",
  target_staff_id:"",
  is_sales:"",
  is_store_keeper:""
}
```

response: success

```json
{
  result:"ok"
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



### 10. 查询店员服务的店铺

get-request: /api/v1/staff/services_shops

```json
{
  token:"",
  staff_id:""
}
```

response: success

```json
{
  result:"ok",
  shops:[
    {
      id:"",
      name:"",
      phone:"",
      logo:"",
      add_time:"",
      during_apply:""
    },
    ...
  ]
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



### 11. 退出店铺服务

delete-request: /api/v1/staff/stop_services

```json
{
  token:"",
  staff_id:"",
  shop_id:""
}
```

response: success

```json
{
  result:"ok"
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



### 12. 店铺的仓库列表

get-request: /api/v1/stores

```json
{
  token:"",
  shop_id:""
}
```

response: success

```json
{
  result:"ok",
  shop_id:"",
  stores:[
    {
      id:"",
      logo:"",
      name:"",
      city:"",
      address:"",
      latitude:"",
      longitude:"",
      introduction:""
    },
    ...
  ]
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



### 13. 添加与更新仓库

post-request: /api/v1/store/upsert

```json
{
  token:"",
  wxxid:"",
  shop_id:"",
  staff_id:"",
  store_id:"", // just for update
  name:"",
  logo:"",//文件
  city:"",
  address:"",
  latitude:"",
  longitude:"",
  introduction:""
}
```

response: success

```json
{
  result:"ok"
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



### 14. 删除仓库

delete-request: /api/v1/store/delete

```json
{
  token:"",
  staff_id:"",
  store_id:""
}
```

response: success

```json
{
  result:"ok"
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```

### 15. 客户认证绑定

post-request: api/v1.user/staff_binding

```json
{
	"staff_id":"32",  
	"name":"老王",
	"js_code":"003HEhfE0mPJJd2ldPiE00vvfE0HEhfq",
	"avatar":"https://wx.qlogo.cn/mmopen/vi_32/H9rLPuz4FpphVvGfrLia0LpPCFozd6N2lWtnElTg9iaKkb8ptlCUiasfKhkz63Cka4IgSzVnWqCGBMuN2dvZyLgtA/0",
	"check_key":"54934727d8e7caf7bd13f55bd503d3bf" //MD5(staff_id+name+js_code+avatar+201712(当前年月))
}
```

response: success

```json
{
  	result:"ok"
}
```

response: error

```json
{
  	result:"fail",
  	message:""
}
```

## 二、线索管理



### 1. 线索计数

post-request: /api/v1.Clue/thread_amount

```json
{
  token:"",
  shop_ids:[],
  for_give_back:""
}
```

response: success

```json
{
  result:"ok",
  amount:""
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



### 2. 线索列表

post-request: /api/v1.Clue/threads

```json
{
  token:"",
  shop_ids:[],
  page_size:"",
  page_index:"",
  for_give_back:"" //0新   1返还
}
```

response: success

```json
{
  result:"ok",
  count：45，//总数（当前条件查询）
  page_size:"",
  page_index:"",
  threads:[
    {
      id:"",
      custom:{
        unionid:"",
        name:"",
        avatar:"",
        phone:""
      },
      intentional_vehicle:{
        model_id:"",
        full_name:""
      },
      sales_id:"",
      is_give_back:"",
      is_auto_give_back:"",
      clue_source:"",
      last_update:"",
      last_message:"",
      give_back_times:""
    },
    ...
  ]
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



### 3. 抢线索

post-request: /api/v1.Clue/snatching_thread

```json
{
  token:"",
  sales_id:"",
  thread_id:""
}
```

response: success

```json
{
  result:"ok"
}
```

response: error

```json
{
  result:"fail",
  request_refresh:"",
  message:""
}
```



### 4返还线索的详情

get-request: /api/v1.clue/info_for_returnClue

```json
{
  token:"",
  staff_id: ,//抢单人的员工id
  thread_id:""
}
```

response: success

```json
    {
        "result": "ok", //状态
        "follow_times": 8, //跟进数据总量
        "return_times": 5,//返还次数
        "realname": "测试线索2",  //客户名
        "mobile": "18010523601",  //客户电话
        "model_name": "2017款 风光580 1.5T CVT豪华型", //车名 型号等
        "avatar": "my_avatar", //头像
        "follow_data": [{  //跟进记录
            "avatar": "sale'avatar",//销售顾问头像
            "sales_name": "测试", //销售顾问人员头像
            "intention_level": "none", // /意向等级 none low middle high
            "method": "phone",  // /跟进方式 (phone wechat sms in-store  gen  ex-schema give-back auto-give-back')
            "create_time": "2017-12-14 19:00:20", //     跟进或成交时间
            "message": "测试好运抢到了此条线索" //销售人员备注跟进记录
        }, {
            "avatar": "",
            "sales_name": "测试",
            "intention_level": "none",
            "method": "phone",
            "create_time": "2017-12-14 19:02:38",
            "message": "测试好运抢到了此条线索"
        }]
    }


```

response: error

```json
{
  result:"fail",
  message:""
}
```

​                

### 5. 手动返还客户线索

post-request: /api/v1.Client/give_back_manual

```json
{
  token:"",
  shop_id:"",
  sales_id:"",
  thread_id:""
}
```

response: success

```json
{
  result:"ok"
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



### 6. 关闭线索

post-request: /api/v1.Client/close_thread

```json
{
  token:"",
  sales_id:"",
  thread_id:""
}
```

response: success

```json
{
  result:"ok"
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



### 7. 切换线索的销售顾问

post-request: /api/v1.Client/exchange_Sales_thread

```json
{
  token:"",
  staff_id:"",
  thread_id:"",
  origin_sales_id:"",
  target_sales_id:""
}
```

response: success

```json
{
  result:"ok"
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



## 三、客户管理



### 1.  跟进的客户列表

get-request: /bd/living_customs

```json
{
  token:"",
  sales_id:"",
  custom_name_like:"",
  intentional_level:"",
  page_size:"",
  page_index:""
}
```

response: success

```json
{
  result:"ok",
  page_size:"",
  page_index:"",
  threads:[
    {
      id:"",
      name:"",
      avatar:"",
      phone:"",
      intentional_vehicle:"",
      sales_id:"",
      last_update:"",
      last_message:""
    },
    ...
  ]
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



### 2.  客户详情

get-request: /bd/custom

```json
{
  token:"",
  sales_id:"",
  thread_id:""
}
```

response: success

```json
{
  result:"ok",
  id:"",
  custom_unionid:"",
  name:"",
  avatar:"",
  phone:"",
  intentional_vehicle:{
    model_id:"",
    full_name:""
  },
  schema_id:"",
  is_schema_computed:"",
  is_realname_audited:"",
  status:"",
  audit_notice:{
    audit_id:"",
    result:"",
    reason:"",
    message:"",
    show_tips:""
  },
  follow_up_records:[
    {
      sales_id:"",
      sales_name:"",
      sales_avatar:"",
      time:"",
      method:"",
      intention_level:"",
      message:""
    },
    ...
  ]
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



### 3. 客户方案列表

get-request: /bd/thread_schemas

```json
{
  token:"",
  thread_id:""
}
```

response: success

```json
{
  result:"ok",
  thread_id:"",
  schemas:[
    {
      id:"",
      is_current:"",
      model_id:"",
      model_name:"",
      vehicle_full_name:"",
      guidance_price:"",
      total_price:"",
      first_payment:"",
      month_supply_1st_year:"",
      retainage:"",
      month_supply_retainage_24m:"",
      month_supply_retainage_36m:"",
      update_time:""
    },
    ...
  ]
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



### 4. 添加或更新方案

post-request: /bd/upsert-schema

```json
{
  token:"",
  sales_id:"",
  thread_id:"",
  schema:{
    id:"", // just set it when update
    is_current:"",
    model_id:"",
    model_name:"",
    vehicle_full_name:"",
    guidance_price:"",
    totla_price:"",
    first_payment:"",
    month_supply_1st_year:"",
    retainage:"",
    month_supply_retainage_24m:"",
    month_supply_retainage_36m:"",
    update_time:""
  }
}
```

response: success

```json
{
  result:"ok",
  thread_id:"",
  schemas:[
    {
      id:"",
      is_current:"",
      model_id:"",
      model_name:"",
      vehicle_full_name:"",
      guidance_price:"",
      first_payment:"",
      month_supply_1st_year:"",
      retainage:"",
      month_supply_retainage_24m:"",
      month_supply_retainage_36m:"",
      update_time:""
    },
    ...
  ]
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



### 5. 切换方案

put-request: /bd/switch_schema

```json
{
  token:"",
  staff_id:"",
  thread_id:"",
  schema_id:""
}
```

response: success

```json
{
  result:"ok"
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



### 6. 删除方案

delete-request: /bd/schema

```json
{
  token:"",
  staff_id:"",
  thread_id:"",
  schema_id:""
}
```

response: success

```json
{
  result:"ok"
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



### 7. 实名认证

post-request: /api/v1.Client/real_name_audit

```json
{
  token:"",
  sales_id:"",
  custom_unionid:"",
  thread_id:"",
  audit_info:{
    realname:"",
    id_card_no:"",
    bank_no:"",
    bank_bind_phone:""
  }
}
```

response: success

```json
{
  result:"ok"
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```

### 7.2 实名认证图片上传

post-request: /api/v1.Client/audit_pics

```json
{
  token:"",
  sales_id:"1",
  thread_id:"2",
  bank_no:"6217003810020833938"
  id_card_photo:"",
  bank_card_photo:"",
  driver_license_photo:
}
```

response: success

```json
{
  result:"ok"
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



### 8. 添加跟进

put-request: /api/v1.Client/follow_up_record

```json
{
  token:"",
  sale_id:"",
  thread_id:"",
  follow_up_record:{
    method:"",
    intention_level:"",
    message:""
  }
}
```

response: success

```json
{
  result:"ok"
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



### 9. 删除自己的跟进记录

delete-request: /api/v1.Client/delete_record

```json
{
  token:"",
  sales_id:"",
  thread_id:"",
  follow_up_id:""
}
```

response: success

```json
{
  result:"ok"
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



### 10. 提交审核

post-request: /bd/schema_audit

```json
{
  token:"",
  wxxid:"",
  sales_id:"",
  thread_id:"",
  credit_info_id:"",
  schema_id:""
}
```

response: success

```json
{
  result:"ok"
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



### 11. 关闭审核通知

post-request: /api/v1/audit_notice/dismiss

```json
{
  token:"",
  audit_id:""
}
```

response: success

```json
{
  result:"ok"
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



### 12. 确认收到服务费

post-request: /api/v1/services_fee_received

```json
{
  token:"",
  wxxid:"",
  sales_id:"",
  thread_id:"",
  schema_id:""
}
```

response: success

```json
{
  result:"ok"
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



### 13. 历史客户列表

get-request: /api/v1/customs_history

```json
{
  token:"",
  sales_id:"",
  custom_name_like:"",
  date_range:"", // data range: yesterday, last-week, last-month
  page_size:"",
  page_index:""
}
```

response: success

```json
{
  result:"ok",
  page_size:"",
  page_index:"",
  threads:[
    {
      id:"",
      name:"",
      avatar:"",
      phone:"",
      intentional_vehicle:"",
      sales_id:"",
      last_update:"",
      last_message:""
    },
    ...
  ]
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



## 四、货源管理



### 1. 货源首页的banner

get-request: /bd/supply_banners

```json
{
  token:"",
  sales_id:""
}
```

response: success

```json
{
  result:"ok",
  banners:[
    {
      id:"",
      link:"",
      image:"",
      title:""
    },
    ...
  ]
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



### 2. 货源列表

get-request: /bd/supplies

```json
{
  token:"",
  city:"",
  shop_id:"",
  store_id:"",
  vehicle_name_like:"",
  page_size:"",
  page_index:""
}
```

response: success

```json
{
  result:"ok",
  page_size:"",
  page_index:"",
  supplies:[
    {
      id:"",
      is_mine:"",
      model_id:"",
      full_name:"",
      image:"",
      city:"",
      outer_color:"",
      inner_color:"",
      trade_price:""
    },
    ...
  ]
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



### 3. 货源详情

get-request: /bd/supply

```json
{
  token:"",
  sales_id:"",
  supply_id:""
}
```

response: success

```json
{
  result:"ok",
  supply_id:"",
  vehicle:{
    model_id:"",
    full_name:"",
    image:"",
    guidance_price:"",
    market_price:""
  },
  supplier:{
    city:"",
    store:"",
    name:"",
    phone:""
  },
  inventory:{
    outer_color:"",
    inner_color:"",
    amount:"",
    trade_price:"",
    invoice_type:"",
    invoice_price:"",
    formalities_delay_days:""
  },
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



### 4. 运费查询

get-request: /bd/transportation_cost

```json
{
  token:"",
  from_city:"",
  to_city:""
}
```

response: success

```json
{
  result:"ok",
  fee_of_car:""
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



### 5. 添加或更新货源

post-request: /bd/upsert_supply

```json
{
  token:"",
  staff_id:"",
  supply_id:"", // just for update
  vehicle:{
    model_id:"",
    full_name:"",
    image:"",
    guidance_price:"",
    market_price:""
  },
  supplier:{
    city:"",
    store:"",
    name:"",
    phone:""
  },
  inventory:{
    outer_color:"",
    inner_color:"",
    amount:"",
    trade_price:"",
    invoice_type:"",
    invoice_price:"",
    formalities_delay_days:""
  }
}
```

response: success

```json
{
  result:"ok"
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



### 6. 批量上下架货源

post-request: /bd/supplies_shelves

```json
{
  token:"",
  staff_id:"",
  shop_id:"",
  supply_ids:[],
  is_shelf_off:""
}
```

response: success

```json
{
  result:"ok"
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



### 7. 批量删除货源

delete-request: /bd/my_supplies

```json
{
  token:"",
  staff_id:"",
  shop_id:"",
  supply_ids:[]
}
```

response: success

```json
{
  result:"ok"
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```



## 五、后台管理接口



### 1. 运营平台登录

post-request: /api/v1/bg_login

```json
{
  username:"",
  password:""
}
```

response: success

```json
{
  result:"ok",
  token:"",
  
}
```

response: error

```json
{
  result:"fail",
  message:""
}
```
