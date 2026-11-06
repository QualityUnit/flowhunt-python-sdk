# AmICitedAiKeywordVolumeRequest

Request body to fetch how often keywords are asked of AI assistants.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**keywords** | **List[str]** |  | 
**country** | **str** | ISO alpha-2 tracking country | [optional] [default to 'US']
**domain_id** | **str** | Optional tracked domain used to cancel stale queued work | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_ai_keyword_volume_request import AmICitedAiKeywordVolumeRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedAiKeywordVolumeRequest from a JSON string
am_i_cited_ai_keyword_volume_request_instance = AmICitedAiKeywordVolumeRequest.from_json(json)
# print the JSON string representation of the object
print(AmICitedAiKeywordVolumeRequest.to_json())

# convert the object into a dict
am_i_cited_ai_keyword_volume_request_dict = am_i_cited_ai_keyword_volume_request_instance.to_dict()
# create an instance of AmICitedAiKeywordVolumeRequest from a dict
am_i_cited_ai_keyword_volume_request_from_dict = AmICitedAiKeywordVolumeRequest.from_dict(am_i_cited_ai_keyword_volume_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


