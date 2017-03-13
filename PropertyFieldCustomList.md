This control insert a custom list of items picker in your client side web part for SPFx. With this field, you can ask to the user to select a list of data based on fields on different types as string, number, boolean, font, image, etc. All the data of this list are stored as Web Part property as a collection of objects based on the defined fields.

![PropertyFieldCustomList](/OlivierCC/sp-client-custom-fields/raw/master/assets/PropertyFieldCustomList.gif)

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
import { PropertyFieldCustomList } from 'sp-client-custom-fields/lib/PropertyFieldCustomList';
```

3) In your web part constructor, bind the onPropertyChange method:
```javascript
this.onPropertyPaneFieldChanged = this.onPropertyPaneFieldChanged.bind(this);
```

4) Create a new property for your web part normally as a string.
For this example, the property is called 'color':
```javascript
export interface ICustomFieldsWebPartWebPartProps {
  customList: string;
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
                PropertyFieldCustomList('customList', {
                  label: strings.CustomListFieldLabel,
                  value: this.properties.customList,
                  headerText: "Manage News",
                  fields: [
                    { title: 'News Title', required: true, type: CustomListFieldType.string },
                    { title: 'Sub title', required: true, type: CustomListFieldType.string },
                    { title: 'Link', required: false, type: CustomListFieldType.string, hidden: true },
                    { title: 'Order', required: true, type: CustomListFieldType.number },
                    { title: 'Active', required: false, type: CustomListFieldType.boolean },
                    { title: 'Start Date', required: false, type: CustomListFieldType.date, hidden: true },
                    { title: 'End Date', required: false, type: CustomListFieldType.date, hidden: true },
                    { title: 'Picture', required: false, type: CustomListFieldType.picture, hidden: true }
                    /* Examples of additional field types
                    { title: 'Font', required: false, type: CustomListFieldType.font, hidden: true },
                    { title: 'Font size', required: false, type: CustomListFieldType.fontSize, hidden: true },
                    { title: 'Icon', required: false, type: CustomListFieldType.icon, hidden: true },
                    { title: 'Password', required: false, type: CustomListFieldType.password, hidden: true },
                    { title: 'Users', required: false, type: CustomListFieldType.users, hidden: true },
                    { title: 'Color', required: false, type: CustomListFieldType.color, hidden: true },
                    { title: 'List', required: false, type: CustomListFieldType.list, hidden: true },
                    { title: 'Picture', required: false, type: CustomListFieldType.picture, hidden: true },
                    { title: 'Document', required: false, type: CustomListFieldType.document, hidden: true },
                    { title: 'Folder', required: false, type: CustomListFieldType.folder, hidden: true }
                    */
                  ],
                  onPropertyChange: this.onPropertyPaneFieldChanged,
                  properties: this.properties,
                  context: this.context,
                  disabled: false,
                  key: 'customListFieldId'
                })
              ]
            }
          ]
        }
      ]
    };
```

## About the PropertyFieldCustomList properties

With the PropertyFieldCustomList you can define the following properties:
* **label** (mandatory): Defines the label displayed on top of the Password control
* **value** (optional): Defines the selected value by default
* **headerText** (mandatory): Defines the popin title 
* **onPropertyChange** (mandatory): Sets the function of the WP to raise when the property's value changed. You must map with the onPropertyPaneFieldChanged method of your web part object
* **properties** (mandatory): Defines the Web Part properties. You must always map this property to the properties collection of your Web Part object
* **disabled** (optional): Whether the property pane field is enabled or not.
* **key** (mandatory):  An UNIQUE key indicates the identity of this control.
* **fields** (mandatory): Defines the fields of the list. 

Each field must have the following properties:
* **title**: Field's title
* **required**: Indicates if the field is mandatory in the forms
* **type**: Defines the field's type (see bellow the available types list)
* **hidden**: Indicates if the field appears in form, but not in the list view


The field can have the following types :
* `CustomListFieldType.string`: Classical textbox
* `CustomListFieldType.number`: Classical textbox with only numbers (HTML5)
* `CustomListFieldType.boolean`: Classical yes or no radio button
* `CustomListFieldType.date`: Date Picker (https://github.com/OlivierCC/spfx-custom-fields/wiki/PropertyFieldDatePicker)
* `CustomListFieldType.datetime`: Date Time Picker (https://github.com/OlivierCC/spfx-custom-fields/wiki/PropertyFieldDateTimePicker)
* `CustomListFieldType.font`: Font Picker (https://github.com/OlivierCC/spfx-custom-fields/wiki/PropertyFieldFontPicker)
* `CustomListFieldType.fontSize`: Font Size Picker (https://github.com/OlivierCC/spfx-custom-fields/wiki/PropertyFieldFontSizePicker)
* `CustomListFieldType.icon`: Icon Picker (https://github.com/OlivierCC/spfx-custom-fields/wiki/PropertyFieldIconPicker)
* `CustomListFieldType.password`: Password Picker (https://github.com/OlivierCC/spfx-custom-fields/wiki/PropertyFieldPassword)
* `CustomListFieldType.color`: Color Picker (https://github.com/OlivierCC/spfx-custom-fields/wiki/PropertyFieldColorPicker)
* `CustomListFieldType.users`: People Picker (https://github.com/OlivierCC/spfx-custom-fields/wiki/PropertyFieldPeoplePicker)
* `CustomListFieldType.list`: SharePoint List Picker (https://github.com/OlivierCC/spfx-custom-fields/wiki/PropertyFieldSPListPicker)
* `CustomListFieldType.picture`: SharePoint Picture (https://github.com/OlivierCC/spfx-custom-fields/wiki/PropertyFieldPicturePicker)
* `CustomListFieldType.document`: SharePoint Document (https://github.com/OlivierCC/spfx-custom-fields/wiki/PropertyFieldDocumentPicker)
* `CustomListFieldType.folder`: SharePoint Folder (https://github.com/OlivierCC/spfx-custom-fields/wiki/PropertyFieldSPFolderPicker)

## PropertyFieldCustomList returned result

The PropertyFieldCustomList field returns an instance of an objects collection. These objects are formed as you define in the `fields` property. Imagine that you define a field collection as follow:

```javascript
fields: [
{ title: 'News Title', required: true, type: CustomListFieldType.string },
{ title: 'Sub title', required: true, type: CustomListFieldType.string },
{ title: 'Link', required: false, type: CustomListFieldType.string, hidden: true },
{ title: 'Order', required: true, type: CustomListFieldType.number },
{ title: 'Active', required: false, type: CustomListFieldType.boolean },
{ title: 'Start Date', required: false, type: CustomListFieldType.date, hidden: true },
{ title: 'End Date', required: false, type: CustomListFieldType.date, hidden: true },
{ title: 'Picture', required: false, type: CustomListFieldType.picture, hidden: true }
]
```

The value of the field will be a JSON representation of a collection, as for example :

```javascript
[{"News Title":"Praesent finibus consectetur elit","Sub title":"Maecenas egestas nulla non ex consectetur, et porta quam bibendum. Donec maximus quis nulla","Link":"http://www.microsoft.com","Order":"2","Active":"true","Start Date":"Thu Sep 08 2016","End Date":"Thu Oct 20 2016","Picture":""},{"News Title":"Duis lobortis, augue eget auctor","Sub title":"Nullam sollicitudin elementum erat id commodo. Integer et vehicula diam","Link":"http://","Order":"1","Active":"true","Start Date":"Mon Sep 05 2016","End Date":"","Picture":""},{"News Title":"Nunc vel consectetur turpis","Sub title":" Ut nec diam a nisl mollis porta. Nam pharet","Link":"","Order":"3","Active":"","Start Date":"","End Date":"","Picture":""},{"News Title":"Duis posuere tempus neque","Sub title":"esque mollis arcu. Aenean leo ligula, ullamcorpe","Link":"","Order":"4","Active":"false","Start Date":"","End Date":"","Picture":""}]
```

## Known limitations

This custom field has the following limitations :
* In Non-Reactive mode, the 'Apply' button of the web part properties is not automatically enabled when you're selecting a new value
