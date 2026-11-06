# AmICitedChannelLiftAssociation

One paid channel's clicks correlated with later organic clicks.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**channel** | **str** |  | 
**strongest_lag_days** | **int** |  | 
**strongest_correlation** | **float** | Branded-clicks correlation at strongest_lag_days. | 
**unavailable_reason** | **str** |  | 
**lags** | [**List[AmICitedLagAssociation]**](AmICitedLagAssociation.md) |  | 

## Example

```python
from flowhunt.models.am_i_cited_channel_lift_association import AmICitedChannelLiftAssociation

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedChannelLiftAssociation from a JSON string
am_i_cited_channel_lift_association_instance = AmICitedChannelLiftAssociation.from_json(json)
# print the JSON string representation of the object
print(AmICitedChannelLiftAssociation.to_json())

# convert the object into a dict
am_i_cited_channel_lift_association_dict = am_i_cited_channel_lift_association_instance.to_dict()
# create an instance of AmICitedChannelLiftAssociation from a dict
am_i_cited_channel_lift_association_from_dict = AmICitedChannelLiftAssociation.from_dict(am_i_cited_channel_lift_association_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


