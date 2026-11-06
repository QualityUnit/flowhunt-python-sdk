# ChatGPTAdsCampaignUpdateRequest

Fields of an existing campaign that the API lets you change.  Every field is optional and only what the caller *set* is forwarded, which is not a nicety: `targeting.locations.include` replaces the whole list, so sending it unasked wipes a campaign's geo targeting. `model_fields_set` is what separates \"left alone\" from \"deliberately cleared\".  Not editable, verified against the live API rather than assumed: `bidding_type` and `mode` are both rejected as \"Unknown parameter\" on update, so a campaign's bidding basis is fixed at creation.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | [optional] 
**description** | **str** |  | [optional] 
**lifetime_spend_limit_micros** | **int** | Lifetime budget in micros. Mutually exclusive with the daily cap. | [optional] 
**daily_spend_limit_micros** | **int** | Daily cap in micros; the API&#39;s minimum is 25000000. Mutually exclusive with the lifetime budget. | [optional] 
**start_time** | **int** | Unix seconds. | [optional] 
**end_time** | **int** | Unix seconds. | [optional] 
**location_ids** | **List[str]** | Replaces the campaign&#39;s targeted locations. Omit to leave them alone; send an empty list to target everywhere. | [optional] 
**custom_audience_ids** | **List[str]** | Replaces the included custom audiences. | [optional] 
**excluded_custom_audience_ids** | **List[str]** | Replaces the excluded custom audiences. | [optional] 
**conversion_event_setting_ids** | **List[str]** | Replaces the events a conversions campaign bids on. | [optional] 

## Example

```python
from flowhunt.models.chat_gpt_ads_campaign_update_request import ChatGPTAdsCampaignUpdateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ChatGPTAdsCampaignUpdateRequest from a JSON string
chat_gpt_ads_campaign_update_request_instance = ChatGPTAdsCampaignUpdateRequest.from_json(json)
# print the JSON string representation of the object
print(ChatGPTAdsCampaignUpdateRequest.to_json())

# convert the object into a dict
chat_gpt_ads_campaign_update_request_dict = chat_gpt_ads_campaign_update_request_instance.to_dict()
# create an instance of ChatGPTAdsCampaignUpdateRequest from a dict
chat_gpt_ads_campaign_update_request_from_dict = ChatGPTAdsCampaignUpdateRequest.from_dict(chat_gpt_ads_campaign_update_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


