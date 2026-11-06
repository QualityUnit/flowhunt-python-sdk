# AmICitedContentChangeCohortResponse

One month of content work, and what it has earned since.  ``clicks_by_month`` and ``position_by_month`` are the cohort's rows of the matrix: index 0 is the month of the change itself, index 1 the month after. Short rows are correct rather than padded, because a March cohort has fewer months behind it than a January one.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cohort_month** | **date** |  | 
**change_type** | **str** |  | 
**changes** | **int** |  | 
**settled_changes** | **int** |  | 
**hits** | **int** |  | 
**hit_rate** | **float** |  | [optional] 
**clicks** | **int** |  | 
**impressions** | **int** |  | 
**position** | **float** |  | [optional] 
**clicks_by_month** | **List[int]** |  | [optional] 
**position_by_month** | **List[float]** |  | [optional] 
**pages_with_clicks_by_month** | **List[int]** |  | [optional] 
**pages_with_impressions_by_month** | **List[int]** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_content_change_cohort_response import AmICitedContentChangeCohortResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedContentChangeCohortResponse from a JSON string
am_i_cited_content_change_cohort_response_instance = AmICitedContentChangeCohortResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedContentChangeCohortResponse.to_json())

# convert the object into a dict
am_i_cited_content_change_cohort_response_dict = am_i_cited_content_change_cohort_response_instance.to_dict()
# create an instance of AmICitedContentChangeCohortResponse from a dict
am_i_cited_content_change_cohort_response_from_dict = AmICitedContentChangeCohortResponse.from_dict(am_i_cited_content_change_cohort_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


