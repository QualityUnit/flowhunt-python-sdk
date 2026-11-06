# BacklinkChecksResponse

Paginated backlink check history.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**checks** | [**List[BacklinkCheckSchema]**](BacklinkCheckSchema.md) |  | [optional] 
**total** | **int** |  | [optional] [default to 0]

## Example

```python
from flowhunt.models.backlink_checks_response import BacklinkChecksResponse

# TODO update the JSON string below
json = "{}"
# create an instance of BacklinkChecksResponse from a JSON string
backlink_checks_response_instance = BacklinkChecksResponse.from_json(json)
# print the JSON string representation of the object
print(BacklinkChecksResponse.to_json())

# convert the object into a dict
backlink_checks_response_dict = backlink_checks_response_instance.to_dict()
# create an instance of BacklinkChecksResponse from a dict
backlink_checks_response_from_dict = BacklinkChecksResponse.from_dict(backlink_checks_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


