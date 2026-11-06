# A11yCheckResultSchema

A single accessibility check outcome.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**severity** | **str** |  | 
**passed** | **bool** |  | 
**message** | **str** |  | 

## Example

```python
from flowhunt.models.a11y_check_result_schema import A11yCheckResultSchema

# TODO update the JSON string below
json = "{}"
# create an instance of A11yCheckResultSchema from a JSON string
a11y_check_result_schema_instance = A11yCheckResultSchema.from_json(json)
# print the JSON string representation of the object
print(A11yCheckResultSchema.to_json())

# convert the object into a dict
a11y_check_result_schema_dict = a11y_check_result_schema_instance.to_dict()
# create an instance of A11yCheckResultSchema from a dict
a11y_check_result_schema_from_dict = A11yCheckResultSchema.from_dict(a11y_check_result_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


