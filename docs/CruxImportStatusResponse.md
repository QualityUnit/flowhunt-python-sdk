# CruxImportStatusResponse

Import state for a domain's CrUX web-vitals data.  ``started`` is true once an import has run at all (any record status); ``last_imported_at`` is the newest stored fetch time (ISO-8601) or null.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**started** | **bool** |  | [optional] [default to False]
**last_imported_at** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.crux_import_status_response import CruxImportStatusResponse

# TODO update the JSON string below
json = "{}"
# create an instance of CruxImportStatusResponse from a JSON string
crux_import_status_response_instance = CruxImportStatusResponse.from_json(json)
# print the JSON string representation of the object
print(CruxImportStatusResponse.to_json())

# convert the object into a dict
crux_import_status_response_dict = crux_import_status_response_instance.to_dict()
# create an instance of CruxImportStatusResponse from a dict
crux_import_status_response_from_dict = CruxImportStatusResponse.from_dict(crux_import_status_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


