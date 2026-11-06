# ChatGPTAdsCustomAudienceBidMultiplier

An audience-specific bid adjustment in micros.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**custom_audience_id** | **str** |  | 
**bid_multiplier_micros** | **int** |  | 

## Example

```python
from flowhunt.models.chat_gpt_ads_custom_audience_bid_multiplier import ChatGPTAdsCustomAudienceBidMultiplier

# TODO update the JSON string below
json = "{}"
# create an instance of ChatGPTAdsCustomAudienceBidMultiplier from a JSON string
chat_gpt_ads_custom_audience_bid_multiplier_instance = ChatGPTAdsCustomAudienceBidMultiplier.from_json(json)
# print the JSON string representation of the object
print(ChatGPTAdsCustomAudienceBidMultiplier.to_json())

# convert the object into a dict
chat_gpt_ads_custom_audience_bid_multiplier_dict = chat_gpt_ads_custom_audience_bid_multiplier_instance.to_dict()
# create an instance of ChatGPTAdsCustomAudienceBidMultiplier from a dict
chat_gpt_ads_custom_audience_bid_multiplier_from_dict = ChatGPTAdsCustomAudienceBidMultiplier.from_dict(chat_gpt_ads_custom_audience_bid_multiplier_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


