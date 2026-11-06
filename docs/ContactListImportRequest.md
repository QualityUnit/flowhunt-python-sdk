# ContactListImportRequest

A new named contact list, from pasted or uploaded addresses.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**addresses** | **str** |  | 
**name** | **str** |  | 

## Example

```python
from flowhunt.models.contact_list_import_request import ContactListImportRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ContactListImportRequest from a JSON string
contact_list_import_request_instance = ContactListImportRequest.from_json(json)
# print the JSON string representation of the object
print(ContactListImportRequest.to_json())

# convert the object into a dict
contact_list_import_request_dict = contact_list_import_request_instance.to_dict()
# create an instance of ContactListImportRequest from a dict
contact_list_import_request_from_dict = ContactListImportRequest.from_dict(contact_list_import_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


