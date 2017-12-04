```sql
create table apply_for_shop {
	id,
	uniacid,
	openid,
	avatar,
	name,
	phone,
	city,
	address,
	desc,
	create_time,
	processed,
	process_time,
	approved
};

create table apply_for_staff {
	id,
	uniacid,
	openid,
	avatar,
	is_sales,
	is_store_keeper,
	name,
	phone,
	shop_phone,
	desc,
	create_time,
	processed,
	process_time,
	approved
};

create table shop {
	id,
	name,
	phone,
	city,
	address,
	avatar,
	desc
};

create table shop_staff {
	id,
	uniacid,
	openid,
	shop_id,
	is_master,
	is_sales,
	is_store_keeper,
	phone,
	desc
};

create table supply {
	id,
	vehicle(brand, series, model),
	supplier(phone, city, shop_id),
	outer_color,
	inner_color,
	price,
	invoice_type,
	invoice_price,
	formalities_delay_days
};

create table thread {
	id,
	custom,
	phone,
	intentional_vehicle(brand, series, model),
	shop_id,
	sales_id,
	give_back_times,
	last_message, // origin requrirement & last follow-up message
	create_time,
	last_update_time,
	is_auto_give_back,
	status(normal/deal/closed)
};

create table follow_up_records {
	id,
	thread_id,
	uniacid,
	openid,
	sales,
	avatar,
	method(phone/wechat/sms/go-shop/generate/change-schema/give-back/auto-give-back),
	intention_level,
	time,
	message
};

create table closed_customs {
	id,
	sales_id,
	thread_id,
	close_type(deal/give_back)
};

create table real_name_auth_records {
	id,
	uniacid,
	openid,
	name,
	phone,
	bank_card_no,
	id_card_no,
	bank_card_photo,
	id_car_photo,
	driver_license_photo,
	approved
};

create table message_queue {
	id,
	sender(name, avatar),
	to(uniacid, openid),
	relation_thread_id,
	send_time,
	message
};

create table redis_formid_persist {
	id,
	uniacid,
	openid,
	formid_list
};
```