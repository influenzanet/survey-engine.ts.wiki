Expression is a way to represents a runtime operation in order to evaluate a condition, make an action, or get a value.
They are used in many parts of the survey engine to handle logic:

For example:
 - To determine if a SurveyItemComponent should be displayed
 - To determine the validation rules of a SurveyItem
 - To determine the SurveyItemGroup selection rule
 - To describe how to pre-fill a survey


An Expression has the following interface :

```ts
interface Expression {
    name: ExpressionName;
    returnType?: string;
    data?: ExpressionArg[];
}
```
Expression `name` represents the name of the operator to evaluate (action, function name or comparison operator), `data` the arguments list passed to the operator.

ExpressionArg's interface is defined by

```ts
interface ExpressionArg {
    dtype?:  'str' | 'num' | 'exp'; 
    exp?: Expression;
    str?: string;
    num?: number;
}
```
`dtype` indicate how to interpret and the the argument value. The value is stored in the field named by `dtype` (e.g if `dtype` equals 'str' the value will be in the `str` field, if `dtype` equals 'exp', the argument value will be in 'exp' field).
if `dtype` is not provided, the value is expected to be in `str`.

## Supported expressions:
... TODO

***

### checkResponseValueWithRegex
Find a response item from a survey item and check if the value matches a specified regular expression. Don't forget to escape `\`.

**Arguments**:
* `survey item key: <ExpressionArg.str>`: key of the survey item. 
* `response item key: <ExpressionArg.str>`: key of the nested response item.
* `regex`: regex in a string format

Example: `data: [ { str: 'weekly.q23' }, { str: '1.1' }, { str: '\\d' }  ]` (includes a number)

**Returns**:
Boolean value.


***

### responseHasKeysAll
This methods returns true if a specific response item (nested) has all keys from the argument list in its items array. This function uses current responses of the survey (not previous surveys).

**Arguments**:
* `survey item key: <ExpressionArg.str>`: key of the survey item. 
* `response item key: <ExpressionArg.str>`: key of the nested response item.
* `args: <ExpressionArg.str>`: 1 or more keys that should be checked for in the `items` array. All keys must be included.

Example: `data: [ { str: 'weekly.q23' }, { str: '1.1' }, { str: '123' }, { str: '124' }  ]`

**Returns**:
Boolean value.

***

### responseHasKeysAny
This methods returns true if a specific response item (nested) has at least one of the keys from the argument list in its items array. This function uses current responses of the survey (not previous surveys).

**Arguments**:
* `survey item key: <ExpressionArg.str>`: key of the survey item. 
* `response item key: <ExpressionArg.str>`: key of the nested response item.
* `args: <ExpressionArg.str>`: 1 or more keys that should be checked for in the `items` array. At least one keys must be included by the response item to return true.

Example: `data: [ { str: 'weekly.q23' }, { str: '1.1' }, { str: '123' }, { str: '124' }  ]`

**Returns**:
Boolean value.

***

### responseHasOnlyKeysOtherThan
This methods returns true if a specific response item (nested) has at least one key defined, but only others than in the argument list given. Such an expression can be useful, e.g. to check if any option was selected except "none" and "don't know".

**Arguments**:
* `survey item key: <ExpressionArg.str>`: key of the survey item. 
* `response item key: <ExpressionArg.str>`: key of the nested response item.
* `args: <ExpressionArg.str>`: 1 or more keys that should be checked for in the `items` array. None of these can be in the response items array.

Example: `data: [ { str: 'weekly.q23' }, { str: '1.1' }, { str: '123' }, { str: '124' }  ]`

**Returns**:
Boolean value.

***

### findPreviousSurveyResponsesByKey
This method returns the all the previous survey responses with a specific key as an array if any of the present, or an empty array otherwise.

> Previous Survey Responses, if used, are stored in the `context.previousResponses` attribute of the survey engine - which is passed down to the Expression eval class. The array can contain multiple previous responses from different kind of surveys (e.g. weekly, intake). 

**Arguments**:
* `key: <ExpressionArg.str>`: root key of the survey the responses belong to. 

**Returns**:
Array of `SurveyResponse` objects. 

***

### getLastFromSurveyResponses
Get the survey responses for a survey with a specific key (calls method `findPreviousSurveyResponsesByKey`internally) with the largest `submittedAt` timestamp value. 

**Arguments**:
* `key: <ExpressionArg.str>`: root key of the survey the responses belong to. 

**Returns**:
One `SurveyResponse` objects with the largest `submittedAt` value or `undefined` if none found.

***

### getPreviousResponses
Retrieve all available responses to a specific question from the previous surveys. 

**Arguments**:
* `key: <ExpressionArg.str>`: hierarchical key (e.g. `weekly.qg1.q3`) of a survey item, the responses should be looked up for. 

**Returns**:
An array of `SurveySingleItemResponse` objects.

***

### filterResponsesByIncludesKeys
Filter the array of responses (responses to the same survey item) by accessing a part (`ResponseItem`) of the response and checking if the `items` array of this part includes all the defined response items (defined by specific key). 

**Arguments**:
* `responsesExp: <ExpressionArg.exp>`: expression that should return an array of `SurveySingleItemResponse`. This array will be filtered. 
* `itemKey: <ExpressionArg.str>`: hierarchical key to access a response item of the responses. 
* `args: <ExpressionArg.str>`: 1 or more keys that should be checked for in the `items` array. All keys must be included. 

**Returns**:
An array of `SurveySingleItemResponse` objects.

***

### filterResponsesByValue
Filter the array of responses (responses to the same survey item) by accessing a part (`ResponseItem`) of the response and checking if the `value` attribute has a specific content.

**Arguments**:
* `responsesExp: <ExpressionArg.exp>'`: expression that should return an array of `SurveySingleItemResponse`. This array will be filtered. 
* `itemKey: <ExpressionArg.str>`: hierarchical key to access a response item of the responses. 
* `value: <ExpressionArg.str>`: value text the response item should have.

**Returns**:
An array of `SurveySingleItemResponse` objects.

*** 

### getLastFromSurveyItemResponses
Given an array of `SurveySingleItemResponse` objects, this expression should return the one that was answered lastly. 

**Arguments**:
* `responsesExp: <ExpressionArg.exp>'`: expression that should return an array of `SurveySingleItemResponse`.

**Returns**:
`SurveySingleItemResponse` objects with largest value from responded array. 

*** 

### getSecondsSince
Difference between the current timestamp and another timestamp (hardcoded or resolved by an expression).

**Arguments**:
* `timestamp: <ExpressionArg.exp> or <ExpressionArg.num>'`: timestamp number or an expression that should return a timestamp.

**Returns**:
Difference between the timestamp from the arguments and the current timestamp resolved by the client. 

*** 

### timestampWithOffset
Generating Posix timestamp with offset.

**Arguments**:
* `delta: <ExpressionArg.exp> or <ExpressionArg.num>`:  number of seconds (+/-) or an expression that should return a number.

**Returns**:
A numeric value, representing the timestamp (Posix) calculated with T + delta (seconds). 

*** 
### dateResponseDiffFromNow
Calculating the time difference between now and the selected date from the dateInput.

**Arguments**:
* `itemKey: <ExpressionArg.str>`:  key of the response item where the dateInput is references.
* `responseKey: <ExpressionArg.str>`: key (with path) to the dateInput response.
* `unit: <ExpressionArg.str>`: The supported measurements are years, months, weeks, days, hours, minutes, and seconds.
* `ignoreSign: <ExpressionArg.num>`: if equals one, then return value will remove negative sign.

**Returns**:
A numeric value with the difference given in the selected units. 

*** 
### countResponseItems
Counting how many responses are selected for a specific response slot.

**Arguments**:
* `itemKey: <ExpressionArg.str>`:  key of the question item.
* `responseKey: <ExpressionArg.str>`: key (with path) to the response slot (e.g. multiple choice group).

**Returns**:
Number of items selected for the group, or -1 if the item was not found.

... TODO