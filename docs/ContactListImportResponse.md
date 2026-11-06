# ContactListImportResponse

What a list import created. ``invalid`` is capped, its count is not.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**list_id** | **str** |  | 
**name** | **str** |  | 
**added** | **int** |  | 
**unsubscribed** | **int** |  | 
**invalid** | **List[str]** |  | [optional] [default to []]
**invalid_count** | **int** |  | [optional] [default to 0]

## Example

```python
from flowhunt.models.contact_list_import_response import ContactListImportResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ContactListImportResponse from a JSON string
contact_list_import_response_instance = ContactListImportResponse.from_json(json)
# print the JSON string representation of the object
print(ContactListImportResponse.to_json())

# convert the object into a dict
contact_list_import_response_dict = contact_list_import_response_instance.to_dict()
# create an instance of ContactListImportResponse from a dict
contact_list_import_response_from_dict = ContactListImportResponse.from_dict(contact_list_import_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


