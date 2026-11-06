# ChatGPTAdsCustomAudiencesResponse

One cursor page of custom audiences.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | **List[Dict[str, object]]** |  | [optional] 
**count** | **int** |  | [optional] 
**first_id** | **str** |  | [optional] 
**last_id** | **str** |  | [optional] 
**has_more** | **bool** |  | [optional] [default to False]
**policy_revision** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.chat_gpt_ads_custom_audiences_response import ChatGPTAdsCustomAudiencesResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ChatGPTAdsCustomAudiencesResponse from a JSON string
chat_gpt_ads_custom_audiences_response_instance = ChatGPTAdsCustomAudiencesResponse.from_json(json)
# print the JSON string representation of the object
print(ChatGPTAdsCustomAudiencesResponse.to_json())

# convert the object into a dict
chat_gpt_ads_custom_audiences_response_dict = chat_gpt_ads_custom_audiences_response_instance.to_dict()
# create an instance of ChatGPTAdsCustomAudiencesResponse from a dict
chat_gpt_ads_custom_audiences_response_from_dict = ChatGPTAdsCustomAudiencesResponse.from_dict(chat_gpt_ads_custom_audiences_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


