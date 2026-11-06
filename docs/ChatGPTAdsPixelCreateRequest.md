# ChatGPTAdsPixelCreateRequest

A web pixel for browser-side conversion tracking.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | Descriptive name, 3-1000 characters. | 

## Example

```python
from flowhunt.models.chat_gpt_ads_pixel_create_request import ChatGPTAdsPixelCreateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ChatGPTAdsPixelCreateRequest from a JSON string
chat_gpt_ads_pixel_create_request_instance = ChatGPTAdsPixelCreateRequest.from_json(json)
# print the JSON string representation of the object
print(ChatGPTAdsPixelCreateRequest.to_json())

# convert the object into a dict
chat_gpt_ads_pixel_create_request_dict = chat_gpt_ads_pixel_create_request_instance.to_dict()
# create an instance of ChatGPTAdsPixelCreateRequest from a dict
chat_gpt_ads_pixel_create_request_from_dict = ChatGPTAdsPixelCreateRequest.from_dict(chat_gpt_ads_pixel_create_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


