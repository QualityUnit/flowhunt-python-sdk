# AmICitedPaidOrganicLift

Guarded association report that explicitly avoids a causal verdict.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**available** | **bool** |  | 
**unavailable_reason** | **str** |  | 
**minimum_days** | **int** |  | 
**verdict_available** | **bool** |  | 
**verdict_reason** | **str** |  | 
**strongest_lag_days** | **int** |  | 
**strongest_correlation** | **float** |  | 
**association_only** | **bool** | Always true: correlations are associations, never causal claims. | 
**confounders** | **List[str]** |  | 
**series** | [**List[AmICitedOrganicLiftDay]**](AmICitedOrganicLiftDay.md) |  | 
**lags** | [**List[AmICitedLagAssociation]**](AmICitedLagAssociation.md) |  | 
**channel_associations** | [**List[AmICitedChannelLiftAssociation]**](AmICitedChannelLiftAssociation.md) | Per paid channel, its daily paid clicks against organic clicks. | 

## Example

```python
from flowhunt.models.am_i_cited_paid_organic_lift import AmICitedPaidOrganicLift

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPaidOrganicLift from a JSON string
am_i_cited_paid_organic_lift_instance = AmICitedPaidOrganicLift.from_json(json)
# print the JSON string representation of the object
print(AmICitedPaidOrganicLift.to_json())

# convert the object into a dict
am_i_cited_paid_organic_lift_dict = am_i_cited_paid_organic_lift_instance.to_dict()
# create an instance of AmICitedPaidOrganicLift from a dict
am_i_cited_paid_organic_lift_from_dict = AmICitedPaidOrganicLift.from_dict(am_i_cited_paid_organic_lift_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


