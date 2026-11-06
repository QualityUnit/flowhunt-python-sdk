# AmICitedReceivedReportScheduleListResponse

The schedules that mail the caller in one workspace.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[AmICitedReceivedReportScheduleResponse]**](AmICitedReceivedReportScheduleResponse.md) |  | 

## Example

```python
from flowhunt.models.am_i_cited_received_report_schedule_list_response import AmICitedReceivedReportScheduleListResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedReceivedReportScheduleListResponse from a JSON string
am_i_cited_received_report_schedule_list_response_instance = AmICitedReceivedReportScheduleListResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedReceivedReportScheduleListResponse.to_json())

# convert the object into a dict
am_i_cited_received_report_schedule_list_response_dict = am_i_cited_received_report_schedule_list_response_instance.to_dict()
# create an instance of AmICitedReceivedReportScheduleListResponse from a dict
am_i_cited_received_report_schedule_list_response_from_dict = AmICitedReceivedReportScheduleListResponse.from_dict(am_i_cited_received_report_schedule_list_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


