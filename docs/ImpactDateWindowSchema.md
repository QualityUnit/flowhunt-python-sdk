# ImpactDateWindowSchema

One inclusive comparison window's boundaries.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**start** | **date** |  | 
**end** | **date** |  | 
**days** | **int** |  | 

## Example

```python
from flowhunt.models.impact_date_window_schema import ImpactDateWindowSchema

# TODO update the JSON string below
json = "{}"
# create an instance of ImpactDateWindowSchema from a JSON string
impact_date_window_schema_instance = ImpactDateWindowSchema.from_json(json)
# print the JSON string representation of the object
print(ImpactDateWindowSchema.to_json())

# convert the object into a dict
impact_date_window_schema_dict = impact_date_window_schema_instance.to_dict()
# create an instance of ImpactDateWindowSchema from a dict
impact_date_window_schema_from_dict = ImpactDateWindowSchema.from_dict(impact_date_window_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


