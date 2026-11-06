# BatchWindowResultSchema

One event's one window (lead-up or after), compactly.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pct** | **float** |  | 
**status** | [**BatchWindowStatus**](BatchWindowStatus.md) |  | 

## Example

```python
from flowhunt.models.batch_window_result_schema import BatchWindowResultSchema

# TODO update the JSON string below
json = "{}"
# create an instance of BatchWindowResultSchema from a JSON string
batch_window_result_schema_instance = BatchWindowResultSchema.from_json(json)
# print the JSON string representation of the object
print(BatchWindowResultSchema.to_json())

# convert the object into a dict
batch_window_result_schema_dict = batch_window_result_schema_instance.to_dict()
# create an instance of BatchWindowResultSchema from a dict
batch_window_result_schema_from_dict = BatchWindowResultSchema.from_dict(batch_window_result_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


