# MissingAngleSchema

A sub-topic cluster the target page does not land near.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**label** | **str** |  | 
**alignment** | **float** |  | 

## Example

```python
from flowhunt.models.missing_angle_schema import MissingAngleSchema

# TODO update the JSON string below
json = "{}"
# create an instance of MissingAngleSchema from a JSON string
missing_angle_schema_instance = MissingAngleSchema.from_json(json)
# print the JSON string representation of the object
print(MissingAngleSchema.to_json())

# convert the object into a dict
missing_angle_schema_dict = missing_angle_schema_instance.to_dict()
# create an instance of MissingAngleSchema from a dict
missing_angle_schema_from_dict = MissingAngleSchema.from_dict(missing_angle_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


