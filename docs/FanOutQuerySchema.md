# FanOutQuerySchema

One expanded sub-query, tagged with the category the flow assigned.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**query_text** | **str** |  | 
**category** | **str** |  | 

## Example

```python
from flowhunt.models.fan_out_query_schema import FanOutQuerySchema

# TODO update the JSON string below
json = "{}"
# create an instance of FanOutQuerySchema from a JSON string
fan_out_query_schema_instance = FanOutQuerySchema.from_json(json)
# print the JSON string representation of the object
print(FanOutQuerySchema.to_json())

# convert the object into a dict
fan_out_query_schema_dict = fan_out_query_schema_instance.to_dict()
# create an instance of FanOutQuerySchema from a dict
fan_out_query_schema_from_dict = FanOutQuerySchema.from_dict(fan_out_query_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


