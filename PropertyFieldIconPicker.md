This sample shows how to include a Icon Picker custom field in your client side web part for SPFx. This control uses the complete collection of Office UI Fabric icons styles available at http://dev.office.com/fabric/styles#icons.

![PropertyFieldIconPicker](/OlivierCC/sp-client-custom-fields/raw/master/assets/PropertyFieldIconPicker.gif)

## How to use this custom field in your project

To use this custom field in your solution, follow these steps :

1) Include in your solution the `/controls` directory with the `PropertyFieldIconPicker.ts` and `PropertyFieldIconPickerHost.tsx` files

2) In you web part file (for example `MyWebPart.ts`), import the custom field:
```javascript
import { PropertyFieldIconPicker } from './controls/PropertyFieldIconPicker';
```

3) In your web part constructor, bind the onPropertyChange method:
```javascript
this.onPropertyChange = this.onPropertyChange.bind(this);
```

4) Create a new property for your web part normally as a string.
For this example, the property is called 'font':
```javascript
export interface ICustomFieldsWebPartWebPartProps {
  icon: string;
}
```

5) Add a PropertyFieldIconPicker in your Web Part properties to map on this property:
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
                PropertyFieldIconPicker('icon', {
                  label: strings.IconFieldLabel,
                  initialValue: this.properties.icon,
                  orderAlphabetical: true,
                  onPropertyChange: this.onPropertyChange
                })
              ]
            }
          ]
        }
      ]
    };
```

### About the PropertyFieldIconPicker properties

With the PropertyFieldIconPicker you can define the following properties:
* **label** (mandatory): Defines the label displayed on top of the control
* **initialValue** (optional): Defines the selected icon by default
* **orderAlphabetical** (optional): Defines if the icons are ordered alphabetically or not
* **preview** (optional): Defines if the control will render a classical dropdown list or an advanced list with Icons preview. Default is true
* **onPropertyChange** (mandatory): Sets the function of the WP to raise when the property's value changed. You must map with the onPropertyChange method of your web part object

### Known limitations

This custom field has the following limitations :
* In Non-Reactive mode, the 'Apply' button of the web part properties is not automatically enabled when you're selecting a new value
