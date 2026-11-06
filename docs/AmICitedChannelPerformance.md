# AmICitedChannelPerformance

One channel's measured delivery and separately named attribution estimates.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**channel** | **str** |  | 
**is_connected** | **bool** |  | 
**unavailable_reason** | **str** |  | 
**spend_micros** | **int** |  | 
**clicks** | **int** |  | 
**impressions** | **int** |  | 
**tracked_conversions** | **float** |  | 
**attributed_orders_est** | **float** |  | 
**attributed_revenue_est_micros** | **int** |  | 
**cm2_contribution_est_micros** | **int** |  | 
**cm3_after_channel_spend_est_micros** | **int** |  | 
**attribution_method** | **str** |  | 
**attribution_confidence** | **str** |  | 
**contribution_unavailable_reason** | **str** |  | 
**organic_average_position** | **float** | SUM(position_impressions) / SUM(impressions), never AVG(position). | 
**custom_channel_kind** | **str** | Set on a custom marketing channel row (influencers, Heureka); its attribution fields stay null | [optional] 
**ctr** | **float** |  | 
**roas** | **float** | Null for organic because zero spend makes ROAS undefined. | 
**cpo_micros** | **float** |  | 

## Example

```python
from flowhunt.models.am_i_cited_channel_performance import AmICitedChannelPerformance

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedChannelPerformance from a JSON string
am_i_cited_channel_performance_instance = AmICitedChannelPerformance.from_json(json)
# print the JSON string representation of the object
print(AmICitedChannelPerformance.to_json())

# convert the object into a dict
am_i_cited_channel_performance_dict = am_i_cited_channel_performance_instance.to_dict()
# create an instance of AmICitedChannelPerformance from a dict
am_i_cited_channel_performance_from_dict = AmICitedChannelPerformance.from_dict(am_i_cited_channel_performance_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


