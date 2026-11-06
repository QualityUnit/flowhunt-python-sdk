# AmICitedReportScheduleUpdateRequest

A partial edit; omitted fields keep their value.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | [optional] 
**report_slugs** | **List[str]** | Which reports the email links to, as &#x60;report_link&#x60; slugs such as &#x60;reports_striking_distance&#x60; or &#x60;dashboard&#x60;. Each link opens the report with the email&#39;s period as its window. | [optional] 
**frequency** | [**ReportScheduleFrequency**](ReportScheduleFrequency.md) |  | [optional] 
**send_hour_utc** | **int** |  | [optional] 
**recipient_user_ids** | **List[str]** |  | [optional] 
**enabled** | **bool** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_report_schedule_update_request import AmICitedReportScheduleUpdateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedReportScheduleUpdateRequest from a JSON string
am_i_cited_report_schedule_update_request_instance = AmICitedReportScheduleUpdateRequest.from_json(json)
# print the JSON string representation of the object
print(AmICitedReportScheduleUpdateRequest.to_json())

# convert the object into a dict
am_i_cited_report_schedule_update_request_dict = am_i_cited_report_schedule_update_request_instance.to_dict()
# create an instance of AmICitedReportScheduleUpdateRequest from a dict
am_i_cited_report_schedule_update_request_from_dict = AmICitedReportScheduleUpdateRequest.from_dict(am_i_cited_report_schedule_update_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


