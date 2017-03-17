This control generates a DropDown TreeView property field in your client side web part for SPFx:

![PropertyFieldDropDownTreeView](/OlivierCC/sp-client-custom-fields/raw/master/assets/PropertyFieldDropDownTreeView.gif)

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
import { PropertyFieldDropDownTreeView } from 'sp-client-custom-fields/lib/PropertyFieldDropDownTreeView';
```

3) In your web part constructor, bind the onPropertyChange method:
```javascript
this.onPropertyPaneFieldChanged = this.onPropertyPaneFieldChanged.bind(this);
```

4) Create a new property for your web part normally as a string.
For this example, the property is called 'dropDownTreeView':
```javascript
export interface ICustomFieldsWebPartWebPartProps {
  dropDownTreeView: string[];
}
```

5) Add a PropertyFieldDropDownTreeView in your Web Part properties to map on this property:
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
                PropertyFieldDropDownTreeView('dropDownTreeView', {
                  label: strings.DropDownTreeViewFieldLabel,
                  tree: [
                    {
                      id: 'Analytics', label: 'Analytics',
                      children: [
                        {
                          id: 'Market analyses', label: 'Market analyses',
                          collapsed: true,
                          children: [{
                            id: 'Key-on-screen.jpg', label: 'Key-on-screen.jpg',
                            leaf: true
                          }]
                        },
                        {
                          id: 'Northwind marketing', label: 'Northwind marketing',
                          children: [{
                            id: 'New Product Overview.pptx',
                            label: 'New Product Overview.pptx',
                            leaf: true
                          }, {
                            id: 'RD Expenses Q1 to Q3.xlsx', label: 'RD Expenses Q1 to Q3.xlsx',
                            leaf: true
                          }, {
                            id: 'Sat Survey.xlsx', label: 'Sat Survey.xlsx',
                            leaf: true
                          }]
                        },
                        {
                          id: 'Project Budget Audit.docx', label: 'Project Budget Audit.docx',
                          leaf: true
                        }, {
                          id: 'Engineering Costs Q1.pptx', label: 'Engineering Costs Q1.pptx',
                          leaf: true
                        }]
                    },
                    {
                      id: 'Notebooks', label: 'Notebooks',
                      children: [{
                        id: 'New Project Timeline.docx', label: 'New Project Timeline.docx',
                        leaf: true
                      }, {
                        id: 'Marketing Video.mp4', label: 'Marketing Video.mp4',
                        leaf: true
                      }, {
                        id: 'Meeting Audio Record.mp3', label: 'Meeting Audio Record.mp3',
                        leaf: true
                      }]
                    }
                  ],
                  selectedNodesIDs: this.properties.dropDownTreeView,
                  allowMultipleSelections: true,
                  allowFoldersSelections: false,
                  nodesPaddingLeft: 15,
                  checkboxEnabled: true,
                  onPropertyChange: this.onPropertyPaneFieldChanged,
                  properties: this.properties,
                  disabled: false,
                  onGetErrorMessage: null,
                  deferredValidationTime: 0,
                  key: 'dropDownTreeViewFieldId'
                })
              ]
            }
          ]
        }
      ]
    };
```

### About the PropertyFieldDropDownTreeView properties

With the PropertyFieldDropDownTreeView you can define the following properties:
* **label** (mandatory): Defines the label displayed on top of the control
* **tree** (mandatory): Tree root nodes (see node definition bellow)
* **selectedNodesIDs** (optional): Default selected nodes ids
* **allowMultipleSelections** (optional): Defines if the user can select multiple nodes or not (default is `false')
* **allowFoldersSelections** (optional): Defines if the user can select a folder or only leaf (default is `true`)
* **nodesPaddingLeft** (optional): Defines the nodes padding left. Default value is `20` pixels
* **checkboxEnabled** (optional): Defines if a checkbox is displayed with the item (default is `true`)
* **onPropertyChange** (mandatory): Sets the function of the WP to raise when the property's value changed. You must map with the onPropertyPaneFieldChanged method of your web part object
* **properties** (mandatory): Defines the Web Part properties. You must always map this property to the properties collection of your Web Part object
* **disabled** (optional): Whether the property pane field is enabled or not.
* **onGetErrorMessage** (optional): The method is used to get the validation error message and determine whether the input value is valid or not. See [this documentation](https://dev.office.com/sharepoint/docs/spfx/web-parts/guidance/validate-web-part-property-values) to learn how to use it
* **deferredValidationTime** (optional): Custom Field will start to validate after users stop typing for `deferredValidationTime` milliseconds. Default value is 200.
* **key** (mandatory):  An UNIQUE key indicates the identity of this control.

### Nodes properties

A node in the tree is an object with the following properties:
* **id** (mandatory): Node's ID (must be unique)
* **label** (mandatory): Node's Label
* **collapsed** (optional): Boolean to define if the node is collapsed or not (default is false)
* **leaf** (optional): Boolean to define if the node is a leaf or not
* **pictureUrl** (optional): Node's picture URL. Note: the image size will be always 18px x 18px.
* **selectedPictureUrl** (optional): Node's picture URL used when the node is selected. If empty, the pictureUrl will be used. Note: the image size will be always 18px x 18px.
* **expandedPictureUrl** (optional): Node's picutre URL used when the node is a folder and when the node is expanded. If empty, the pictureUrl will be used. Note: the image size will be always 18px x 18px.
* **children** (optional): Array of child nodes

### Known limitations

This custom field has the following limitations :
* In Non-Reactive mode, the 'Apply' button of the web part properties is not automatically enabled when you're selecting a new value
