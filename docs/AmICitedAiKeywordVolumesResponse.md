# AmICitedAiKeywordVolumesResponse

Snapshot of one queued AI search-volume request.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**request_id** | **str** |  | 
**status** | **str** |  | 
**keywords** | [**List[AmICitedAiKeywordVolumeResponse]**](AmICitedAiKeywordVolumeResponse.md) |  | [optional] 
**count** | **int** |  | 
**error** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_ai_keyword_volumes_response import AmICitedAiKeywordVolumesResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedAiKeywordVolumesResponse from a JSON string
am_i_cited_ai_keyword_volumes_response_instance = AmICitedAiKeywordVolumesResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedAiKeywordVolumesResponse.to_json())

# convert the object into a dict
am_i_cited_ai_keyword_volumes_response_dict = am_i_cited_ai_keyword_volumes_response_instance.to_dict()
# create an instance of AmICitedAiKeywordVolumesResponse from a dict
am_i_cited_ai_keyword_volumes_response_from_dict = AmICitedAiKeywordVolumesResponse.from_dict(am_i_cited_ai_keyword_volumes_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


