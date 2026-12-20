# AnchorSearchDensityCell

One occupied half-open density cell over the full saved population.  Count axes use ``[0,1)``, ``[1,2)``, powers of two through ``[8192,16384)``, then ``[16384,infinity)``. Average-position bands use ``[1,11)`` through ``[151,infinity)``.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**x_bin** | **int** |  | 
**y_bin** | **int** |  | 
**x_lower** | **int** |  | 
**x_upper** | **int** |  | 
**y_lower** | **float** |  | 
**y_upper** | **float** |  | 
**observations** | **int** |  | 
**mean_referring_pages** | **float** |  | 
**mean_value** | **float** |  | 

## Example

```python
from flowhunt.models.anchor_search_density_cell import AnchorSearchDensityCell

# TODO update the JSON string below
json = "{}"
# create an instance of AnchorSearchDensityCell from a JSON string
anchor_search_density_cell_instance = AnchorSearchDensityCell.from_json(json)
# print the JSON string representation of the object
print(AnchorSearchDensityCell.to_json())

# convert the object into a dict
anchor_search_density_cell_dict = anchor_search_density_cell_instance.to_dict()
# create an instance of AnchorSearchDensityCell from a dict
anchor_search_density_cell_from_dict = AnchorSearchDensityCell.from_dict(anchor_search_density_cell_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


