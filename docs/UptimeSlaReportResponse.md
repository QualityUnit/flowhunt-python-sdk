# UptimeSlaReportResponse

Monthly SLA report for every monitor in a domain.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **str** |  | 
**domain_id** | **str** |  | 
**month** | **str** |  | 
**monitors** | [**List[UptimeSlaReportMonitorSchema]**](UptimeSlaReportMonitorSchema.md) |  | [optional] [default to []]

## Example

```python
from flowhunt.models.uptime_sla_report_response import UptimeSlaReportResponse

# TODO update the JSON string below
json = "{}"
# create an instance of UptimeSlaReportResponse from a JSON string
uptime_sla_report_response_instance = UptimeSlaReportResponse.from_json(json)
# print the JSON string representation of the object
print(UptimeSlaReportResponse.to_json())

# convert the object into a dict
uptime_sla_report_response_dict = uptime_sla_report_response_instance.to_dict()
# create an instance of UptimeSlaReportResponse from a dict
uptime_sla_report_response_from_dict = UptimeSlaReportResponse.from_dict(uptime_sla_report_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


