# CruxImportTriggerResponse

Response after manually triggering an import; echoes current status.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**started** | **bool** |  | [optional] [default to False]
**last_imported_at** | **str** |  | [optional] 
**status** | **str** |  | [optional] [default to 'dispatched']

## Example

```python
from flowhunt.models.crux_import_trigger_response import CruxImportTriggerResponse

# TODO update the JSON string below
json = "{}"
# create an instance of CruxImportTriggerResponse from a JSON string
crux_import_trigger_response_instance = CruxImportTriggerResponse.from_json(json)
# print the JSON string representation of the object
print(CruxImportTriggerResponse.to_json())

# convert the object into a dict
crux_import_trigger_response_dict = crux_import_trigger_response_instance.to_dict()
# create an instance of CruxImportTriggerResponse from a dict
crux_import_trigger_response_from_dict = CruxImportTriggerResponse.from_dict(crux_import_trigger_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


