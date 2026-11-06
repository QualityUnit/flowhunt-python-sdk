# ChatGPTAdsCampaignCreateRequest

A new campaign. Budget is micros — 1000000 is 1.00 in account currency.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**status** | **str** | Required by the API. Defaults to paused so a create never starts spending before the campaign has been reviewed. | [optional] [default to 'paused']
**description** | **str** |  | [optional] 
**lifetime_spend_limit_micros** | **int** | Lifetime budget in micros; the API&#39;s minimum is 1000000. | 
**bidding_type** | **str** | impressions, clicks, or conversions. | [optional] [default to 'impressions']
**conversion_event_setting_ids** | **List[str]** | Exactly one active event setting when bidding_type is conversions. The API rejects none and rejects more than one. | [optional] 
**mode** | **str** | product_feed makes this a catalogue campaign, whose ad groups advertise products from a feed. Fixed at creation — the API rejects mode on update. | [optional] 
**product_feed_id** | **str** | The feed a product_feed campaign draws from, as shown in Ads Manager under Feeds. Optional at creation (the campaign is created with a null feed) but it must be a feed linked to this ad account. | [optional] 
**idempotency_key** | **str** | Repeat of an earlier create with this key returns the original entity instead of a second one. Keep it stable across retries of the same intended create, and change it for a new one. | [optional] 
**location_ids** | **List[str]** | Geo targeting; ids come from the location search. | [optional] 
**custom_audience_ids** | **List[str]** | Custom audiences to include in targeting. | [optional] 
**excluded_custom_audience_ids** | **List[str]** | Custom audiences to exclude from targeting. | [optional] 
**start_time** | **int** | Unix seconds. | [optional] 
**end_time** | **int** | Unix seconds. | [optional] 

## Example

```python
from flowhunt.models.chat_gpt_ads_campaign_create_request import ChatGPTAdsCampaignCreateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ChatGPTAdsCampaignCreateRequest from a JSON string
chat_gpt_ads_campaign_create_request_instance = ChatGPTAdsCampaignCreateRequest.from_json(json)
# print the JSON string representation of the object
print(ChatGPTAdsCampaignCreateRequest.to_json())

# convert the object into a dict
chat_gpt_ads_campaign_create_request_dict = chat_gpt_ads_campaign_create_request_instance.to_dict()
# create an instance of ChatGPTAdsCampaignCreateRequest from a dict
chat_gpt_ads_campaign_create_request_from_dict = ChatGPTAdsCampaignCreateRequest.from_dict(chat_gpt_ads_campaign_create_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


