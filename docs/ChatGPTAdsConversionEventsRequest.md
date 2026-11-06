# ChatGPTAdsConversionEventsRequest

A bounded batch sent with the caller's Conversions API secret.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**conversions_api_key** | **str** |  | 
**pixel_id** | **str** |  | 
**events** | **List[Dict[str, object]]** |  | 
**validate_only** | **bool** |  | [optional] 
**integration_source** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.chat_gpt_ads_conversion_events_request import ChatGPTAdsConversionEventsRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ChatGPTAdsConversionEventsRequest from a JSON string
chat_gpt_ads_conversion_events_request_instance = ChatGPTAdsConversionEventsRequest.from_json(json)
# print the JSON string representation of the object
print(ChatGPTAdsConversionEventsRequest.to_json())

# convert the object into a dict
chat_gpt_ads_conversion_events_request_dict = chat_gpt_ads_conversion_events_request_instance.to_dict()
# create an instance of ChatGPTAdsConversionEventsRequest from a dict
chat_gpt_ads_conversion_events_request_from_dict = ChatGPTAdsConversionEventsRequest.from_dict(chat_gpt_ads_conversion_events_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


