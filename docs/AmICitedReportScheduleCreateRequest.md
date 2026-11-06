# AmICitedReportScheduleCreateRequest

A new recurring email of chosen reports about one tracked domain.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain_id** | **str** | The tracked domain the reports are about | 
**name** | **str** |  | 
**report_slugs** | **List[str]** | Which reports the email links to, as &#x60;report_link&#x60; slugs such as &#x60;reports_striking_distance&#x60; or &#x60;dashboard&#x60;. Each link opens the report with the email&#39;s period as its window. | 
**frequency** | [**ReportScheduleFrequency**](ReportScheduleFrequency.md) | weekly covers the last 7 days, monthly the last calendar month | 
**send_hour_utc** | **int** | Hour of the day (UTC) the email goes out | [optional] [default to 8]
**recipient_user_ids** | **List[str]** | Workspace member user ids that receive the email | 
**enabled** | **bool** |  | [optional] [default to True]

## Example

```python
from flowhunt.models.am_i_cited_report_schedule_create_request import AmICitedReportScheduleCreateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedReportScheduleCreateRequest from a JSON string
am_i_cited_report_schedule_create_request_instance = AmICitedReportScheduleCreateRequest.from_json(json)
# print the JSON string representation of the object
print(AmICitedReportScheduleCreateRequest.to_json())

# convert the object into a dict
am_i_cited_report_schedule_create_request_dict = am_i_cited_report_schedule_create_request_instance.to_dict()
# create an instance of AmICitedReportScheduleCreateRequest from a dict
am_i_cited_report_schedule_create_request_from_dict = AmICitedReportScheduleCreateRequest.from_dict(am_i_cited_report_schedule_create_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


