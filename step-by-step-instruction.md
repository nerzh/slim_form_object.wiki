For example you have some model, e.g. User, BillingAddress, ShippingAddress, Country, Friend and you want to create this form
![](https://github.com/woodcrust/slim_form_object/blob/master/readme_wiki/screen_web_forms.jpeg?raw=true)
models have the attributes, example:
![the example of model attributes](https://github.com/woodcrust/slim_form_object/blob/master/readme_wiki/picture_model_attributes.jpeg?raw=true)

typically with such associations:
![the example of typically associations of models](https://github.com/woodcrust/slim_form_object/blob/master/readme_wiki/models.jpeg?raw=true)
## Step: 1 - HTML Form (Haml)

![the example of settings form object](https://github.com/woodcrust/slim_form_object/blob/master/readme_wiki/settings_haml_form.png?raw=true)

So: **this naming should be to successfully if you want that  gem slim-form-object save your models** 

* _**example name of attributes**: name_model & name_attribute_of_your_model => name_model-name_attribute_of_your_model_
   
  e.g. **user** & **email** => **user_email** OR **billing_address** & **first_name** => **billing_address-first_name**
* _**for collection with (multiple: false)**: you must to use a attribute name_model_id in your names of attributes:_

  _name_model & name_attribute_of_your_model_id => name_model-name_attribute_of_your_model_id_

  e.g. **billing_address** & **country_id** => **billing_address-country_id**
* _**for collection with (multiple: true)**: you must to use a attribute name_model_ids in your names of attributes:_

  _name_model & name_attribute_of_your_model_ids => name_model-name_attribute_of_your_model_ids_

  e.g. **user** & **friend_ids** => **user-friend_ids**

## Step: 2 - class FormObject

e.g. in this directory /app/forms/form_settings.rb
```ruby
class FormSettings < SlimFormObject::Base

  init_models User, BillingAddress, ShippingAddress, CreditCard
  validate :validation_models
  set_model_name 'User'  #optional - by default will be :form_setting such the name of class self

  def initialize(current_user, params: {})
    super(params: parameters(params))

    self.user             = current_user
    self.billing_address  = BillingAddress.new  unless self.billing_address  = current_user.billing_address
    self.shipping_address = ShippingAddress.new unless self.shipping_address = current_user.shipping_address
    self.credit_card      = CreditCard.new      unless self.credit_card      = current_user.credit_card
  end

  private

  def parameters(params)
    return {} if params.empty?
    params.require(:user).permit(billing_address:  [:first_name, :last_name, :street, :city, :country_id, :zip, :phone], 
                                 shipping_address: [:first_name, :last_name, :street, :city, :country_id, :zip, :phone],
                                 credit_card:      [:number, :cvv, :exp_year, :exp_month, :first_name, :last_name],
                                 user:             [:email, :friend_ids] )
  end
end
```
## Step: 3 - class of controller

```ruby
class SettingsController < ApplicationController

  def show
    @setting = FormSettings.new(current_user)
  end

  def update
    setting = FormSettings.new(current_user, params: params).apply_parameters
    setting.save ? redirect_to(root_path) : render(action: "show")
  end

end
```
