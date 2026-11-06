# AmICitedIncrementalityComparison

Qualified before-and-after comparison without a holdout.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **str** |  | 
**qualification** | **str** |  | 
**earlier** | [**AmICitedAdIntensityPeriod**](AmICitedAdIntensityPeriod.md) |  | 
**later** | [**AmICitedAdIntensityPeriod**](AmICitedAdIntensityPeriod.md) |  | 
**spend_intensity_change_pct** | **float** |  | 
**confounders** | **List[str]** |  | 

## Example

```python
from flowhunt.models.am_i_cited_incrementality_comparison import AmICitedIncrementalityComparison

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedIncrementalityComparison from a JSON string
am_i_cited_incrementality_comparison_instance = AmICitedIncrementalityComparison.from_json(json)
# print the JSON string representation of the object
print(AmICitedIncrementalityComparison.to_json())

# convert the object into a dict
am_i_cited_incrementality_comparison_dict = am_i_cited_incrementality_comparison_instance.to_dict()
# create an instance of AmICitedIncrementalityComparison from a dict
am_i_cited_incrementality_comparison_from_dict = AmICitedIncrementalityComparison.from_dict(am_i_cited_incrementality_comparison_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


