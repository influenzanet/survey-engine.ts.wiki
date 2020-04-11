# Survey Pagination
Creating multipage surveys - where client will not display all questions on the same page, but split them over multiple pages.

## Modes:
Currently there are two ways of creating multipage surveys:
1. Max Item: Defining the maximum number of survey items that will be displayed on a single page.
2. Page Break: Marking where items should be rendered to a different page. 

The two modes can be combined as well (using maximum number of item on a page, but still adding page breaks, where it's necessary). 

### Max Items per page:
The `Survey` type has the optional attribute `maxItemsPerPage that defines the maximum number of survey items that will be rendered to a single page. This value can be defined for "small" and "large" screen sizes separately. The client implementation decides which value it take, when calling the survey engine methods for retrieving the survey pages.

### Page break:
A page break is a special `SurveySingleItem` that can be added to the survey definition as any other survey item, using similar features, like condition or follows if appropriate. The engine recognises a page break by the `type` attribute, which is set to `"pageBreak"`. 
The page break item does not need any components, since these will not be rendered anyway. The response array does not contain the page breaks.