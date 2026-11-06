# ChatGPTAdsAdGroupUpdateRequest

Fields of an existing ad group that the API lets you change.  `bidding_config` is all-or-nothing: sending `max_bid_micros` alone is rejected with \"Missing required parameter: 'bidding_config.billing_event_type'\", and sending the billing event alone with \"fixed_bid bidding_config requires max_bid_micros\". Both verified live. The flat `max_bid_micros` the *bulk* endpoint demands is rejected here as an unknown parameter — the two shapes genuinely differ.  An ad group cannot be moved between campaigns (`campaign_id` is rejected).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | [optional] 
**description** | **str** |  | [optional] 
**billing_event_type** | **str** |  | [optional] 
**max_bid_micros** | **int** |  | [optional] 
**custom_audience_bid_multipliers** | [**List[ChatGPTAdsCustomAudienceBidMultiplier]**](ChatGPTAdsCustomAudienceBidMultiplier.md) |  | [optional] 
**context_hints** | **List[str]** | Replaces the whole hint list, as the create does. | [optional] 
**product_set** | [**ChatGPTAdsProductSet**](ChatGPTAdsProductSet.md) | Replaces the group&#39;s product set whole, filters included — the same shape the create takes. Product-feed campaigns only. | [optional] 

## Example

```python
from flowhunt.models.chat_gpt_ads_ad_group_update_request import ChatGPTAdsAdGroupUpdateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ChatGPTAdsAdGroupUpdateRequest from a JSON string
chat_gpt_ads_ad_group_update_request_instance = ChatGPTAdsAdGroupUpdateRequest.from_json(json)
# print the JSON string representation of the object
print(ChatGPTAdsAdGroupUpdateRequest.to_json())

# convert the object into a dict
chat_gpt_ads_ad_group_update_request_dict = chat_gpt_ads_ad_group_update_request_instance.to_dict()
# create an instance of ChatGPTAdsAdGroupUpdateRequest from a dict
chat_gpt_ads_ad_group_update_request_from_dict = ChatGPTAdsAdGroupUpdateRequest.from_dict(chat_gpt_ads_ad_group_update_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


