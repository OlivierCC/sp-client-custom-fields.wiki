This sample shows how to include a Color Picker custom field in your client side web part for SPFx:

![PropertyFieldColorPicker](/OlivierCC/sp-client-custom-fields/raw/master/assets/PropertyFieldColorPicker.gif)

## How to use this custom field in your project

To use this custom field in your solution, follow these steps :

1) Include in your solution the `/controls` directory with the `PropertyFieldColorPicker.ts` and `PropertyFieldColorPickerHost.tsx` files

2) In you web part file (for example `MyWebPart.ts`), import the custom field:
```javascript
import { PropertyFieldColorPicker } from './controls/PropertyFieldColorPicker';
```

3) In your web part constructor, bind the onPropertyChange method:
```javascript
this.onPropertyChange = this.onPropertyChange.bind(this);
```

4) Create a new property for your web part normally as a string.
For this example, the property is called 'color':
```javascript
export interface ICustomFieldsWebPartWebPartProps {
  color: string;
}
```

5) Add a PropertyFieldColorPicker in your Web Part properties to map on this property:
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
                PropertyFieldColorPicker('color', {
                  label: strings.ColorFieldLabel,
                  initialColor: this.properties.color,
                  onPropertyChange: this.onPropertyChange
                })
              ]
            }
          ]
        }
      ]
    };
```

### About the PropertyFieldColorPicker properties

With the PropertyFieldColorPicker you can define the following properties:
* **label** (mandatory): Defines the label displayed on top of the control
* **initialColor** (optional): Defines the selected color by default
* **onPropertyChange** (mandatory): Sets the function of the WP to raise when the property's value changed. You must map with the onPropertyChange method of your web part object

### Known limitations

This custom field has the following limitations :
* In Non-Reactive mode, the 'Apply' button of the web part properties is not automatically enabled when you're selecting a new value
