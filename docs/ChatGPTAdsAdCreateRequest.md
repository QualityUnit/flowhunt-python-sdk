# ChatGPTAdsAdCreateRequest

A new chat-card ad. Enters review and serves only once approved.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ad_group_id** | **str** |  | 
**name** | **str** | Internal name; never shown to users. | 
**status** | **str** | Required by the API; paused unless asked for. | [optional] [default to 'paused']
**title** | **str** | Headline, 3-50 characters. | 
**body** | **str** | Body, max 100. | 
**creative_type** | **str** |  | [optional] [default to 'chat_card']
**target_url** | **str** |  | [optional] 
**price** | **str** | A literal price or the {{product.price}} template token. | [optional] 
**idempotency_key** | **str** | Repeat of an earlier create with this key returns the original entity instead of a second one. Keep it stable across retries of the same intended create, and change it for a new one. | [optional] 
**image_url** | **str** | Public image URL. Uploaded first to obtain the file_id a chat_card creative requires. Mutually exclusive with file_id. | [optional] 
**file_id** | **str** | A file_id already returned by the upload endpoint, for a creative whose image came from the browser rather than a URL. | [optional] 

## Example

```python
from flowhunt.models.chat_gpt_ads_ad_create_request import ChatGPTAdsAdCreateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ChatGPTAdsAdCreateRequest from a JSON string
chat_gpt_ads_ad_create_request_instance = ChatGPTAdsAdCreateRequest.from_json(json)
# print the JSON string representation of the object
print(ChatGPTAdsAdCreateRequest.to_json())

# convert the object into a dict
chat_gpt_ads_ad_create_request_dict = chat_gpt_ads_ad_create_request_instance.to_dict()
# create an instance of ChatGPTAdsAdCreateRequest from a dict
chat_gpt_ads_ad_create_request_from_dict = ChatGPTAdsAdCreateRequest.from_dict(chat_gpt_ads_ad_create_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


