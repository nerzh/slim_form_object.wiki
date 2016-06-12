For example you have some model, e.g. User, BillingAddress, ShippingAddress, Country and you want to create this form
![the example of settings in html for form object](http://inclouds.com.ua/example_of_settings.png)

models have the attributes, example:
![the example of model attributes](http://inclouds.com.ua/attributes.png)

typically with such associations:
![the example of typically associations of models](http://inclouds.com.ua/associations.png)
1. ## Step: 1 - HTML Form (Haml)

![the example of settings form object](http://inclouds.com.ua/haml.png)

So: **this naming should be to successfully if you want that  gem slim-form-object save your models** 

* _**example name of attributes**: name_model & name_attribute_of_your_model => name_model_name_attribute_of_your_model_
   
  e.g. **user** & **email** => **user_email** OR **billing_address** & **first_name** => **billing_address_first_name**
* _**for collection with (multiple: false)**: you must to use a attribute name_model_id in your names of attributes:_

  _name_model & name_attribute_of_your_model_id => name_model_name_attribute_of_your_model_id_

  e.g. **billing_address** & **country_id** => **billing_address_country_id**
* _**for collection with (multiple: true)**: you must to use a attribute name_model_ids in your names of attributes:_

  _name_model & name_attribute_of_your_model_ids => name_model_name_attribute_of_your_model_ids_

  e.g. **user** & **friend_ids** => **user_friend_ids**