# ChatGPTAdsCustomAudienceResponse

A custom audience or audience mutation result.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | [optional] 
**name** | **str** |  | [optional] 
**description** | **str** |  | [optional] 
**status** | **str** |  | [optional] 
**matched_count_range** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.chat_gpt_ads_custom_audience_response import ChatGPTAdsCustomAudienceResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ChatGPTAdsCustomAudienceResponse from a JSON string
chat_gpt_ads_custom_audience_response_instance = ChatGPTAdsCustomAudienceResponse.from_json(json)
# print the JSON string representation of the object
print(ChatGPTAdsCustomAudienceResponse.to_json())

# convert the object into a dict
chat_gpt_ads_custom_audience_response_dict = chat_gpt_ads_custom_audience_response_instance.to_dict()
# create an instance of ChatGPTAdsCustomAudienceResponse from a dict
chat_gpt_ads_custom_audience_response_from_dict = ChatGPTAdsCustomAudienceResponse.from_dict(chat_gpt_ads_custom_audience_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


