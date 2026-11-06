# ChatGPTAdsCustomAudienceReplaceRequest

Replace every member from one uploaded identifier file.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**file_id** | **str** |  | 
**expected_revision** | **int** |  | 
**idempotency_key** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.chat_gpt_ads_custom_audience_replace_request import ChatGPTAdsCustomAudienceReplaceRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ChatGPTAdsCustomAudienceReplaceRequest from a JSON string
chat_gpt_ads_custom_audience_replace_request_instance = ChatGPTAdsCustomAudienceReplaceRequest.from_json(json)
# print the JSON string representation of the object
print(ChatGPTAdsCustomAudienceReplaceRequest.to_json())

# convert the object into a dict
chat_gpt_ads_custom_audience_replace_request_dict = chat_gpt_ads_custom_audience_replace_request_instance.to_dict()
# create an instance of ChatGPTAdsCustomAudienceReplaceRequest from a dict
chat_gpt_ads_custom_audience_replace_request_from_dict = ChatGPTAdsCustomAudienceReplaceRequest.from_dict(chat_gpt_ads_custom_audience_replace_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


