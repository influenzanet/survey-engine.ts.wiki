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

**TODO**

### 7.1 - Single Choice Group Component
`role: 'singleChoiceGroup'` | Datatype: `ItemGroupComponent`

**TODO**

#### 7.1.1 - Single Choice Option Component
`role: 'option'` | Datatype: `ResponseComponent`

#### 7.1.2 - Single Choice Input Component
`role: 'input'` | Datatype: `ResponseComponent`

### 7.2 - Multiple Choice Group Component
`role: 'multipleChoiceGroup'` | Datatype: `ItemGroupComponent`
**TODO**

#### 7.2.1 - Multiple Choice Option Component
`role: 'option'` | Datatype: `ResponseComponent`

#### 7.2.2 - Multiple Choice Input Component
`role: 'input'` | Datatype: `ResponseComponent`

### 7.3 - Dropdown Group Component
`role: 'dropDownGroup'` | Datatype: `ItemGroupComponent`

* if no pre-fill is used, the dropdown field is display as empty. 
* on user interaction the list of available child components is displayed
* the selected option will be displayed at the dropdown field

The dropdown group currently can only contain components with the role `'option'`.

#### 7.3.1 - Dropdown Option Component
`role: 'option'` | Datatype: `ResponseComponent`

Display content as defined by the `content` attribute (array with items of type `LocalizedObject`)