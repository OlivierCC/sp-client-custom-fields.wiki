# How to install sp-client-custom-fields in your Web Part ?

To install this library is your project, open a command line and execute this command in your WebPart's folder:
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
Execute gulp in the command line
```bash
gulp
```

**You are now ready to use a custom property field in your web part!** It's really easy to add a custom property field in your project, you can read any property documentation bellow to view how to do that.

# How to use a custom property field ?

For example to use the DatePicker control, open your web part file (for example `MyWebPart.ts`), import the custom field:
```javascript
import { PropertyFieldDatePicker } from 'sp-client-custom-fields/lib/PropertyFieldDatePicker';
```
In your web part constructor, bind the onPropertyChange method:
```javascript
this.onPropertyPaneFieldChanged = this.onPropertyPaneFieldChanged.bind(this);
```
Create a new property for your web part normally of type string. For this example, the property is called 'date'

Add a PropertyFieldDatePicker in your Web Part properties to map on this property:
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
                PropertyFieldDatePicker('date', {
                  label: strings.DateFieldLabel,
                  initialDate: this.properties.date,
                  onPropertyChange: this.onPropertyPaneFieldChanged,
                  properties: this.properties
                })
              ]
            }
          ]
        }
      ]
    };
```

# How to update ?

To update the `sp-client-custom-fields`, you can execute the following command:
```
npm update sp-client-custom-fields
```
