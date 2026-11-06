# ChatGPTAdsApiKeyCreateRequest

A server-to-server Conversions API key.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | Descriptive name, 3-1000 characters. | 

## Example

```python
from flowhunt.models.chat_gpt_ads_api_key_create_request import ChatGPTAdsApiKeyCreateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ChatGPTAdsApiKeyCreateRequest from a JSON string
chat_gpt_ads_api_key_create_request_instance = ChatGPTAdsApiKeyCreateRequest.from_json(json)
# print the JSON string representation of the object
print(ChatGPTAdsApiKeyCreateRequest.to_json())

# convert the object into a dict
chat_gpt_ads_api_key_create_request_dict = chat_gpt_ads_api_key_create_request_instance.to_dict()
# create an instance of ChatGPTAdsApiKeyCreateRequest from a dict
chat_gpt_ads_api_key_create_request_from_dict = ChatGPTAdsApiKeyCreateRequest.from_dict(chat_gpt_ads_api_key_create_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


