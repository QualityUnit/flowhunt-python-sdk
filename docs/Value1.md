# Value1

Omitted for 'is_null' and 'is_not_null'; a list of at most 200 values for 'in' and 'not_in'; a single value otherwise. Always bound as a query parameter, never written into the statement.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------

## Example

```python
from flowhunt.models.value1 import Value1

# TODO update the JSON string below
json = "{}"
# create an instance of Value1 from a JSON string
value1_instance = Value1.from_json(json)
# print the JSON string representation of the object
print(Value1.to_json())

# convert the object into a dict
value1_dict = value1_instance.to_dict()
# create an instance of Value1 from a dict
value1_from_dict = Value1.from_dict(value1_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


