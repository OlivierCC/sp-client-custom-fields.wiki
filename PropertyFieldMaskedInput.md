This control insert a Masked Input based on a regexp property field in your client side web part for SPFx. This control shows a masked input control based on phone number format and controls the input value. 

![PropertyFieldMaskedInput](/OlivierCC/sp-client-custom-fields/raw/master/assets/PropertyMaskedInput.gif)

## How to use this custom field in your project

To use this custom field in your solution, follow these steps :

1) If the `sp-client-custom-field` module is not yet installed in your Web Part project, follow the steps bellow or go to the step number 2:

Open a command line and execute this command in your WebPart's folder:
```bash
npm i --save sp-client-custom-fields
```
Open your file `'config/config.json'`, and add the following lines in the **externals** and in the **localizedResources** sections:
```
"externals": {
   "sp-client-custom-fields": "node_modules/sp-client-custom-fields/dist/sp-client-custom-fields.bundle.js"
}
"localizedResources": {
    "sp-client-custom-fields/strings": "../node_modules/sp-client-custom-fields/lib/loc/{locale}.js"
}
```

2) In you web part file (for example `MyWebPart.ts`), import the custom field:
```javascript
import { PropertyFieldMaskedInput} from 'sp-client-custom-fields/lib/PropertyFieldMaskedInput';
```

3) In your web part constructor, bind the onPropertyChange method:
```javascript
this.onPropertyPaneFieldChanged = this.onPropertyPaneFieldChanged.bind(this);
```

4) Create a new property for your web part normally as a string.
For this example, the property is called 'color':
```javascript
export interface ICustomFieldsWebPartWebPartProps {
  maskedInput: string;
}
```

5) Add a PropertyFieldMaskedInput in your Web Part properties to map on this property:
```javascript
protected getPropertyPaneConfiguration(): IPropertyPaneConfiguration {
    return {
      pages: [
        {
          header: {
            description: strings.PropertyPaneDescription
          },
          groups: [
            {
              groupName: strings.BasicGroupName,
              groupFields: [
                PropertyFieldMaskedInput('maskedInput', {
                  label: strings.MaskedInputFieldLabel,
                  initialValue: this.properties.maskedInput,
                  pattern: '\d{4} \d{4} \d{4} \d{4}',
                  placeholder: 'XXXX XXXX XXXX XXXX',
                  maxLength: '19',
                  onPropertyChange: this.onPropertyPaneFieldChanged,
                  properties: this.properties,
                  disabled: false,
                  onGetErrorMessage: null,
                  deferredValidationTime: 0,
                  key: 'maskedFieldId'
                })
              ]
            }
          ]
        }
      ]
    };
```

### About the PropertyFieldMaskedInput properties

With the PropertyFieldMaskedInput you can define the following properties:
* **label** (mandatory): Defines the label displayed on top of the Password control
* **initialValue** (optional): Defines the selected value by default
* **pattern** (mandatory): Defines the regexp expression to match (see examples of pattern bellow)
* **placeholder** (mandatory): Defines the pattern to show in input control
* **maxLength** (mandatory): Defines the default placeholder length
* **onPropertyChange** (mandatory): Sets the function of the WP to raise when the property's value changed. You must map with the onPropertyPaneFieldChanged method of your web part object
* **properties** (mandatory): Defines the Web Part properties. You must always map this property to the properties collection of your Web Part object
* **disabled** (optional): Whether the property pane field is enabled or not.
* **onGetErrorMessage** (optional): The method is used to get the validation error message and determine whether the input value is valid or not. See [this documentation](https://dev.office.com/sharepoint/docs/spfx/web-parts/guidance/validate-web-part-property-values) to learn how to use it
* **deferredValidationTime** (optional): Custom Field will start to validate after users stop typing for `deferredValidationTime` milliseconds. Default value is 200.
* **key** (mandatory):  An UNIQUE key indicates the identity of this control.

### RegExp Pattern samples

```javascript
//Zip code
placeholder="XXXXX" pattern="\d{5}"
//Credit Card number
placeholder="XXXX XXXX XXXX XXXX" pattern="\d{4} \d{4} \d{4} \d{4}"
//Credit Card expiration
placeholder="MM/YY" pattern="(1[0-2]|0[1-9])\/\d\d"
//Canadian Zip Code
placeholder="XXX XXX" pattern="\w\d\w \d\w\d"
//Phone
placeholder="(XXX) XXX-XXXX" pattern="\(\d{3}\) \d{3}\-\d{4}"
```
### Known limitations

This custom field has the following limitations :
* In Non-Reactive mode, the 'Apply' button of the web part properties is not automatically enabled when you're selecting a new value
