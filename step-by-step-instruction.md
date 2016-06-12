For example you have some model, e.g. User, BillingAddress, ShippingAddress, Country and you want to create this form
![the example of settings in html for form object](http://inclouds.com.ua/example_of_settings.png)

models have the attributes, example:
![the example of model attributes](http://inclouds.com.ua/attributes.png)

typically with such associations:
![the example of typically associations of models](http://inclouds.com.ua/associations.png)
## Step: 1 - HTML Form (Haml)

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

## Step: 2 - class FormObject

e.g. in this directory /app/forms/form_settings.rb
```ruby
class FormSettings
  include SlimFormObject

  init_models User, BillingAddress, ShippingAddress, CreditCard
  validate :validation_models
  set_model_name 'User'  #optional - by default will be :form_setting such the name of class self

  def initialize(current_user, params: {})
    self.user             = current_user
    self.billing_address  = BillingAddress.new  unless self.billing_address  = current_user.billing_address
    self.shipping_address = ShippingAddress.new unless self.shipping_address = current_user.shipping_address
    self.credit_card      = CreditCard.new      unless self.credit_card      = current_user.credit_card

    self.params           = parameters(params)
  end

  private

  def parameters(params)
    return {} if params.empty?
    params.require(:user).permit(:billing_address_first_name, :billing_address_last_name,   :billing_address_street,
                                 :billing_address_city,       :billing_address_country_id,  :billing_address_zip,
                                 :billing_address_phone,      :shipping_address_first_name, :shipping_address_last_name,
                                 :shipping_address_street,    :shipping_address_city,       :shipping_address_country_id,
                                 :shipping_address_zip,       :shipping_address_phone,      :credit_card_number, 
                                 :credit_card_cvv,            :credit_card_exp_year,        :credit_card_exp_month, 
                                 :credit_card_first_name,     :credit_card_last_name,       :user_email, 
                                 :user_friend_ids => [] )
  end
end
```
## Step: 3 - class of controller

```ruby
class SettingsController < ApplicationController
  before_action :authenticate_user!

  def show
    @setting = FormSettings.new(current_user)
  end

  def update
    settings = SettingsForm.new(current_user, params: params).apply_parameters
    if settings.save
      redirect_to root_path
    else
      render action: "show"
    end
  end
end
```
