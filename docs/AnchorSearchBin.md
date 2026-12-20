# AnchorSearchBin

One fixed link-count range aggregated over the full population.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**label** | **str** |  | 
**lower** | **int** |  | 
**upper** | **int** |  | 
**observations** | **int** |  | 
**clicks** | **int** |  | 
**impressions** | **int** |  | 
**avg_position** | **float** |  | 

## Example

```python
from flowhunt.models.anchor_search_bin import AnchorSearchBin

# TODO update the JSON string below
json = "{}"
# create an instance of AnchorSearchBin from a JSON string
anchor_search_bin_instance = AnchorSearchBin.from_json(json)
# print the JSON string representation of the object
print(AnchorSearchBin.to_json())

# convert the object into a dict
anchor_search_bin_dict = anchor_search_bin_instance.to_dict()
# create an instance of AnchorSearchBin from a dict
anchor_search_bin_from_dict = AnchorSearchBin.from_dict(anchor_search_bin_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


