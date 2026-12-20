# FlowTargetSchema

A priority page the source does not link to.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**target_id** | **str** |  | 
**url** | **str** |  | 
**anchor** | **str** | The priority page&#39;s top Search Console query | [optional] 

## Example

```python
from flowhunt.models.flow_target_schema import FlowTargetSchema

# TODO update the JSON string below
json = "{}"
# create an instance of FlowTargetSchema from a JSON string
flow_target_schema_instance = FlowTargetSchema.from_json(json)
# print the JSON string representation of the object
print(FlowTargetSchema.to_json())

# convert the object into a dict
flow_target_schema_dict = flow_target_schema_instance.to_dict()
# create an instance of FlowTargetSchema from a dict
flow_target_schema_from_dict = FlowTargetSchema.from_dict(flow_target_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


