# AmICitedAiMonthlySearchResponse

AI search volume of one keyword in one calendar month.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**year** | **int** |  | 
**month** | **int** |  | 
**ai_search_volume** | **int** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_ai_monthly_search_response import AmICitedAiMonthlySearchResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedAiMonthlySearchResponse from a JSON string
am_i_cited_ai_monthly_search_response_instance = AmICitedAiMonthlySearchResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedAiMonthlySearchResponse.to_json())

# convert the object into a dict
am_i_cited_ai_monthly_search_response_dict = am_i_cited_ai_monthly_search_response_instance.to_dict()
# create an instance of AmICitedAiMonthlySearchResponse from a dict
am_i_cited_ai_monthly_search_response_from_dict = AmICitedAiMonthlySearchResponse.from_dict(am_i_cited_ai_monthly_search_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


