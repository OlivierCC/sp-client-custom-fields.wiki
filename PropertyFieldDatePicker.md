This sample shows how to include a DatePicker custom field in your client side web part for SPFx:

![PropertyFieldDatePicker](/OlivierCC/sp-client-custom-fields/raw/master/assets/PropertyFieldDatePicker.gif)

## How to use this custom field in your project

To use this custom field in your solution, follow these steps :

1) Include in your solution the `/controls` directory with the `PropertyFieldDatePicker.ts` and `PropertyFieldDatePickerHost.tsx` files

2) In you web part file (for example `MyWebPart.ts`), import the custom field:
```javascript
import { PropertyFieldDatePicker } from './controls/PropertyFieldDatePicker';
```

3) In your web part constructor, bind the onPropertyChange method:
```javascript
this.onPropertyChange = this.onPropertyChange.bind(this);
```
4) Create a new property for your web part normally of type string. For this example, the property is called 'date'

5) Add a PropertyFieldDatePicker in your Web Part properties to map on this property:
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
                PropertyPaneTextField('description', {
                  label: strings.DescriptionFieldLabel
                }),
                PropertyFieldDatePicker('date', {
                  label: strings.DateFieldLabel,
                  initialDate: this.properties.date,
                  onPropertyChange: this.onPropertyChange
                })
              ]
            }
          ]
        }
      ]
    };
```
6) Add the PropertyFieldDatePicker labels to your localization files. This is to add to your solution the
localized labels for months, days, etc. To do that include the labels definitions to your files called
`src/webparts/yourwebpart/loc/mystrings.d.ts` and `src/webparts/yourwebpart/loc/en-us.js` (or any other langage).
You can find the complete list of labels to add in the sample files
[mystrings.d.ts](./src/webparts/customFieldsWebPart/loc/mystrings.d.ts) and
[en-us.js](./src/webparts/customFieldsWebPart/loc/en-us.js) of this sample.
Open the file `src/webparts/yourwebpart/controls/PropertyFieldDatePicker.ts` and modify
in the following line with the right localization module's name of your solution:
```javascript
import * as strings from 'customFieldsWebPartStrings';
```

## About the PropertyFieldDatePicker properties

With the PropertyFieldDatePicker you can define the following properties:
* **label** (mandatory): Defines the label displayed on top of the DatePicker control
* **initialDate** (optional): Defines the default value of the control. You should use the value of the mapped property of the WP property bag
* **onPropertyChange** (mandatory): Sets the function of the WP to raise when the property's value changed. You must map with the onPropertyChange method of your web part object
* **formatDate** (optional): Sets a method used to format as you want your date property (see the sample bellow)

If you want to define a specific Date format, you can define the formatDate function as follow:

```javascript
  private formatDateIso(date: Date): string {
    return date.toISOString();
  }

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
                PropertyFieldDatePicker('date2', {
                  label: strings.DateFieldLabel,
                  initialDate: this.properties.date2,
                  formatDate: this.formatDateIso,
                  onPropertyChange: this.onPropertyChange
                })
              ]
            }
          ]
        }
      ]
    };
```

## Known limitations

This custom field has the following limitations :
* In Non-Reactive mode, the 'Apply' button of the web part properties is not automatically enabled when you're selecting a new date

