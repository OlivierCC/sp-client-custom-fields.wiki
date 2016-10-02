This sample shows how to include a Display Mode custom field in your client side web part for SPFx:

![PropertyFieldDisplayMode](/OlivierCC/sp-client-custom-fields/raw/master/assets/PropertyFieldDisplayMode.gif)

## How to use this custom field in your project

To use this custom field in your solution, follow these steps :

1) Include in your solution the `/controls` directory with the `PropertyFieldDisplayMode.ts` and `PropertyFieldDisplayModeHost.tsx` files

2) In you web part file (for example `MyWebPart.ts`), import the custom field:
```javascript
import { PropertyFieldDisplayMode } from './controls/PropertyFieldDisplayMode';
```

3) In your web part constructor, bind the onPropertyChange method:
```javascript
this.onPropertyChange = this.onPropertyChange.bind(this);
```

4) Create a new property for your web part normally as a string.
For this example, the property is called 'color':
```javascript
export interface ICustomFieldsWebPartWebPartProps {
  displayMode: string;
}
```

5) Add a PropertyFieldDisplayMode in your Web Part properties to map on this property:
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
                PropertyFieldDisplayMode('displayMode', {
                  label: strings.DisplayModeFieldLabel,
                  initialValue: this.properties.displayMode,
                  onPropertyChange: this.onPropertyChange
                })
              ]
            }
          ]
        }
      ]
    };
```

### About the PropertyFieldDisplayMode properties

With the PropertyFieldDisplayMode you can define the following properties:
* **label** (mandatory): Defines the label displayed on top of the Password control
* **initialValue** (optional): Defines the selected mode by default
* **onPropertyChange** (mandatory): Sets the function of the WP to raise when the property's value changed. You must map with the onPropertyChange method of your web part object

### Known limitations

This custom field has the following limitations :
* In Non-Reactive mode, the 'Apply' button of the web part properties is not automatically enabled when you're selecting a new value
