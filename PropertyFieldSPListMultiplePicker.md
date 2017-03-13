This control insert a SharePoint List Picker property field in your client side web part for SPFx:

![PropertyFieldSPListMultiplePicker](/OlivierCC/sp-client-custom-fields/raw/master/assets/PropertyFieldSPListMultiplePicker.gif)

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
import { PropertyFieldSPListMultiplePicker, PropertyFieldSPListPickerOrderBy } from 'sp-client-custom-fields/lib/PropertyFieldSPListMultiplePicker';
```

3) In your web part constructor, bind the onPropertyChange method:
```javascript
this.onPropertyPaneFieldChanged = this.onPropertyPaneFieldChanged.bind(this);
```

4) Create a new property for your web part normally as a collection of strings.
For this example, the property is called 'listCollection':
```javascript
export interface ICustomFieldsWebPartWebPartProps {
  listCollection: string[];
}
```

5) Add a PropertyFieldSPListMultiplePicker in your Web Part properties to map on this property:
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
                PropertyFieldSPListMultiplePicker('listCollection', {
                  label: strings.SPListFieldLabel,
                  selectedLists: this.properties.listCollection,
                  includeHidden: false,
                  //baseTemplate: 109,
                  orderBy: PropertyFieldSPListPickerOrderBy.Title,
                  onPropertyChange: this.onPropertyPaneFieldChanged,
                  context: this.context,
                  properties: this.properties,
                  disabled: false,
                  onGetErrorMessage: null,
                  deferredValidationTime: 0,
                  key: 'listCollectionFieldId'
                })
              ]
            }
          ]
        }
      ]
    };
```

### About the PropertyFieldSPListMultiplePicker properties

With the PropertyFieldSPListMultiplePicker you can define the following properties:
* **label** (mandatory): Defines the label displayed on top of the SPListPicker control
* **selectedLists** (optional): Defines the selected lists by default
* **includeHidden** (optional): Defines if you want be able to select hidden lists or not
* **baseTemplate** (optional): Defines the type of list to select (for example to filter only on document libraries, picture librairies, etc.). You must enter the kind number, for example 109 for picture libs. You can find a complete list of BaseTemplates here : https://msdn.microsoft.com/fr-fr/library/microsoft.sharepoint.splisttemplatetype.aspx
* **orderBy** (optional): Defines how to sort the list. The value can be PropertyFieldSPListPickerOrderBy.Title or PropertyFieldSPListPickerOrderBy.Id
* **context** (mandatory): Defines the webpart context, you should use this.context
* **onPropertyChange** (mandatory): Sets the function of the WP to raise when the property's value changed. You must map with the onPropertyPaneFieldChanged method of your web part object
* **properties** (mandatory): Defines the Web Part properties. You must always map this property to the properties collection of your Web Part object
* **disabled** (optional): Whether the property pane field is enabled or not.
* **onGetErrorMessage** (optional): The method is used to get the validation error message and determine whether the input value is valid or not. See [this documentation](https://dev.office.com/sharepoint/docs/spfx/web-parts/guidance/validate-web-part-property-values) to learn how to use it
* **deferredValidationTime** (optional): Custom Field will start to validate after users stop typing for `deferredValidationTime` milliseconds. Default value is 200.
* **key** (mandatory):  An UNIQUE key indicates the identity of this control.

### Known limitations

This custom field has the following limitations :
* In Non-Reactive mode, the 'Apply' button of the web part properties is not automatically enabled when you're selecting a new value
