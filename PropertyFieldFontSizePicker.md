This sample shows how to include a Font Size Picker custom field in your client side web part for SPFx:

![PropertyFieldFontSizePicker](/OlivierCC/sp-client-custom-fields/raw/master/assets/PropertyFieldFontSizePicker.gif)

## How to use this custom field in your project

To use this custom field in your solution, follow these steps :

1) Include in your solution the `/controls` directory with the `PropertyFieldFontSizePicker.ts` and `PropertyFieldFontSizePickerHost.tsx` files

2) In you web part file (for example `MyWebPart.ts`), import the custom field:
```javascript
import { PropertyFieldFontSizePicker } from './controls/PropertyFieldFontSizePicker';
```

3) In your web part constructor, bind the onPropertyChange method:
```javascript
this.onPropertyChange = this.onPropertyChange.bind(this);
```

4) Create a new property for your web part normally as a string.
For this example, the property is called 'font':
```javascript
export interface ICustomFieldsWebPartWebPartProps {
  fontSize: string;
}
```

5) Add a PropertyFieldFontPicker in your Web Part properties to map on this property:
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
                PropertyFieldFontSizePicker('fontSize', {
                  label: strings.FontFieldLabel,
                  usePixels: true,
                  preview: true,
                  initialValue: this.properties.fontSize,
                  onPropertyChange: this.onPropertyChange
                }),
              ]
            }
          ]
        }
      ]
    };
```

### About the PropertyFieldFontSizePicker properties

With the PropertyFieldFontSizePicker you can define the following properties:
* **label** (mandatory): Defines the label displayed on top of the control
* **initialValue** (optional): Defines the selected font by default
* **usePixels** (optional): Defines if the selected mode in by pixels ('12px') or labels ('x-small')
* **preview** (optional): Defines if the control will render a classical dropdown list or an advanced list with Fonts preview. Default is true
* **onPropertyChange** (mandatory): Sets the function of the WP to raise when the property's value changed. You must map with the onPropertyChange method of your web part object

### Known limitations

This custom field has the following limitations :
* In Non-Reactive mode, the 'Apply' button of the web part properties is not automatically enabled when you're selecting a new value
