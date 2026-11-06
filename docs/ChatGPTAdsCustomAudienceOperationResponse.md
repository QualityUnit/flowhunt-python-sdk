# ChatGPTAdsCustomAudienceOperationResponse

Current state of an asynchronous custom-audience operation.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**operation_id** | **str** |  | [optional] 
**custom_audience_id** | **str** |  | [optional] 
**operation** | **str** |  | [optional] 
**status** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.chat_gpt_ads_custom_audience_operation_response import ChatGPTAdsCustomAudienceOperationResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ChatGPTAdsCustomAudienceOperationResponse from a JSON string
chat_gpt_ads_custom_audience_operation_response_instance = ChatGPTAdsCustomAudienceOperationResponse.from_json(json)
# print the JSON string representation of the object
print(ChatGPTAdsCustomAudienceOperationResponse.to_json())

# convert the object into a dict
chat_gpt_ads_custom_audience_operation_response_dict = chat_gpt_ads_custom_audience_operation_response_instance.to_dict()
# create an instance of ChatGPTAdsCustomAudienceOperationResponse from a dict
chat_gpt_ads_custom_audience_operation_response_from_dict = ChatGPTAdsCustomAudienceOperationResponse.from_dict(chat_gpt_ads_custom_audience_operation_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


