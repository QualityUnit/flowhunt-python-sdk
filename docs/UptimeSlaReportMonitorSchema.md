# UptimeSlaReportMonitorSchema

One monitor row in a monthly SLA report.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**monitor_id** | **str** |  | 
**domain_id** | **str** |  | 
**url** | **str** |  | 
**kind** | **str** |  | [optional] [default to 'monitor']
**uptime_pct** | **float** |  | [optional] 
**target_pct** | **str** |  | [optional] 
**met** | **bool** |  | [optional] 
**downtime_minutes** | **float** |  | [optional] 
**error_budget_minutes_total** | **float** |  | [optional] 
**error_budget_minutes_consumed** | **float** |  | [optional] 
**error_budget_minutes_remaining** | **float** |  | [optional] 
**incident_count** | **int** |  | 
**longest_incident_minutes** | **float** |  | 

## Example

```python
from flowhunt.models.uptime_sla_report_monitor_schema import UptimeSlaReportMonitorSchema

# TODO update the JSON string below
json = "{}"
# create an instance of UptimeSlaReportMonitorSchema from a JSON string
uptime_sla_report_monitor_schema_instance = UptimeSlaReportMonitorSchema.from_json(json)
# print the JSON string representation of the object
print(UptimeSlaReportMonitorSchema.to_json())

# convert the object into a dict
uptime_sla_report_monitor_schema_dict = uptime_sla_report_monitor_schema_instance.to_dict()
# create an instance of UptimeSlaReportMonitorSchema from a dict
uptime_sla_report_monitor_schema_from_dict = UptimeSlaReportMonitorSchema.from_dict(uptime_sla_report_monitor_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


