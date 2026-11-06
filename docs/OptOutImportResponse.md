# OptOutImportResponse

What an opt-out import did. ``invalid`` is capped, its count is not.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**opted_out** | **int** |  | 
**already** | **int** |  | 
**invalid** | **List[str]** |  | [optional] [default to []]
**invalid_count** | **int** |  | [optional] [default to 0]

## Example

```python
from flowhunt.models.opt_out_import_response import OptOutImportResponse

# TODO update the JSON string below
json = "{}"
# create an instance of OptOutImportResponse from a JSON string
opt_out_import_response_instance = OptOutImportResponse.from_json(json)
# print the JSON string representation of the object
print(OptOutImportResponse.to_json())

# convert the object into a dict
opt_out_import_response_dict = opt_out_import_response_instance.to_dict()
# create an instance of OptOutImportResponse from a dict
opt_out_import_response_from_dict = OptOutImportResponse.from_dict(opt_out_import_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


