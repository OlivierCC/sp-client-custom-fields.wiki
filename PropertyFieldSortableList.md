This control generates a sortable list in your client side web part property pane for SPFx:

![PropertyFieldSortableList](/OlivierCC/sp-client-custom-fields/raw/master/assets/PropertyFieldSortableList.gif)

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
import { PropertyFieldSortableList, ISortableListOrder } from 'sp-client-custom-fields/lib/PropertyFieldSortableList';
```

3) In your web part constructor, bind the onPropertyChange method:
```javascript
this.onPropertyPaneFieldChanged = this.onPropertyPaneFieldChanged.bind(this);
```

4) Create a new property for your web part normally as a string.
For this example, the property is called 'sortableListItems':
```javascript
export interface ICustomFieldsWebPartWebPartProps {
  sortableListItems: string[];
}
```

5) Add a PropertyFieldPassword in your Web Part properties to map on this property:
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
                PropertyFieldSortableList('sortableListItems', {
                  label: strings.SortableListFieldLabel,
                  items: [
                    {'key': 'Option1', 'text': 'Option 1'},
                    {'key': 'Option2', 'text': 'Option 2'},
                    {'key': 'Option3', 'text': 'Option 3'},
                    {'key': 'Option4', 'text': 'Option 4'},
                    {'key': 'Option5', 'text': 'Option 5'}
                  ],
                  selectedItems: this.properties.sortableListItems,
                  sortBy: ISortableListOrder.Text,
                  onPropertyChange: this.onPropertyPaneFieldChanged,
                  properties: this.properties,
                  disabled: false,
                  onGetErrorMessage: null,
                  deferredValidationTime: 0,
                  key: 'sortableListFieldId'
                })
              ]
            }
          ]
        }
      ]
    };
```

### About the PropertyFieldSortableList properties

With the PropertyFieldSortableList you can define the following properties:
* **label** (mandatory): Defines the label displayed on top of the Password control
* **items** (mandatory): Defines the object list of items to select. Must be a collection of objects with `key` and `text` properties.
* **selectedItems** (optional): Defines the default selected values. Normally, you should map this property with your web part field value
* **sortBy** (optional): Defines the sort by criteria (default is `Text`). You can decide if you want to sort by `Key`or by `Text`
* **onPropertyChange** (mandatory): Sets the function of the WP to raise when the property's value changed. You must map with the onPropertyPaneFieldChanged method of your web part object
* **properties** (mandatory): Defines the Web Part properties. You must always map this property to the properties collection of your Web Part object
* **disabled** (optional): Whether the property pane field is enabled or not.
* **onGetErrorMessage** (optional): The method is used to get the validation error message and determine whether the input value is valid or not. See [this documentation](https://dev.office.com/sharepoint/docs/spfx/web-parts/guidance/validate-web-part-property-values) to learn how to use it
* **deferredValidationTime** (optional): Custom Field will start to validate after users stop typing for `deferredValidationTime` milliseconds. Default value is 200.
* **key** (mandatory):  An UNIQUE key indicates the identity of this control.

### Known limitations

This custom field has the following limitations :
* In Non-Reactive mode, the 'Apply' button of the web part properties is not automatically enabled when you're selecting a new value
