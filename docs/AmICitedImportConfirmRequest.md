# AmICitedImportConfirmRequest

Acceptance of a previously issued import quote.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**quote_id** | **str** |  | 

## Example

```python
from flowhunt.models.am_i_cited_import_confirm_request import AmICitedImportConfirmRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedImportConfirmRequest from a JSON string
am_i_cited_import_confirm_request_instance = AmICitedImportConfirmRequest.from_json(json)
# print the JSON string representation of the object
print(AmICitedImportConfirmRequest.to_json())

# convert the object into a dict
am_i_cited_import_confirm_request_dict = am_i_cited_import_confirm_request_instance.to_dict()
# create an instance of AmICitedImportConfirmRequest from a dict
am_i_cited_import_confirm_request_from_dict = AmICitedImportConfirmRequest.from_dict(am_i_cited_import_confirm_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


