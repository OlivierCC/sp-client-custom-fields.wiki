This control insert a Rich Text Box property field in your client side web part for SPFx. You can edit the text as an HTML Editor with WYSIWYG features. This custom field used the JavaScript plugin [FCKEditor](http://ckeditor.com/).

![PropertyFieldRichTextBox](/OlivierCC/sp-client-custom-fields/raw/master/assets/PropertyFieldRichTextBox.gif)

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
import { PropertyFieldRichTextBox } from 'sp-client-custom-fields/lib/PropertyFieldRichTextBox';
```

3) In your web part constructor, bind the onPropertyChange method:
```javascript
this.onPropertyPaneFieldChanged = this.onPropertyPaneFieldChanged.bind(this);
```

4) Create a new property for your web part normally as a string.
For this example, the property is called 'password':
```javascript
export interface ICustomFieldsWebPartWebPartProps {
  richTextBox: string;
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
                PropertyFieldRichTextBox('richTextBox', {
                  label: strings.RichTextBoxFieldLabel,
                  initialValue: this.properties.richTextBox,
                  inline: false,
                  minHeight: 100,
                  mode: 'basic', //'basic' or 'standard' or 'full'
                  onPropertyChange: this.onPropertyPaneFieldChanged,
                  properties: this.properties,
                  disabled: false,
                  onGetErrorMessage: null,
                  deferredValidationTime: 0,
                  key: 'richFieldId'
                })
              ]
            }
          ]
        }
      ]
    };
```

### About the PropertyFieldRichTextBoxproperties

With the PropertyFieldRichTextBoxyou can define the following properties:
* **label** (mandatory): Defines the label displayed on top of the Password control
* **initialValue** (optional): Defines the selected password by default
* **mode** (optional): Defines the size of the toolbar and the number of toolbar icons available. The value can be 'basic' or 'standard' or 'full'
* **inline** (optional): Defines if the editor must appears on top of the textarea or over the textarea. View bellow the sample renders 
* **minHeight** (optional): Defines the min height in pixels 
* **onPropertyChange** (mandatory): Sets the function of the WP to raise when the property's value changed. You must map with the onPropertyPaneFieldChanged method of your web part object
* **properties** (mandatory): Defines the Web Part properties. You must always map this property to the properties collection of your Web Part object
* **disabled** (optional): Whether the property pane field is enabled or not.
* **onGetErrorMessage** (optional): The method is used to get the validation error message and determine whether the input value is valid or not. See [this documentation](https://dev.office.com/sharepoint/docs/spfx/web-parts/guidance/validate-web-part-property-values) to learn how to use it
* **deferredValidationTime** (optional): Custom Field will start to validate after users stop typing for `deferredValidationTime` milliseconds. Default value is 200.
* **key** (mandatory):  An UNIQUE key indicates the identity of this control.

### Mode = Basic & Inline = false
![BasicClassic](/OlivierCC/sp-client-custom-fields/raw/master/assets/OverviewRichTextBoxBasicClassic.png)

### Mode = Standard & Inline = false
![StandardClassic](/OlivierCC/sp-client-custom-fields/raw/master/assets/OverviewRichTextBoxStandardClassic.png)

### Mode = Full & Inline = false
![FullClassic](/OlivierCC/sp-client-custom-fields/raw/master/assets/OverviewRichTextBoxFullClassic.png)

### Mode = Basic & Inline = true
![BasicInline](/OlivierCC/sp-client-custom-fields/raw/master/assets/OverviewRichTextBoxBasicInline.png)

### Mode = Standard & Inline = true
![StandardInline](/OlivierCC/sp-client-custom-fields/raw/master/assets/OverviewRichTextBoxStandardInline.png)

### Mode = Full & Inline = true
![FullInline](/OlivierCC/sp-client-custom-fields/raw/master/assets/OverviewRichTextBoxFullInline.png)

### Known limitations

This custom field has the following limitations :
* In Non-Reactive mode, the 'Apply' button of the web part properties is not automatically enabled when you're selecting a new value
