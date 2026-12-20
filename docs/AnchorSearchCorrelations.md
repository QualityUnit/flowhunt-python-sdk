# AnchorSearchCorrelations

Spearman coefficients against the supported search metrics.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**clicks** | **float** |  | [optional] 
**impressions** | **float** |  | [optional] 
**avg_position** | **float** |  | [optional] 

## Example

```python
from flowhunt.models.anchor_search_correlations import AnchorSearchCorrelations

# TODO update the JSON string below
json = "{}"
# create an instance of AnchorSearchCorrelations from a JSON string
anchor_search_correlations_instance = AnchorSearchCorrelations.from_json(json)
# print the JSON string representation of the object
print(AnchorSearchCorrelations.to_json())

# convert the object into a dict
anchor_search_correlations_dict = anchor_search_correlations_instance.to_dict()
# create an instance of AnchorSearchCorrelations from a dict
anchor_search_correlations_from_dict = AnchorSearchCorrelations.from_dict(anchor_search_correlations_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


