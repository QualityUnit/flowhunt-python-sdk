# ChatGPTAdsStatusRequest

A state transition for one campaign, ad group or ad.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **str** | Target state. &#x60;active&#x60; starts spending, &#x60;paused&#x60; stops it, &#x60;archived&#x60; retires the entity. | 

## Example

```python
from flowhunt.models.chat_gpt_ads_status_request import ChatGPTAdsStatusRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ChatGPTAdsStatusRequest from a JSON string
chat_gpt_ads_status_request_instance = ChatGPTAdsStatusRequest.from_json(json)
# print the JSON string representation of the object
print(ChatGPTAdsStatusRequest.to_json())

# convert the object into a dict
chat_gpt_ads_status_request_dict = chat_gpt_ads_status_request_instance.to_dict()
# create an instance of ChatGPTAdsStatusRequest from a dict
chat_gpt_ads_status_request_from_dict = ChatGPTAdsStatusRequest.from_dict(chat_gpt_ads_status_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


