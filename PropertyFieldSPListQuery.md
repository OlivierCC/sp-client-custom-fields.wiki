This control insert a SharePoint List Query property field in your client side web part for SPFx. The goal of this field is to have a visual editor to build a SharePoint REST query over a list. The user can choose the list, the order by column, add filters, etc. and the custome field will build a REST and read-to-use web query URL that you can use to get the list items and display it.

![PropertyFieldSPListQuery](/OlivierCC/sp-client-custom-fields/raw/master/assets/PropertyFieldSPListQuery.gif)

This field returns REST Query as for example:
```javascript
https://contoso.sharepoint.com/sites/devcenter/_api/lists(guid'b6e45094-3bf6-4453-9e90-56dddd1a2f61')/items?$orderBy=Created%20asc&$top=20&$filters=FileSizeDisplay%20Lt%20'1000'
```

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
import { PropertyFieldSPListQuery, PropertyFieldSPListQueryOrderBy } from 'sp-client-custom-fields/lib/PropertyFieldSPListQuery';
```

3) In your web part constructor, bind the onPropertyChange method:
```javascript
this.onPropertyPaneFieldChanged = this.onPropertyPaneFieldChanged.bind(this);
```

4) Create a new property for your web part normally as a string.
For this example, the property is called 'list':
```javascript
export interface ICustomFieldsWebPartWebPartProps {
  query: string;
}
```

5) Add a PropertyFieldSPListPicker in your Web Part properties to map on this property:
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
                PropertyFieldSPListQuery('query', {
                  label: strings.QueryFieldLabel,
                  query: this.properties.query,
                  includeHidden: false,
                  //baseTemplate: 109,
                  orderBy: PropertyFieldSPListQueryOrderBy.Title,
                  showOrderBy: true,
                  showMax: true,
                  showFilters: true,
                  max: 50,
                  onPropertyChange: this.onPropertyPaneFieldChanged,
                  context: this.context,
                  properties: this.properties,
                  disabled: false,
                  onGetErrorMessage: null,
                  deferredValidationTime: 0,
                  key: 'spListQueryFieldId'
                })
              ]
            }
          ]
        }
      ]
    };
```

### About the PropertyFieldSPListQuery properties

With the PropertyFieldSPListQuery you can define the following properties:
* **label** (mandatory): Defines the label displayed on top of the SPListPicker control
* **query** (optional): Defines the default value
* **includeHidden** (optional): Defines if you want be able to select hidden lists or not
* **baseTemplate** (optional): Defines the type of list to select (for example to filter only on document libraries, picture librairies, etc.). You must enter the kind number, for example 109 for picture libs. You can find a complete list of BaseTemplates here : https://msdn.microsoft.com/fr-fr/library/microsoft.sharepoint.splisttemplatetype.aspx
* **orderBy** (optional): Defines how to sort the list. The value can be PropertyFieldSPListQueryOrderBy.Title or PropertyFieldSPListQueryOrderBy.Id
* **showOrderBy** (optional): Defines if the fields "Order by" and "Arranged" are displayed or not
* **showMax** (optional): Defines if the max slider is displayed or not
* **showFilters** (optional): Defines if the add filters button is available or not
* **max** (optional): Defines the max value of the slider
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
* While loading lists, the dropdown control is empty and there are no messages