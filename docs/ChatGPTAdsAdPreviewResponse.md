# ChatGPTAdsAdPreviewResponse

A short-lived preview link for an ad.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**preview_url** | **str** |  | [optional] 
**expires_at** | **int** |  | [optional] 

## Example

```python
from flowhunt.models.chat_gpt_ads_ad_preview_response import ChatGPTAdsAdPreviewResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ChatGPTAdsAdPreviewResponse from a JSON string
chat_gpt_ads_ad_preview_response_instance = ChatGPTAdsAdPreviewResponse.from_json(json)
# print the JSON string representation of the object
print(ChatGPTAdsAdPreviewResponse.to_json())

# convert the object into a dict
chat_gpt_ads_ad_preview_response_dict = chat_gpt_ads_ad_preview_response_instance.to_dict()
# create an instance of ChatGPTAdsAdPreviewResponse from a dict
chat_gpt_ads_ad_preview_response_from_dict = ChatGPTAdsAdPreviewResponse.from_dict(chat_gpt_ads_ad_preview_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


