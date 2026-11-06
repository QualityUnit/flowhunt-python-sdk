# ChatGPTAdsCustomAudienceCreateRequest

An empty or uploaded-file-backed custom audience.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**description** | **str** |  | [optional] 
**file_id** | **str** |  | [optional] 
**filename** | **str** |  | [optional] 
**mimetype** | **str** |  | [optional] 
**file_size** | **int** |  | [optional] 
**identifier_type** | **str** |  | [optional] 
**identifier_resolution** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.chat_gpt_ads_custom_audience_create_request import ChatGPTAdsCustomAudienceCreateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ChatGPTAdsCustomAudienceCreateRequest from a JSON string
chat_gpt_ads_custom_audience_create_request_instance = ChatGPTAdsCustomAudienceCreateRequest.from_json(json)
# print the JSON string representation of the object
print(ChatGPTAdsCustomAudienceCreateRequest.to_json())

# convert the object into a dict
chat_gpt_ads_custom_audience_create_request_dict = chat_gpt_ads_custom_audience_create_request_instance.to_dict()
# create an instance of ChatGPTAdsCustomAudienceCreateRequest from a dict
chat_gpt_ads_custom_audience_create_request_from_dict = ChatGPTAdsCustomAudienceCreateRequest.from_dict(chat_gpt_ads_custom_audience_create_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


