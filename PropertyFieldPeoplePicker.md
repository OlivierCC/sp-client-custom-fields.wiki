This control insert a PeoplePicker property field in your client side web part for SPFx:

![PropertyFieldPeoplePicker](/OlivierCC/sp-client-custom-fields/raw/master/assets/PropertyFieldPeoplePicker.gif)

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
import { PropertyFieldPeoplePicker } from 'sp-client-custom-fields/lib/PropertyFieldPeoplePicker';
```

3) In your web part constructor, bind the onPropertyChange method:
```javascript
this.onPropertyPaneFieldChanged = this.onPropertyPaneFieldChanged.bind(this);
```

4) Create a new property for your web part normally as a collection of IPropertyFieldPeople.
For this example, the property is called 'people':
```javascript
import { IPropertyFieldPeople } from 'sp-client-custom-fields/lib/PropertyFieldPeoplePicker';

export interface ICustomFieldsWebPartWebPartProps {
  people: IPropertyFieldPeople[];
}
```

5) Add a PropertyFieldPeoplePicker in your Web Part properties to map on this property:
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
                PropertyFieldPeoplePicker('people', {
                  label: strings.PeopleFieldLabel,
                  initialData: this.properties.people,
                  allowDuplicate: true,
                  onPropertyChange: this.onPropertyPaneFieldChanged,
                  context: this.context,
                  properties: this.properties,
                  onGetErrorMessage: null,
                  deferredValidationTime: 0,
                  key: 'peopleFieldId'
                })
              ]
            }
          ]
        }
      ]
    };
```

## About the PropertyFieldPeoplePicker properties

With the PropertyFieldPeoplePicker you can define the following properties:
* **label** (mandatory): Defines the label displayed on top of the PeoplePicker control
* **allowDuplicate** (optional): Defines if the component accepts to add the same user several times
* **context** (mandatory): Defines the webpart context, you should use this.context
* **initialData** (optional): Defines the default values of the control. You should use the value of the mapped property of the WP property bag
* **onPropertyChange** (mandatory): Sets the function of the WP to raise when the property's value changed. You must map with the onPropertyPaneFieldChanged method of your web part object
* **properties** (mandatory): Defines the Web Part properties. You must always map this property to the properties collection of your Web Part object
* **onGetErrorMessage** (optional): The method is used to get the validation error message and determine whether the input value is valid or not. See [this documentation](https://dev.office.com/sharepoint/docs/spfx/web-parts/guidance/validate-web-part-property-values) to learn how to use it
* **deferredValidationTime** (optional): Custom Field will start to validate after users stop typing for `deferredValidationTime` milliseconds. Default value is 200.
* **key** (mandatory):  An UNIQUE key indicates the identity of this control.

## Known limitations

This custom field has the following limitations :
* In Non-Reactive mode, the 'Apply' button of the web part properties is not automatically enabled when you're selecting people
* It manages only users, not security groups, distribution lists, etc.
* The component will return only firstName, jobTitle, login, email, initials and image url. No other fields as ID, sipaddress, etc.
* You always need to select a user from the suggestions, you can not only enter a textual value
* The suggested contacts appears only when you're entering more than 3 letters
