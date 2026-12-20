# AmICitedPlatformSyncStatusResponse

Current import state for one domain platform.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **str** |  | 
**domain_id** | **str** |  | 
**platform** | [**AmICitedPlatform**](AmICitedPlatform.md) |  | 
**state** | [**AmICitedPlatformSyncState**](AmICitedPlatformSyncState.md) |  | 
**eligible_cutoff** | **date** |  | [optional] 
**expected_delay_days** | **int** |  | [optional] 
**published_through** | **date** |  | [optional] 
**last_run_at** | **str** |  | [optional] 
**last_success_at** | **str** |  | [optional] 
**rows_imported_last_run** | **int** |  | 
**covered_from** | **date** |  | [optional] 
**covered_to** | **date** |  | [optional] 
**pending_from** | **date** |  | [optional] 
**pending_to** | **date** |  | [optional] 
**last_error** | **str** |  | [optional] 
**last_note** | **str** |  | [optional] 
**resumes_after_reconnect** | **bool** |  | [optional] [default to False]
**updated_at** | **str** |  | 

## Example

```python
from flowhunt.models.am_i_cited_platform_sync_status_response import AmICitedPlatformSyncStatusResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPlatformSyncStatusResponse from a JSON string
am_i_cited_platform_sync_status_response_instance = AmICitedPlatformSyncStatusResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedPlatformSyncStatusResponse.to_json())

# convert the object into a dict
am_i_cited_platform_sync_status_response_dict = am_i_cited_platform_sync_status_response_instance.to_dict()
# create an instance of AmICitedPlatformSyncStatusResponse from a dict
am_i_cited_platform_sync_status_response_from_dict = AmICitedPlatformSyncStatusResponse.from_dict(am_i_cited_platform_sync_status_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


