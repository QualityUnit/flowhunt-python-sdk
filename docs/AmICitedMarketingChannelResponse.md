# AmICitedMarketingChannelResponse

A marketing channel and how much is recorded under it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**channel_id** | **str** |  | 
**name** | **str** |  | 
**kind** | **str** |  | 
**ad_platform** | **str** |  | [optional] 
**cost_count** | **int** | Custom costs assigned to the channel | [optional] [default to 0]
**day_count** | **int** | Days with imported daily rows | [optional] [default to 0]
**first_day** | **date** |  | [optional] 
**last_day** | **date** |  | [optional] 
**spend_micros** | **int** | All money recorded under the channel, invoice periods | [optional] [default to 0]
**monthly** | [**List[AmICitedChannelSpendBucket]**](AmICitedChannelSpendBucket.md) | Every month from the first money to the last, zeros included | [optional] 
**sub_labels** | [**List[AmICitedChannelSpendBucket]**](AmICitedChannelSpendBucket.md) | Money per detail, largest first | [optional] 
**ga4_match** | **List[Dict[str, object]]** | UTM rules pairing the channel with GA4 visits; empty if none | [optional] 
**ga4_total** | [**AmICitedChannelGa4Bucket**](AmICitedChannelGa4Bucket.md) | Matched GA4 traffic over the dates the channel&#39;s money covers, or the last year without money; null without rules | [optional] 
**ga4_monthly** | [**List[AmICitedChannelGa4Bucket]**](AmICitedChannelGa4Bucket.md) | Matched GA4 traffic per month | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_marketing_channel_response import AmICitedMarketingChannelResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedMarketingChannelResponse from a JSON string
am_i_cited_marketing_channel_response_instance = AmICitedMarketingChannelResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedMarketingChannelResponse.to_json())

# convert the object into a dict
am_i_cited_marketing_channel_response_dict = am_i_cited_marketing_channel_response_instance.to_dict()
# create an instance of AmICitedMarketingChannelResponse from a dict
am_i_cited_marketing_channel_response_from_dict = AmICitedMarketingChannelResponse.from_dict(am_i_cited_marketing_channel_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


