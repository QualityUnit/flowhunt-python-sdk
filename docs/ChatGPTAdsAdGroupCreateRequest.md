# ChatGPTAdsAdGroupCreateRequest

A new ad group within a campaign.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**campaign_id** | **str** |  | 
**name** | **str** |  | 
**status** | **str** | Required by the API; paused unless asked for. | [optional] [default to 'paused']
**description** | **str** |  | [optional] 
**idempotency_key** | **str** | Repeat of an earlier create with this key returns the original entity instead of a second one. Keep it stable across retries of the same intended create, and change it for a new one. | [optional] 
**context_hints** | **List[str]** |  | [optional] 
**product_set** | [**ChatGPTAdsProductSet**](ChatGPTAdsProductSet.md) | Which feed products this group advertises. Product-feed campaigns only. | [optional] 
**billing_event_type** | **str** | impression or click — what you are billed for. | [optional] [default to 'click']
**max_bid_micros** | **int** | Bid ceiling per billed event, in micros. | 
**custom_audience_bid_multipliers** | [**List[ChatGPTAdsCustomAudienceBidMultiplier]**](ChatGPTAdsCustomAudienceBidMultiplier.md) |  | [optional] 

## Example

```python
from flowhunt.models.chat_gpt_ads_ad_group_create_request import ChatGPTAdsAdGroupCreateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ChatGPTAdsAdGroupCreateRequest from a JSON string
chat_gpt_ads_ad_group_create_request_instance = ChatGPTAdsAdGroupCreateRequest.from_json(json)
# print the JSON string representation of the object
print(ChatGPTAdsAdGroupCreateRequest.to_json())

# convert the object into a dict
chat_gpt_ads_ad_group_create_request_dict = chat_gpt_ads_ad_group_create_request_instance.to_dict()
# create an instance of ChatGPTAdsAdGroupCreateRequest from a dict
chat_gpt_ads_ad_group_create_request_from_dict = ChatGPTAdsAdGroupCreateRequest.from_dict(chat_gpt_ads_ad_group_create_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


