# AmICitedReceivedReportScheduleResponse

One schedule that mails the caller, named the way the email names it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**schedule_id** | **str** |  | 
**domain_id** | **str** |  | 
**domain_name** | **str** |  | 
**name** | **str** |  | 
**frequency** | **str** |  | 
**enabled** | **bool** |  | 

## Example

```python
from flowhunt.models.am_i_cited_received_report_schedule_response import AmICitedReceivedReportScheduleResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedReceivedReportScheduleResponse from a JSON string
am_i_cited_received_report_schedule_response_instance = AmICitedReceivedReportScheduleResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedReceivedReportScheduleResponse.to_json())

# convert the object into a dict
am_i_cited_received_report_schedule_response_dict = am_i_cited_received_report_schedule_response_instance.to_dict()
# create an instance of AmICitedReceivedReportScheduleResponse from a dict
am_i_cited_received_report_schedule_response_from_dict = AmICitedReceivedReportScheduleResponse.from_dict(am_i_cited_received_report_schedule_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


