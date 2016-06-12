For example you have some model, e.g. User, BillingAddress, ShippingAddress, Country and you want to create this form
![the example of settings form object](http://inclouds.com.ua/example_of_settings.png)

models have the attributes, example:
![the example of settings form object](http://inclouds.com.ua/attributes.png)
1. ## Step: 1 - HTML Form (Haml)

![the example of settings form object](http://inclouds.com.ua/haml.png)


```yaml
= form_for @setting, url: settings_path, method: 'PATCH', html: {} do |f|
  %settings
    %billing
      BILLING ADDRESS
      = f.text_field :billing_address_first_name
      = f.text_field :billing_address_last_name
      = f.text_field :billing_address_street
      = f.text_field :billing_address_city
      = f.collection_select(:billing_address_country_id, Country.all, :id, :name, {}, {})
      = f.text_field :billing_address_zip
      = f.text_field :billing_address_phone
    %shipping
      SHIPPING ADDRESS
      = f.text_field :shipping_address_first_name
      = f.text_field :shipping_address_last_name
      = f.text_field :shipping_address_street
      = f.text_field :shipping_address_city
      = f.collection_select(:shipping_address_country_id, Country.all, :id, :name, {}, {})
      = f.text_field :shipping_address_zip
      = f.text_field :shipping_address_phone
      %email
        FRIENDS
        = f.collection_select(:user_friend_ids, Friend.all, :id, :name, {selected: @setting.user.friend_ids}, {multiple: true})
        EMAIL
        = f.text_field :user_email,    type: 'email'
    %credit_card
      CREDIT CARD
      = f.text_field :credit_card_first_name
      = f.text_field :credit_card_last_name
      = f.text_field :credit_card_number
      %credit_card_exp_date
        = f.select   :credit_card_exp_month, 1..12, {checked: @setting.credit_card_exp_year}, {}
        = f.select   :credit_card_exp_year,  Date.today.year..8.years.from_now.year, {checked: @setting.credit_card_exp_year}, {}
      = f.text_field :credit_card_cvv, type: 'number'
  = f.submit 'SAVE SETTINGS'
```
