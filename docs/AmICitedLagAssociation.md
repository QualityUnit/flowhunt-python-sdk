# AmICitedLagAssociation

Branded and non-branded correlations for one calendar-day lag.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**lag_days** | **int** |  | 
**paired_days** | **int** |  | 
**branded_clicks_correlation** | **float** |  | 
**non_branded_clicks_correlation** | **float** |  | 

## Example

```python
from flowhunt.models.am_i_cited_lag_association import AmICitedLagAssociation

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedLagAssociation from a JSON string
am_i_cited_lag_association_instance = AmICitedLagAssociation.from_json(json)
# print the JSON string representation of the object
print(AmICitedLagAssociation.to_json())

# convert the object into a dict
am_i_cited_lag_association_dict = am_i_cited_lag_association_instance.to_dict()
# create an instance of AmICitedLagAssociation from a dict
am_i_cited_lag_association_from_dict = AmICitedLagAssociation.from_dict(am_i_cited_lag_association_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


