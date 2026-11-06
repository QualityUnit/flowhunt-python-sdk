# CannibalizationQuerySummaryResponse

One cannibalized query as the list shows it, before any URL detail.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**query** | **str** |  | 
**url_count** | **int** |  | 
**impressions** | **int** |  | 
**clicks** | **int** |  | 
**flipped** | **bool** |  | 
**flip_count** | **int** |  | 
**average_position** | **float** |  | [optional] [default to 0.0]
**ctr** | **float** |  | [optional] [default to 0.0]
**prior_url_count** | **int** |  | [optional] 
**prior_impressions** | **int** |  | [optional] 
**prior_clicks** | **int** |  | [optional] 
**prior_flip_count** | **int** |  | [optional] 
**intent** | **str** |  | [optional] 
**intent_confidence** | **float** |  | [optional] 

## Example

```python
from flowhunt.models.cannibalization_query_summary_response import CannibalizationQuerySummaryResponse

# TODO update the JSON string below
json = "{}"
# create an instance of CannibalizationQuerySummaryResponse from a JSON string
cannibalization_query_summary_response_instance = CannibalizationQuerySummaryResponse.from_json(json)
# print the JSON string representation of the object
print(CannibalizationQuerySummaryResponse.to_json())

# convert the object into a dict
cannibalization_query_summary_response_dict = cannibalization_query_summary_response_instance.to_dict()
# create an instance of CannibalizationQuerySummaryResponse from a dict
cannibalization_query_summary_response_from_dict = CannibalizationQuerySummaryResponse.from_dict(cannibalization_query_summary_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


