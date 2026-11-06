# StatusPageListResponse

List of workspace status pages.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status_pages** | [**List[StatusPageSchema]**](StatusPageSchema.md) |  | [optional] [default to []]

## Example

```python
from flowhunt.models.status_page_list_response import StatusPageListResponse

# TODO update the JSON string below
json = "{}"
# create an instance of StatusPageListResponse from a JSON string
status_page_list_response_instance = StatusPageListResponse.from_json(json)
# print the JSON string representation of the object
print(StatusPageListResponse.to_json())

# convert the object into a dict
status_page_list_response_dict = status_page_list_response_instance.to_dict()
# create an instance of StatusPageListResponse from a dict
status_page_list_response_from_dict = StatusPageListResponse.from_dict(status_page_list_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


