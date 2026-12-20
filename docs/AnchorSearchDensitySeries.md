# AnchorSearchDensitySeries

One match-mode and metric view of the same query/page population.  Count metrics expose arithmetic per-query/page means. Average position is impression-weighted and remains the observed position rather than a band midpoint.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**match_mode** | **str** |  | 
**metric** | **str** |  | 
**eligible_count** | **int** |  | 
**excluded_count** | **int** |  | 
**cells** | [**List[AnchorSearchDensityCell]**](AnchorSearchDensityCell.md) |  | [optional] 

## Example

```python
from flowhunt.models.anchor_search_density_series import AnchorSearchDensitySeries

# TODO update the JSON string below
json = "{}"
# create an instance of AnchorSearchDensitySeries from a JSON string
anchor_search_density_series_instance = AnchorSearchDensitySeries.from_json(json)
# print the JSON string representation of the object
print(AnchorSearchDensitySeries.to_json())

# convert the object into a dict
anchor_search_density_series_dict = anchor_search_density_series_instance.to_dict()
# create an instance of AnchorSearchDensitySeries from a dict
anchor_search_density_series_from_dict = AnchorSearchDensitySeries.from_dict(anchor_search_density_series_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


