# DemandCellItem


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**weekday** | **int** |  | 
**hour** | **int** |  | 
**clicks** | **float** |  | 
**impressions** | **float** |  | 

## Example

```python
from flowhunt.models.demand_cell_item import DemandCellItem

# TODO update the JSON string below
json = "{}"
# create an instance of DemandCellItem from a JSON string
demand_cell_item_instance = DemandCellItem.from_json(json)
# print the JSON string representation of the object
print(DemandCellItem.to_json())

# convert the object into a dict
demand_cell_item_dict = demand_cell_item_instance.to_dict()
# create an instance of DemandCellItem from a dict
demand_cell_item_from_dict = DemandCellItem.from_dict(demand_cell_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


