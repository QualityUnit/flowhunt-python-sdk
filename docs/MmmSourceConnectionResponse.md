# MmmSourceConnectionResponse

Sanitized configured source and its persisted import state.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**platform** | **str** |  | 
**label** | **str** |  | 
**sync_state** | [**AmICitedPlatformSyncState**](AmICitedPlatformSyncState.md) |  | [optional] 
**covered_from** | **date** |  | [optional] 
**covered_to** | **date** |  | [optional] 
**pending_from** | **date** |  | [optional] 
**pending_to** | **date** |  | [optional] 
**retained_from** | **date** |  | [optional] 

## Example

```python
from flowhunt.models.mmm_source_connection_response import MmmSourceConnectionResponse

# TODO update the JSON string below
json = "{}"
# create an instance of MmmSourceConnectionResponse from a JSON string
mmm_source_connection_response_instance = MmmSourceConnectionResponse.from_json(json)
# print the JSON string representation of the object
print(MmmSourceConnectionResponse.to_json())

# convert the object into a dict
mmm_source_connection_response_dict = mmm_source_connection_response_instance.to_dict()
# create an instance of MmmSourceConnectionResponse from a dict
mmm_source_connection_response_from_dict = MmmSourceConnectionResponse.from_dict(mmm_source_connection_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


