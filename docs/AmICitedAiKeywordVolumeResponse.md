# AmICitedAiKeywordVolumeResponse

How often one keyword is asked of AI assistants per month.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**keyword** | **str** |  | 
**ai_search_volume** | **int** |  | [optional] 
**ai_monthly_searches** | [**List[AmICitedAiMonthlySearchResponse]**](AmICitedAiMonthlySearchResponse.md) |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_ai_keyword_volume_response import AmICitedAiKeywordVolumeResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedAiKeywordVolumeResponse from a JSON string
am_i_cited_ai_keyword_volume_response_instance = AmICitedAiKeywordVolumeResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedAiKeywordVolumeResponse.to_json())

# convert the object into a dict
am_i_cited_ai_keyword_volume_response_dict = am_i_cited_ai_keyword_volume_response_instance.to_dict()
# create an instance of AmICitedAiKeywordVolumeResponse from a dict
am_i_cited_ai_keyword_volume_response_from_dict = AmICitedAiKeywordVolumeResponse.from_dict(am_i_cited_ai_keyword_volume_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


