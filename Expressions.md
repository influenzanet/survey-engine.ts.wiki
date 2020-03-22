TODO: describe expression model
TODO: describe expressionArg model


## Supported expressions:
... TODO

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


... TODO