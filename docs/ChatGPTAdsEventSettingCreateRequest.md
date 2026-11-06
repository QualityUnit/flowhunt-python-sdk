# ChatGPTAdsEventSettingCreateRequest

A conversion event definition, which conversion bidding requires.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**event_type** | **str** | One of the documented standard events, or &#x60;custom&#x60;. | 
**source_ids** | **List[str]** | Exactly one conversion source id, as the API requires. | 
**attribution_window_days** | **int** | Days a conversion may be attributed for; the docs use 30. | [optional] 
**custom_event_name** | **str** | Required when event_type is &#x60;custom&#x60;. | [optional] 

## Example

```python
from flowhunt.models.chat_gpt_ads_event_setting_create_request import ChatGPTAdsEventSettingCreateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ChatGPTAdsEventSettingCreateRequest from a JSON string
chat_gpt_ads_event_setting_create_request_instance = ChatGPTAdsEventSettingCreateRequest.from_json(json)
# print the JSON string representation of the object
print(ChatGPTAdsEventSettingCreateRequest.to_json())

# convert the object into a dict
chat_gpt_ads_event_setting_create_request_dict = chat_gpt_ads_event_setting_create_request_instance.to_dict()
# create an instance of ChatGPTAdsEventSettingCreateRequest from a dict
chat_gpt_ads_event_setting_create_request_from_dict = ChatGPTAdsEventSettingCreateRequest.from_dict(chat_gpt_ads_event_setting_create_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


