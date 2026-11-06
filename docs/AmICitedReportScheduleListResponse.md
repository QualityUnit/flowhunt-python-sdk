# AmICitedReportScheduleListResponse

A domain's scheduled report emails, oldest first.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[AmICitedReportScheduleResponse]**](AmICitedReportScheduleResponse.md) |  | 

## Example

```python
from flowhunt.models.am_i_cited_report_schedule_list_response import AmICitedReportScheduleListResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedReportScheduleListResponse from a JSON string
am_i_cited_report_schedule_list_response_instance = AmICitedReportScheduleListResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedReportScheduleListResponse.to_json())

# convert the object into a dict
am_i_cited_report_schedule_list_response_dict = am_i_cited_report_schedule_list_response_instance.to_dict()
# create an instance of AmICitedReportScheduleListResponse from a dict
am_i_cited_report_schedule_list_response_from_dict = AmICitedReportScheduleListResponse.from_dict(am_i_cited_report_schedule_list_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


