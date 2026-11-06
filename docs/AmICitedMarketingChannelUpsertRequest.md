# AmICitedMarketingChannelUpsertRequest

One marketing channel no ad platform reports.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**channel_id** | **str** | Omit to create; supply to edit an existing channel | [optional] 
**name** | **str** | What the reports call it, e.g. Heureka.sk or Influencers | 
**kind** | [**MarketingChannelKind**](MarketingChannelKind.md) |  | 
**ad_platform** | [**AdPlatform**](AdPlatform.md) | Set only when this channel holds costs of an ad platform that is also imported, so a model holding both warns about double counting | [optional] 
**ga4_match** | [**List[AmICitedGa4MatchRule]**](AmICitedGa4MatchRule.md) | UTM rules pairing the channel with its GA4 visits, all of which must hold; the visits&#39; last-touch orders and revenue count for the channel. Omit to keep the saved rules, send [] to remove them | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_marketing_channel_upsert_request import AmICitedMarketingChannelUpsertRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedMarketingChannelUpsertRequest from a JSON string
am_i_cited_marketing_channel_upsert_request_instance = AmICitedMarketingChannelUpsertRequest.from_json(json)
# print the JSON string representation of the object
print(AmICitedMarketingChannelUpsertRequest.to_json())

# convert the object into a dict
am_i_cited_marketing_channel_upsert_request_dict = am_i_cited_marketing_channel_upsert_request_instance.to_dict()
# create an instance of AmICitedMarketingChannelUpsertRequest from a dict
am_i_cited_marketing_channel_upsert_request_from_dict = AmICitedMarketingChannelUpsertRequest.from_dict(am_i_cited_marketing_channel_upsert_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


