```sql

create table apply_for_shop (
	id,
	uniacid,
	unionid,
	avatar,
	name,
	shop_phone,
	city,
	address,
	desc,
	create_time,
	processed,
	process_time,
	approved
);

create table apply_for_staff (
	id,
	uniacid,
	unionid,
	avatar,
	name,
	phone,
	shop_phone,
	is_sales,
	is_store_keeper,
	desc,
	create_time,
	processed,
	process_time,
	approved
);

create table shop (
	id,
	uniacid,
	shop_master_id,
	name,
	phone,
	city,
	address,
	avatar,
	desc
);

create table shop_staff (
	id,
	uniacid,
	unionid,
	shop_id,
	is_master,
	is_sales,
	is_store_keeper,
	phone,
	desc
);

create table store{
	id,
	uniacid,
	name,
	logo,
	city,
	address,
	latitude,
	longitude,
	desc
};

create table supply (
	id,
	vehicle(brand, series, model),
	city,
	shop_id,
	supplier(staff_id, name, phone),
	outer_color,
	inner_color,
	price,
	invoice_type,
	invoice_price,
	formalities_delay_days
);

create table thread (
	id,
	uniacid,
	custom(name,phone,avatar),
	intentional_vehicle(brand, series, model),
	shop_id,
	sales_id,
	give_back_times,
	last_message, // origin requrirement & last follow-up message
	clue_source,
	create_time,
	last_update,
	is_auto_give_back,
	status(living/deal/closed)
);

create table follow_up_records (
	id,
	thread_id,
	uniacid,
	unionid,
	sales,
	avatar,
	method(phone/wechat/sms/in-store/gen/ex-schema/give-back/auto-give-back),
	intention_level,
	time,
	message
);

create table closed_customs (
	id,
	uniacid,
	sales_id,
	thread_id,
	close_type(deal/give_back)
);

create table schema (
	id,
	uniacid,
	custom_id,
	sales_id,
	vehicle(brand, series, model),
	price(first_payment, month_supply_1st_year, retainage, month_supply_retainage_24m, month_supply_retainage_36m),
	create_time
);

create table credit_infos (
	id,
	uniacid,
	unionid,
	name,
	phone,
	bank_card_no,
	id_card_no,
	bank_card_photo,
	id_car_photo,
	driver_license_photo,
	approved
);

create table schema_audit (
	id,
	uniacid,
	thread_id,
	schema_id,
	credit_info_id,
	submit_time,
	status(prepare/auditing_1st/auditing_2nd/pass),
	reason(stop_by_credit/fail_by_credit/stop_by_price),
	last_update
);

create table message_queue (
	id,
	uniacid,
	sender(name, avatar),
	to(uniacid, unionid, form_id),
	relation_thread_id,
	wechat_message_template,
	send_time,
	message
);

create table redis_formid_persist (
	id,
	uniacid,
	unionid,
	form_id_list,
	last_update
);
```