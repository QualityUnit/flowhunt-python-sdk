# AmICitedMarketingChannelCost

One custom marketing channel's spend for the selected window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**channel_id** | **str** |  | 
**name** | **str** |  | 
**kind** | **str** |  | 
**spend_micros** | **int** | Part of the other-costs line: imported daily rows replace the channel&#39;s costs on the days they cover. | 
**sub_labels** | [**List[AmICitedSubLabelCost]**](AmICitedSubLabelCost.md) |  | 

## Example

```python
from flowhunt.models.am_i_cited_marketing_channel_cost import AmICitedMarketingChannelCost

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedMarketingChannelCost from a JSON string
am_i_cited_marketing_channel_cost_instance = AmICitedMarketingChannelCost.from_json(json)
# print the JSON string representation of the object
print(AmICitedMarketingChannelCost.to_json())

# convert the object into a dict
am_i_cited_marketing_channel_cost_dict = am_i_cited_marketing_channel_cost_instance.to_dict()
# create an instance of AmICitedMarketingChannelCost from a dict
am_i_cited_marketing_channel_cost_from_dict = AmICitedMarketingChannelCost.from_dict(am_i_cited_marketing_channel_cost_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


