# AuditErrorPagesOverviewResponse

Serialize the error-page count for one exact audit run.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**availability** | [**MetricAvailability**](MetricAvailability.md) |  | 
**pages_with_errors** | **int** |  | [optional] 
**run_id** | **str** |  | [optional] 
**scan_date** | **date** |  | [optional] 

## Example

```python
from flowhunt.models.audit_error_pages_overview_response import AuditErrorPagesOverviewResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AuditErrorPagesOverviewResponse from a JSON string
audit_error_pages_overview_response_instance = AuditErrorPagesOverviewResponse.from_json(json)
# print the JSON string representation of the object
print(AuditErrorPagesOverviewResponse.to_json())

# convert the object into a dict
audit_error_pages_overview_response_dict = audit_error_pages_overview_response_instance.to_dict()
# create an instance of AuditErrorPagesOverviewResponse from a dict
audit_error_pages_overview_response_from_dict = AuditErrorPagesOverviewResponse.from_dict(audit_error_pages_overview_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


