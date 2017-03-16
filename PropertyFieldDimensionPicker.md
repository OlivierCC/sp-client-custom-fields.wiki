This control insert a Dimension Picker property field in your client side web part for SPFx:

![PropertyFieldDimensionPicker](/OlivierCC/sp-client-custom-fields/raw/master/assets/PropertyFieldDimensionPicker.gif)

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
import { PropertyFieldDimensionPicker } from 'sp-client-custom-fields/lib/PropertyFieldDimensionPicker';
```

3) In your web part constructor, bind the onPropertyPaneFieldChanged method:
```javascript
this.onPropertyPaneFieldChanged = this.onPropertyPaneFieldChanged.bind(this);
```

4) Create a new property for your web part normally as a collection of IPropertyFieldDimension.
For this example, the property is called 'dimension':
```javascript
import { IPropertyFieldDimension } from 'sp-client-custom-fields/lib/PropertyFieldDimensionPicker';

export interface ICustomFieldsWebPartWebPartProps {
  dimension: IPropertyFieldDimension;
}
```

5) Add a PropertyFieldDimensionPicker in your Web Part properties to map on this property:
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
                PropertyFieldDimensionPicker('dimension', {
                  label: strings.DimensionFieldLabel,
                  initialValue: this.properties.dimension,
                  preserveRatio: true,
                  preserveRatioEnabled: true,
                  onPropertyChange: this.onPropertyPaneFieldChanged,
                  properties: this.properties,
                  disabled: false,
                  onGetErrorMessage: null,
                  deferredValidationTime: 0,
                  key: 'dimensionFieldId'
                })
              ]
            }
          ]
        }
      ]
    };
```

## About the PropertyFieldDimensionPicker properties

With the PropertyFieldDimensionPicker you can define the following properties:
* **label** (mandatory): Defines the label displayed on top of the PeoplePicker control
* **context** (mandatory): Defines the webpart context, you should use this.context
* **onPropertyChange** (mandatory): Sets the function of the WP to raise when the property's value changed. You must map with the onPropertyPaneFieldChanged method of your web part object
* **properties** (mandatory): Defines the Web Part properties. You must always map this property to the properties collection of your Web Part object
* **initialValue** (optional): Defines the default dimension
* **preserveRatio** (optional): Whether the aspect ratio is checked or not by default. Default value is true.
* **preserveRatioEnabled** (optional): Whether the aspect ratio checkbox is available or not. Default value is true.
* **onGetErrorMessage** (optional): The method is used to get the validation error message and determine whether the input value is valid or not. See [this documentation](https://dev.office.com/sharepoint/docs/spfx/web-parts/guidance/validate-web-part-property-values) to learn how to use it
* **deferredValidationTime** (optional): Custom Field will start to validate after users stop typing for `deferredValidationTime` milliseconds. Default value is 200.
* **key** (mandatory):  An UNIQUE key indicates the identity of this control.

## Known limitations

This custom field has the following limitations :
* In Non-Reactive mode, the 'Apply' button of the web part properties is not automatically enabled when you're selecting people
