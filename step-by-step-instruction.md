For example you have some model, e.g. User, BillingAddress, ShippingAddress, Country and you want to create this form
![the example of settings form object](http://inclouds.com.ua/example_of_settings.png)

models have the attributes, example:
![the example of settings form object](http://inclouds.com.ua/attributes.png)
1. ## Step: 1 - HTML Form (Haml)

![the example of settings form object](http://inclouds.com.ua/haml.png)

So: **this naming should be to successfully if you want that  gem slim-form-object save your models** 

* _**example name of attributes**: name_model & name_attribute_of_your_model => **name_model_name_attribute_of_your_model**_
   
  e.g. **user** & **email** => **user_email** OR **billing_address** & **first_name** => **billing_address_first_name**
* _**for collection without (multiple: true)**: you must to use _id in your name attributes:_
  _name_model & name_attribute_of_your_model & id => **name_model_name_attribute_of_your_model_id**_

  e.g. **billing_address** & **country** & **id** => **billing_address_country_id**