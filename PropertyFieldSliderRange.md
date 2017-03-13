This control insert a Slider with Range property field in your client side web part for SPFx. This custom field used the range slider of the [jQuery UI framework](https://jqueryui.com/).

![PropertyFieldSliderRange](/OlivierCC/sp-client-custom-fields/raw/master/assets/PropertyFieldSliderRange.gif)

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
import { PropertyFieldSliderRange } from 'sp-client-custom-fields/lib/PropertyFieldSliderRange';
```

3) In your web part constructor, bind the onPropertyChange method:
```javascript
this.onPropertyPaneFieldChanged = this.onPropertyPaneFieldChanged.bind(this);
```

4) Create a new property for your web part normally as a string.
For this example, the property is called 'sliderRange':
```javascript
export interface ICustomFieldsWebPartWebPartProps {
  sliderRange: string;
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
                PropertyFieldSliderRange('sliderRange', {
                  label: strings.SliderRangeFieldLabel,
                  initialValue: this.properties.sliderRange,
                  onPropertyChange: this.onPropertyPaneFieldChanged,
                  properties: this.properties,
                  showValue: true,
                  disabled: false,
                  min: 0,
                  max: 500,
                  step: 1,
                  orientation: 'horizontal' //'horizontal' or 'vertical',
                  onGetErrorMessage: null,
                  deferredValidationTime: 0,
                  key: 'sliderRangeFieldId'
                })
              ]
            }
          ]
        }
      ]
    };
```

### About the PropertyFieldSliderRange properties

With the PropertyFieldSliderRange you can define the following properties:
* **label** (mandatory): Defines the label displayed on top of the Password control
* **initialValue** (optional): Defines the selected password by default
* **showValue** (optional): Disables the slider if set to true. Default is false.
* **disabled** (optional): Disables the slider if set to true. Default is false.
* **min** (optional): The minimum value of the slider. Default is 0.
* **max** (optional): The maximum value of the slider. Default is 100.
* **step** (optional): Default 1 - Determines the size or amount of each interval or step the slider takes between the min and max. The full specified value range of the slider (max - min) should be evenly divisible by the step.
* **orientation** (optional): Determines whether the slider handles move horizontally (min on left, max on right) or vertically (min on bottom, max on top). Possible values: "horizontal", "vertical".
* **onPropertyChange** (mandatory): Sets the function of the WP to raise when the property's value changed. You must map with the onPropertyPaneFieldChanged method of your web part object
* **properties** (mandatory): Defines the Web Part properties. You must always map this property to the properties collection of your Web Part object
* **onGetErrorMessage** (optional): The method is used to get the validation error message and determine whether the input value is valid or not. See [this documentation](https://dev.office.com/sharepoint/docs/spfx/web-parts/guidance/validate-web-part-property-values) to learn how to use it
* **deferredValidationTime** (optional): Custom Field will start to validate after users stop typing for `deferredValidationTime` milliseconds. Default value is 200.
* **key** (mandatory):  An UNIQUE key indicates the identity of this control.

### Known limitations

This custom field has the following limitations :
* In Non-Reactive mode, the 'Apply' button of the web part properties is not automatically enabled when you're selecting a new value
