# AmICitedMonitoringPreviewRequest

Advisory forecast request; it never persists or reserves quota.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **str** |  | 
**domain_id** | **str** |  | [optional] 
**proposal** | [**AmICitedMonitoringProposal**](AmICitedMonitoringProposal.md) |  | 
**overrides** | [**AmICitedMonitoringOverrides**](AmICitedMonitoringOverrides.md) |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_monitoring_preview_request import AmICitedMonitoringPreviewRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedMonitoringPreviewRequest from a JSON string
am_i_cited_monitoring_preview_request_instance = AmICitedMonitoringPreviewRequest.from_json(json)
# print the JSON string representation of the object
print(AmICitedMonitoringPreviewRequest.to_json())

# convert the object into a dict
am_i_cited_monitoring_preview_request_dict = am_i_cited_monitoring_preview_request_instance.to_dict()
# create an instance of AmICitedMonitoringPreviewRequest from a dict
am_i_cited_monitoring_preview_request_from_dict = AmICitedMonitoringPreviewRequest.from_dict(am_i_cited_monitoring_preview_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


