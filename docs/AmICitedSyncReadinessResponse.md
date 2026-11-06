# AmICitedSyncReadinessResponse

Import progress and mart freshness for requested report windows.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**statuses** | [**List[AmICitedPlatformSyncStatusResponse]**](AmICitedPlatformSyncStatusResponse.md) |  | 
**pending_mart_partitions** | [**List[AmICitedPendingMartPartitionResponse]**](AmICitedPendingMartPartitionResponse.md) |  | 

## Example

```python
from flowhunt.models.am_i_cited_sync_readiness_response import AmICitedSyncReadinessResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedSyncReadinessResponse from a JSON string
am_i_cited_sync_readiness_response_instance = AmICitedSyncReadinessResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedSyncReadinessResponse.to_json())

# convert the object into a dict
am_i_cited_sync_readiness_response_dict = am_i_cited_sync_readiness_response_instance.to_dict()
# create an instance of AmICitedSyncReadinessResponse from a dict
am_i_cited_sync_readiness_response_from_dict = AmICitedSyncReadinessResponse.from_dict(am_i_cited_sync_readiness_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


