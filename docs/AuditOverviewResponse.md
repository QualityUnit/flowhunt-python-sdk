# AuditOverviewResponse

Serialize latest audit state and the last reportable run separately.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**availability** | [**MetricAvailability**](MetricAvailability.md) |  | 
**run_id** | **str** |  | [optional] 
**status** | **str** |  | [optional] 
**stop_reason** | **str** |  | [optional] 
**created_at** | **datetime** |  | [optional] 
**finished_at** | **datetime** |  | [optional] 
**scan_date** | **date** |  | [optional] 
**active_run_id** | **str** |  | [optional] 
**active_status** | **str** |  | [optional] 
**active_created_at** | **datetime** |  | [optional] 
**report_run_id** | **str** |  | [optional] 
**report_scan_date** | **date** |  | [optional] 

## Example

```python
from flowhunt.models.audit_overview_response import AuditOverviewResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AuditOverviewResponse from a JSON string
audit_overview_response_instance = AuditOverviewResponse.from_json(json)
# print the JSON string representation of the object
print(AuditOverviewResponse.to_json())

# convert the object into a dict
audit_overview_response_dict = audit_overview_response_instance.to_dict()
# create an instance of AuditOverviewResponse from a dict
audit_overview_response_from_dict = AuditOverviewResponse.from_dict(audit_overview_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


