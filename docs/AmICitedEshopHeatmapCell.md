# AmICitedEshopHeatmapCell

Orders and net revenue in one (weekday, hour) pair.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**weekday** | **int** |  | 
**hour_of_day** | **int** |  | 
**orders** | **int** |  | 
**revenue_net_micros** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_eshop_heatmap_cell import AmICitedEshopHeatmapCell

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedEshopHeatmapCell from a JSON string
am_i_cited_eshop_heatmap_cell_instance = AmICitedEshopHeatmapCell.from_json(json)
# print the JSON string representation of the object
print(AmICitedEshopHeatmapCell.to_json())

# convert the object into a dict
am_i_cited_eshop_heatmap_cell_dict = am_i_cited_eshop_heatmap_cell_instance.to_dict()
# create an instance of AmICitedEshopHeatmapCell from a dict
am_i_cited_eshop_heatmap_cell_from_dict = AmICitedEshopHeatmapCell.from_dict(am_i_cited_eshop_heatmap_cell_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


