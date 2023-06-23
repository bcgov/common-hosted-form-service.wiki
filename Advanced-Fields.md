[Home](https://github.com/bcgov/common-hosted-form-service/wiki)> [CHEFS Components](https://github.com/bcgov/common-hosted-form-service/wiki/CHEFS-Components)  > [Form Builder Components](https://github.com/bcgov/common-hosted-form-service/wiki/Form-Builder-Components) > **[Advanced Fields](https://github.com/bcgov/common-hosted-form-service/wiki/Advanced-Fields)**
***

| ![image](https://github.com/bcgov/common-hosted-form-service/assets/87393930/f66e916a-a618-41cc-b81d-9929e71a1a7c) | Advanced Fields in form builders are an extension of Basic Fields, specifically designed to cater to more complex requirements. They offer additional features, functionality, or customization options beyond what the Basic Components provide |
|----------|----------|

**Page content:**

* [Text Field](#Text-Field)
* [Email](#Email)
* [Text Area](#Text-Area)
* [Url](#Url)
* [Number](#Number)
* [Phone Number](#Phone-Number)
* [Tags](#Tags)
* [Address](#Address)
* [Password](#Password)
* [Date Time](#Date-Time)
* [Day](#Day)
* [Time](#Time)
* [Select Boxes](#Select-Boxes)
* [Select](#Select)
* [Currency](#Currency)
* [Radio](#Radio)
* [Button](#Button)
* [Survey](#Survey)
* [Signature](#Signature)


## Text Field
**[Back to top](#top)**

The Text/Images input field is a versatile option for entering short and general text. It provides rules and validations to manage and format the information based on specific requirements. It also offers additional features like multiple masks, label hiding, word/character counters, spellcheck, and disabled mode for added functionality.

![image](https://github.com/bcgov/common-hosted-form-service/assets/87393930/7e77c659-6448-400c-9628-98708c53e50e)
 

## Email
**[Back to top](#top)**

The Email component is a string field that carries special input validation ensuring the entered data is in a valid email format. A valid email address consists of an email prefix and an email domain, both in acceptable formats.

![image](https://github.com/bcgov/common-hosted-form-service/assets/87393930/1c385c1f-a783-43b7-895c-6cb0c33d45e4)


## Text Area
**[Back to top](#top)**

The Text Area input field is an enhanced version of a multi-line input field with (Basic layout). It enables users to enter multiple lines of text, making it ideal for longer messages, descriptions, or comments.

In addition to the basic functionality, the Text Area offers several advanced features:

* Hidden: It can be hidden from view.
* Hide Label: The label associated with the Text Area can be hidden.
* Show Word Counter: It displays a counter indicating the number of words entered.
* Show Character Counter: A counter indicates the number of characters entered.
* Initial Focus: It can be set to receive focus when the page loads automatically.
* Allow Spellcheck: It enables spellcheck for the entered text.
* Disabled: It can be disabled, preventing any user interaction.
* Table View: It can be displayed in a table format.
* Modal Edit: It can be edited within a modal window.

![image](https://github.com/bcgov/common-hosted-form-service/assets/87393930/66d997ac-5863-4816-b5e7-c629b68ee421)


## Url
**[Back to top](#top)**

Similar to the Email field, the URL component is a string field that carries special input validation ensuring the entered data is in a valid URL format. Validation will check to see if the entered input data is at least in the correct format to be a legitimate URL potentially.

## Number
**[Back to top](#top)**

Use a Number field whenever a field should be limited to a number value type. There are options to set thousands separators,  decimal places, and decimal requirements.

![image](https://github.com/bcgov/common-hosted-form-service/assets/87393930/95098716-eb56-4a7c-871b-4cb30209c07a)


## Phone Number
**[Back to top](#top)**

The Phone Number field carries an input mask to force the user to enter the field data in Phone Number format.

## Tags
**[Back to top](#top)**

The Tag component draws attention to or categorizes elements on your form. Multiple tags can be added to one Tag field.
![image](https://github.com/bcgov/common-hosted-form-service/assets/87393930/2946cefd-e1e3-4081-ab2a-cd417d43be82)


## Address
**[Back to top](#top)**
The Address component is a special component that performs an address lookup based on user input using several map and location providers as well as Custom Provider support. Address data can also be entered in free form and will save the address as well as geolocation and other metadata.

<details>
  <summary><strong>Unique Settings</strong></summary>
  
**Enable Manual Mode:**
Checking this setting adds a checkbox under the Address field. Should the user check this, the address lookup through the location provider is disabled, and the traditional address field will display for manual input (Address, City, State, Zip etc)

**Switch To Manual Mode Label**: The label of the checkbox used for the 'Enable Manual Mode' setting. 

**Disable Clear Icon:** Removes the 'x' clear icon found at the far right of the field. You may want to check this setting to prevent any users from accidentally clicking the icon. 

## Providers
Form.io is integrated with several Location and Map providers for fast and easy address lookup and geolocation data. 

**Azure Maps:** Set up your own [Azure Map](https://learn.microsoft.com/en-us/azure/azure-maps/) account and provide the subscription key to enable this map provider.
 
**Open Street Map Nominatim:** [Nominatim](https://nominatim.org/release-docs/latest/) is a tool to search OSM data by name and address and to generate synthetic addresses of OSM points

Custom: Provides settings to integrate your own custom map provider.

**Google Maps:** Set up a Google Map API to utilize Google's location and map technology.

**Manual Mode View String:** Specify the template to be used when querying the view string for component values entered in manual mode. This string is used in the table view, CSV export, and email rendering. When left blank combined value of all components joined with a comma will be used.
</details>


## Password
**[Back to top](#top)**

The password field has the same options as a text field component. It differs from a text field in that its HTML <input> type will be password instead of text. This will cause the field to display hidden input symbols instead of the entered value.

![image](https://github.com/bcgov/common-hosted-form-service/assets/87393930/ecffd80c-0b2c-4127-a395-6e978fa926cc)


## Date Time
**[Back to top](#top)**

## Checkbox
**[Back to top](#top)**
## Day
**[Back to top](#top)**
## Time
**[Back to top](#top)**
## Select Boxes
**[Back to top](#top)**
## Select
**[Back to top](#top)**
## Currency
**[Back to top](#top)**
## Radio
**[Back to top](#top)**
## Button
**[Back to top](#top)**
## Survey
**[Back to top](#top)**
## Signature
**[Back to top](#top)**

***
- [Basic Layout](Basic-Layout) 
- [Basic Fields](Basic-Fields) 
- [Advanced Layout](Advanced-Layout) 
- **Advanced Fields**
- [Advanced Data](Advanced-Data)
- [BC Government](BC-Government)