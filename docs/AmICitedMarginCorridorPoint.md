# AmICitedMarginCorridorPoint

One day's CM2 margin against its trailing baseline.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_date** | **date** |  | 
**margin** | **float** |  | 
**baseline** | **float** | Trailing average of the daily margin — a smoothing baseline, not the window&#39;s margin. | 
**deviation** | **float** |  | 

## Example

```python
from flowhunt.models.am_i_cited_margin_corridor_point import AmICitedMarginCorridorPoint

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedMarginCorridorPoint from a JSON string
am_i_cited_margin_corridor_point_instance = AmICitedMarginCorridorPoint.from_json(json)
# print the JSON string representation of the object
print(AmICitedMarginCorridorPoint.to_json())

# convert the object into a dict
am_i_cited_margin_corridor_point_dict = am_i_cited_margin_corridor_point_instance.to_dict()
# create an instance of AmICitedMarginCorridorPoint from a dict
am_i_cited_margin_corridor_point_from_dict = AmICitedMarginCorridorPoint.from_dict(am_i_cited_margin_corridor_point_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


