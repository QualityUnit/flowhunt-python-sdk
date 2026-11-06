# ChatGPTAdsCustomAudienceUploadResponse

Metadata needed to create an audience from an uploaded identifier file.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**file_id** | **str** |  | 
**filename** | **str** |  | 
**mimetype** | **str** |  | [optional] 
**file_size** | **int** |  | 

## Example

```python
from flowhunt.models.chat_gpt_ads_custom_audience_upload_response import ChatGPTAdsCustomAudienceUploadResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ChatGPTAdsCustomAudienceUploadResponse from a JSON string
chat_gpt_ads_custom_audience_upload_response_instance = ChatGPTAdsCustomAudienceUploadResponse.from_json(json)
# print the JSON string representation of the object
print(ChatGPTAdsCustomAudienceUploadResponse.to_json())

# convert the object into a dict
chat_gpt_ads_custom_audience_upload_response_dict = chat_gpt_ads_custom_audience_upload_response_instance.to_dict()
# create an instance of ChatGPTAdsCustomAudienceUploadResponse from a dict
chat_gpt_ads_custom_audience_upload_response_from_dict = ChatGPTAdsCustomAudienceUploadResponse.from_dict(chat_gpt_ads_custom_audience_upload_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


