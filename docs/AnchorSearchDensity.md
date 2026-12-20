# AnchorSearchDensity

Bounded full-population density lifecycle and occupied cells.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **str** |  | 
**series** | [**List[AnchorSearchDensitySeries]**](AnchorSearchDensitySeries.md) |  | [optional] 

## Example

```python
from flowhunt.models.anchor_search_density import AnchorSearchDensity

# TODO update the JSON string below
json = "{}"
# create an instance of AnchorSearchDensity from a JSON string
anchor_search_density_instance = AnchorSearchDensity.from_json(json)
# print the JSON string representation of the object
print(AnchorSearchDensity.to_json())

# convert the object into a dict
anchor_search_density_dict = anchor_search_density_instance.to_dict()
# create an instance of AnchorSearchDensity from a dict
anchor_search_density_from_dict = AnchorSearchDensity.from_dict(anchor_search_density_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


