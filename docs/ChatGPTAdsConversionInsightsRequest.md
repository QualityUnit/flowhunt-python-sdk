# ChatGPTAdsConversionInsightsRequest

A conversion-attribution insights query.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**aggregation_level** | **str** |  | 
**entity_ids** | **List[str]** |  | [optional] 
**time_ranges** | **List[Dict[str, object]]** |  | [optional] 

## Example

```python
from flowhunt.models.chat_gpt_ads_conversion_insights_request import ChatGPTAdsConversionInsightsRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ChatGPTAdsConversionInsightsRequest from a JSON string
chat_gpt_ads_conversion_insights_request_instance = ChatGPTAdsConversionInsightsRequest.from_json(json)
# print the JSON string representation of the object
print(ChatGPTAdsConversionInsightsRequest.to_json())

# convert the object into a dict
chat_gpt_ads_conversion_insights_request_dict = chat_gpt_ads_conversion_insights_request_instance.to_dict()
# create an instance of ChatGPTAdsConversionInsightsRequest from a dict
chat_gpt_ads_conversion_insights_request_from_dict = ChatGPTAdsConversionInsightsRequest.from_dict(chat_gpt_ads_conversion_insights_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


