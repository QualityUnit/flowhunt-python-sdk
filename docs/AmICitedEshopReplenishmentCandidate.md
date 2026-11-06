# AmICitedEshopReplenishmentCandidate

One customer x product pair whose own cadence says they are due now.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**customer_key** | **str** |  | 
**customer_name** | **str** |  | 
**product_key** | **str** |  | 
**product_name** | **str** |  | 
**purchases** | **int** |  | 
**mean_interval_days** | **float** |  | 
**days_since_last** | **int** |  | 
**expected_value_micros** | **float** |  | 
**status** | **str** | &#x60;due&#x60; at the mean interval, &#x60;overdue&#x60; past 1.5x it. | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_replenishment_candidate import AmICitedEshopReplenishmentCandidate

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopReplenishmentCandidate from a JSON string
am_i_cited_eshop_replenishment_candidate_instance = AmICitedEshopReplenishmentCandidate.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopReplenishmentCandidate.to_json())

# convert the object into a dict
am_i_cited_eshop_replenishment_candidate_dict = am_i_cited_eshop_replenishment_candidate_instance.to_dict()
# create an instance of AmICitedEshopReplenishmentCandidate from a dict
am_i_cited_eshop_replenishment_candidate_from_dict = AmICitedEshopReplenishmentCandidate.from_dict(am_i_cited_eshop_replenishment_candidate_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


