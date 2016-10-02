This sample shows how to include a SharePoint Folder Picker custom field in your client side web part for SPFx:

![PropertyFieldSPFolderPicker](/OlivierCC/sp-client-custom-fields/raw/master/assets/PropertyFieldSPFolderPicker.gif)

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
import { PropertyFieldSPFolderPicker} from 'sp-client-custom-fields/lib/PropertyFieldSPFolderPicker';
```

3) In your web part constructor, bind the onPropertyChange method:
```javascript
this.onPropertyChange = this.onPropertyChange.bind(this);
```
4) Create a new property for your web part normally of type string. For this example, the property is called 'folder'

5) Add a PropertyFieldSPFolderPicker in your Web Part properties to map on this property:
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
                PropertyFieldSPFolderPicker('folder', {
                  label: strings.SPFolderFieldLabel,
                  initialFolder: this.properties.folder,
                  //baseFolder: '/sites/mysitesample/_catalogs',
                  context: this.context,
                  onPropertyChange: this.onPropertyChange
                }),
              ]
            }
          ]
        }
      ]
    };
```
6) Add the PropertyFieldSPFolderPickerlabels to your localization files. To do that include the labels definitions to your files called
`src/webparts/yourwebpart/loc/mystrings.d.ts` and `src/webparts/yourwebpart/loc/en-us.js` (or any other langage).
You can find the complete list of labels to add in the sample files
[mystrings.d.ts](./src/webparts/customFieldsWebPart/loc/mystrings.d.ts) and
[en-us.js](./src/webparts/customFieldsWebPart/loc/en-us.js) of this sample.
Open the file `src/webparts/yourwebpart/controls/PropertyFieldSPFolderPicker.ts` and modify
in the following line with the right localization module's name of your solution:
```javascript
import * as strings from 'customFieldsWebPartStrings';
```

## About the PropertyFieldSPFolderPicker properties

With the PropertyFieldSPFolderPicker you can define the following properties:
* **label** (mandatory): Defines the label displayed on top of the control
* **initialFolder** (optional): Defines the default selected folder of the control. You should use the value of the mapped property of the WP property bag
* **baseFolder** (optional): Defines the root folder for the control. By default, the root folder is the current web site folder. You can change this value to restrict the folder picker experience only on a specified folders hierarchy
* **onPropertyChange** (mandatory): Sets the function of the WP to raise when the property's value changed. You must map with the onPropertyChange method of your web part object

## Known limitations

This custom field has the following limitations :
* In Non-Reactive mode, the 'Apply' button of the web part properties is not automatically enabled when you're selecting a new date
* The hidden folders (as '_catalogs', etc.) are displayed
* The hidden folders inside libs (as 'Forms', etc.) are displayed

