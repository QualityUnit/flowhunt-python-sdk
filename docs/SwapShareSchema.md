# SwapShareSchema

Partner domains linking to the AmICited domain, and how many it links back.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**linking** | **int** |  | 
**swapped** | **int** |  | 

## Example

```python
from flowhunt.models.swap_share_schema import SwapShareSchema

# TODO update the JSON string below
json = "{}"
# create an instance of SwapShareSchema from a JSON string
swap_share_schema_instance = SwapShareSchema.from_json(json)
# print the JSON string representation of the object
print(SwapShareSchema.to_json())

# convert the object into a dict
swap_share_schema_dict = swap_share_schema_instance.to_dict()
# create an instance of SwapShareSchema from a dict
swap_share_schema_from_dict = SwapShareSchema.from_dict(swap_share_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


