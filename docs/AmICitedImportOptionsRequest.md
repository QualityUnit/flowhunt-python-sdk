# AmICitedImportOptionsRequest

The mapping to price every offered window against.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**integration_id** | **str** |  | 
**external_account_id** | **str** |  | [optional] 
**external_account_ids** | **List[str]** |  | [optional] 
**external_property** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_import_options_request import AmICitedImportOptionsRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedImportOptionsRequest from a JSON string
am_i_cited_import_options_request_instance = AmICitedImportOptionsRequest.from_json(json)
# print the JSON string representation of the object
print(AmICitedImportOptionsRequest.to_json())

# convert the object into a dict
am_i_cited_import_options_request_dict = am_i_cited_import_options_request_instance.to_dict()
# create an instance of AmICitedImportOptionsRequest from a dict
am_i_cited_import_options_request_from_dict = AmICitedImportOptionsRequest.from_dict(am_i_cited_import_options_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


