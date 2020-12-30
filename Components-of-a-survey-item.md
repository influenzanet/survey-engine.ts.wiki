# Components of a Survey Item
Objects with the type `SurveySingleItem` typically have components stored nested in the `components` attribute. These components contain information about how the item should be displayed/used on the client. 

An item's components can be one of the following data types:
- DisplayComponent
- ResponseComponent
- ItemGroupComponent

Together, we refer to them as `ItemComponent`, so an `ItemComponent` means any of these previous types.

### Type definitions:
_Implementation of this model can vary in different programming languages._

The base data type containing the common attributes is:
```
interface ItemComponentBase {
  role: string;
  displayCondition?: Expression;
  description?: LocalizedString[]; 
}
```

For `ItemGroupComponent`, this base is extended to include other components recursively:
```
interface ItemGroupComponent extends ItemComponentBase {
  items: ItemComponent[];
  order: Expression;
}

```
For `ResponseComponent`, this base is extended by:
```
interface ResponseComponent extends ItemComponentBase {
  dtype: string;
  Properties: ComponentProperties;
}

interface ComponentProperties {
    min?: ExpressionArg | number;
    max?: ExpressionArg | number;
    stepSize?: ExpressionArg | number;
    dateInputMode?: ExpressionArg | string;
}

```

### Attributes:
**role**: string - defines how the component should be interpreted by the client when it tries to output it. Possible roles are described later on this page.

**displayCondition**: Expression (optional) - this attribute controls the visibility of a component by resolving an expression. The return value of the expression will be evaluated as a boolean type. If the resolved value is true the component will be display, if false it will be hidden. If not defined, the engine should default to true, meaning the component is always displayed.






**TODO: describe component model, attributes, with different variants (Display, Response, Group, etc.)**

## 1 - Root Component

`role: 'root'` | Datatype: `ItemGroupComponent`


- wrapper for all ItemComponents belonging to SurveySingleItem
- held directly and only by the field `components` of SurveySingleItem
- determines order of wrapped ItemComponents (default: sequential)

The root component stores further components in the `items` array. These nested components can be of the following types (component with role):
* title (max. 1)
* helpGroup (max. 1)
* text
* error
* warning
* responseGroup (max. 1)

## 2 - Title Component
`role: 'title'` | Datatype: `DisplayComponent `

Title of the survey item, typically displayed at the top. This must be a unique component.

## 3 - Help Group Component
`role: 'helpGroup'` | Datatype: `ItemGroupComponent `

Special (and unique) component for providing the user with additional information about the intention of a question or instructions how to answer it. Typically hidden by default and only visible (e.g. by a popover) when the participant triggers it. 

The `items` array consist only of components with the role `'text'`

## 4 - Text Component
`role: 'text'` | Datatype: `DisplayComponent `

* Arbitrary texts to be displayed in a survey item, or other nested levels. 

Currently supported values for the `style` array:

- **variation**: set by `{ "key": "variation", "value": "<variation-value>"}`. Valid values are: `h1`, `h2`, `h3`, `h4`, `h5`, `h6`, `p`, `li`. If not defined, the component will be mapped to `p` and it will remove default bottom margin of the paragraph in the web-app implementation.
- **className**: set by `{ "key": "className", "value": "<list of classes"}`. It is possible to add valid css classes to the text component (e.g., "fst-italic" -> bootstrap-v5 for italic, or "text-center" for centered text). Separate multiple class names with spaces. 

If one line needs to include different stylings (e.g. "This line contains a **bold** and *italic* styles"), use the `items` list for defining the parts. Each item can contain its own className variable. If `items` is defined for the parent "text", content is ignored, and the displayed component will contain the list of `<span>` items with the attached class.
By combining empty content for specific languages, order variations can be also created. 

## 5 - Warning Component
`role: 'warning'` | Datatype: `DisplayComponent `

* Alerts the user of a behaviour that is regarded as incorrect but does not prevent him from carrying on
* Incorrect behaviour evaluated through displayCondition (e.g. referencing a validation rule)
* Content value with the resolved LocalizedObject is displayed

## 6 - Error Component
`role: 'error'` | Datatype: `DisplayComponent `

* Alerts the user of a behaviour that is regarded as incorrect and prevents him from carrying on
* Incorrect behaviour evaluated through displayCondition (e.g. referencing a validation rule)
* Content value with the resolved LocalizedObject is displayed

## 7 - Response Group Component
`role: 'responseGroup'` | Datatype: `ItemGroupComponent`

This must be unique component inside the root component's `items` array holding all components related to capturing the participant's answer. 

The response group's `items` array can include components with the following roles:
* text: mapped to 4 - Text Component
* singleChoiceGroup
* multipleChoiceGroup
* dropDownGroup
* input
* multilineTextInput
* numberInput
* dateInput
* sliderNumeric
* sliderNumericRange
* sliderCategorical
* matrix

### 7.1 - Single Choice Group Component
`role: 'singleChoiceGroup'` | Datatype: `ItemGroupComponent`

Only a single item from the items array can be selected, typically implemented by radio button in front of the items.
Valid roles for the items array are:
* option
* dateInput: mapped to an date input as defined by 7.7 - Date Input Component
* input: mapped to an normal text input as defined by 7.4 - Input Component
* numberInput:  mapped to a normal numeric input as defined by 7.6 - Number Input Component

#### 7.1.1 - Single Choice Option Component
`role: 'option'` | Datatype: `ResponseComponent`

Display content as defined by the `content` attribute (array with items of type `LocalizedObject`). If `description` (also an array of `LocalizedObject`) is defined, it can be displayed on-demand, if user wants to know more about the option (e.g. tooltip or help text when help button clicked). By using description, the display option name can be eventually shorter and provide better overview for the participant.

### 7.2 - Multiple Choice Group Component
`role: 'multipleChoiceGroup'` | Datatype: `ItemGroupComponent`

All children of the group are selectable (e.g. typically by a checkbox).
Valid roles for the items array are:
* option
* input

#### 7.2.1 - Multiple Choice Option Component
`role: 'option'` | Datatype: `ResponseComponent`

Display content as defined by the `content` attribute (array with items of type `LocalizedObject`). If `description` (also an array of `LocalizedObject`) is defined, it can be displayed on-demand, if user wants to know more about the option (e.g. tooltip or help text when help button clicked). By using description, the display option name can be eventually shorter and provide better overview for the participant.

#### 7.2.2 - Multiple Choice Input Component
`role: 'input'` | Datatype: `ResponseComponent`

Text input that allows participant to enter free text as the response's `value`. 

`content` (array with items of type `LocalizedObject`) is used as a text in front of the text input field. If `description` (also an array of `LocalizedObject`) is defined, it will be used as the label of the text field input (above the the text field).

### 7.3 - Dropdown Group Component
`role: 'dropDownGroup'` | Datatype: `ItemGroupComponent`

* if no pre-fill is used, the dropdown field is display as empty. 
* on user interaction the list of available child components is displayed
* the selected option will be displayed at the dropdown field

The dropdown group currently can only contain components with the role `'option'`.

#### 7.3.1 - Dropdown Option Component
`role: 'option'` | Datatype: `ResponseComponent`

### 7.4 - Input Component
`role: 'input'` | Datatype: `ResponseComponent `

The input role on the root level is used for a single line text input or embedded in a multiple choice or single choice group e.g.
The `content` attribute defines the label in front of the input, the `description` is used as a placeholder value.


### 7.5 - Multiline Text Input Component
`role: 'multilineTextInput'` | Datatype: `ResponseComponent`

Similar to a normal input, but the component supports multiline user input better - good for asking to feedback or longer free text from the participant. The optional content is used to set the input label.

### 7.6 - Number Input Component
`role: 'numberInput'` | Datatype: `ResponseComponent`

An input field accepting only numbers as an input. Min, max and step values can be set via the `properties` attribute of the component. Step-size with the value 1 will only allow integers to be entered.
Optional `content` and `description` attributes can be applies. Content will be display permanently (e.g. in front of the input), description is used as a tooltip.

### 7.7 - Date Input Component
`role: 'dateInput'` | Datatype: `ResponseComponent`

Component with a date picker. Selected dates are transformed into POSIX timestamp format for the response.

`content` (array with items of type `LocalizedObject`) is used as a text in front of the date input field. If `description` (also an array of `LocalizedObject`) is defined, it will be used as the label of the date field input (above the the text field).

Use the `properties.dateInputMode` attribute for changing what parts of the date should be selected: Possible values are:

* `YMD`: select year, month and date. This is the default and will be used if the attribute is not set. 
* `YM`: select year and month only. When using this mode, UTC timestamp start of the selected month will be set as the response. 
* `Y`: select year only. When using this mode, UTC timestamp start of the selected year will be set as the response. 

### 7.8 - Slider: Numeric Input Component
`role: 'sliderNumeric'` | Datatype: `ResponseComponent`

The input component is implemented as a slider, where user can select numbers between a minimum and maximum values. Min, max and step values can be set via the `properties` attribute of the component. The optional content is used to set the label above the slider.


### 7.9 - Slider: Numeric Range Input Component
`role: 'sliderNumericRange'` | Datatype: `ResponseComponent`

The input component is implemented as a slider with two handles, where user can select a range between a minimum and maximum values. The range's start and end will be stored in two items of the Response object. 
Min, max and step values can be set via the `properties` attribute of the component. The optional content is used to set the label above the slider.

### 7.10 - Slider: Categorical Input Component
`role: 'sliderCategorical'` | Datatype: `ItemGroupComponent`

This input works similarly to the singleChoiceGroup, where each option from the items array is mapped to one value along the slider. Selected position's key will be added to the responses selection.

#### 7.10.1 - Slider Category Option
`role: 'option'` | Datatype: `ResponseComponent`

Display content as defined by the `content` attribute (array with items of type `LocalizedObject`).

### 7.11 - Matrix question
`role: 'matrix'` | Datatype: `ItemGroupComponent`

A two dimensional matrix / table of inputs and texts. The content is organised in rows, that contain columns - and responses can be referenced later by the key of the row and the key of the item from inside this row. 
Rows of the matrix (except the header row) can be randomised.

Supported row types:
- headerRow (only one per matrix)
- radioRow
- responseRow

#### 7.11.1 - Header Row
`role: 'headerRow'` | Datatype: `ItemGroupComponent`

This special row type will be displayed at the top of the table. It contains items with `role: "text"` for each column of the table. `content` of these items will be displayed in the table cell and `description` of the items is used as a tooltip.

#### 7.11.2 - Radio Row
`role: 'radioRow'` | Datatype: `ItemGroupComponent`

Works as a single choice question inside the row - only one of the options can be selected at once.

Supported Cell types:
- label: static text defined by the `content` attribute.
- option: radio buttons to trigger (change) selection for the row.

#### 7.11.3 - Response Row
`role: 'responseRow'` | Datatype: `ItemGroupComponent`

The more general "response row" can include different types of input items and labels. These items will be rendered sequentially, as they are in the array - not randomised (so that each column can correspond to some column label).

Supported Cell types (by role):
- label: used for static texts defined by the `content` attribute. 
- check: a checkbox that can be checked or unchecked. A row can contain multiple checkboxes that can be checked at the same time.
- input: mapped to an normal text input as defined by 7.4 - Input Component
- numberInput:  mapped to a normal numeric input as defined by 7.6 - Number Input Component
- dropDownGroup: mapped to the dropdown group as defined by 7.3 - Dropdown Group Component

