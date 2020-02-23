# Components of a Survey Item
Objects with the type `SurveySingleItem` typically have components stored nested in the `components` attribute. These components contain information about how the item should be displayed/used on the client. 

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

**TODO**

## 3 - Help Group Component

**TODO**

## 4 - Text Component

**TODO**

## 5 - Warning Component

**TODO**

## 6 - Error Component

**TODO**

## 7 - Response Group Component
`role: 'responseGroup'` | Datatype: `ItemGroupComponent`

This must be unique component inside the root component's `items` array holding all components related to capturing the participant's answer. 

The response group's `items` array can include components with the following roles:
* singleChoiceGroup
* multipleChoiceGroup
* dropDownGroup

### 7.1 - Single Choice Group Component
`role: 'singleChoiceGroup'` | Datatype: `ItemGroupComponent`

Only a single item from the items array can be selected, typically implemented by radio button in front of the items.
Valid roles for the items array are:
* option
* input

#### 7.1.1 - Single Choice Option Component
`role: 'option'` | Datatype: `ResponseComponent`

Display content as defined by the `content` attribute (array with items of type `LocalizedObject`). If `description` (also an array of `LocalizedObject`) is defined, it can be displayed on-demand, if user wants to know more about the option (e.g. tooltip or help text when help button clicked). By using description, the display option name can be eventually shorter and provide better overview for the participant.

#### 7.1.2 - Single Choice Input Component
`role: 'input'` | Datatype: `ResponseComponent`

Text input that allows participant to enter free text as the response's `value`. 

`content` (array with items of type `LocalizedObject`) is used as a text in front of the text input field. If `description` (also an array of `LocalizedObject`) is defined, it will be used as the label of the text field input (above the the text field).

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

Display content as defined by the `content` attribute (array with items of type `LocalizedObject`)