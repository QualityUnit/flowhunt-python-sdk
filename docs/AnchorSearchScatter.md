# AnchorSearchScatter

Deterministic bounded sample used by the scatter plot.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**total** | **int** |  | [optional] [default to 0]
**sampled** | **bool** |  | [optional] [default to False]
**points** | [**List[AnchorSearchRow]**](AnchorSearchRow.md) |  | [optional] 

## Example

```python
from flowhunt.models.anchor_search_scatter import AnchorSearchScatter

# TODO update the JSON string below
json = "{}"
# create an instance of AnchorSearchScatter from a JSON string
anchor_search_scatter_instance = AnchorSearchScatter.from_json(json)
# print the JSON string representation of the object
print(AnchorSearchScatter.to_json())

# convert the object into a dict
anchor_search_scatter_dict = anchor_search_scatter_instance.to_dict()
# create an instance of AnchorSearchScatter from a dict
anchor_search_scatter_from_dict = AnchorSearchScatter.from_dict(anchor_search_scatter_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


