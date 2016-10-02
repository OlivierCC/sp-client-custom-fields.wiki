This sample shows how to include a Masked Input based on a regexp custom field in your client side web part for SPFx. This control shows a masked input control based on phone number format and controls the input value. 

![PropertyFieldMaskedInput](/OlivierCC/sp-client-custom-fields/raw/master/assets/PropertyMaskedInput.gif)

## How to use this custom field in your project

To use this custom field in your solution, follow these steps :

1) Include in your solution the `/controls` directory with the `PropertyFieldMaskedInput.ts` and `PropertyFieldMaskedInput.tsx` files

2) In you web part file (for example `MyWebPart.ts`), import the custom field:
```javascript
import { PropertyFieldMaskedInput} from './controls/PropertyFieldMaskedInput';
```

3) In your web part constructor, bind the onPropertyChange method:
```javascript
this.onPropertyChange = this.onPropertyChange.bind(this);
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
protected get propertyPaneSettings(): IPropertyPaneSettings {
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
                  onPropertyChange: this.onPropertyChange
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
* **onPropertyChange** (mandatory): Sets the function of the WP to raise when the property's value changed. You must map with the onPropertyChange method of your web part object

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
