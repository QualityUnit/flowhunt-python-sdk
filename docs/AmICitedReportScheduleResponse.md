# AmICitedReportScheduleResponse

One scheduled report email as stored.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**schedule_id** | **str** |  | 
**domain_id** | **str** |  | 
**name** | **str** |  | 
**report_slugs** | **List[str]** |  | 
**frequency** | **str** |  | 
**send_hour_utc** | **int** |  | 
**recipient_user_ids** | **List[str]** |  | 
**enabled** | **bool** |  | 
**last_sent_at** | **datetime** |  | [optional] 
**created_by** | **str** |  | [optional] 
**created_at** | **datetime** |  | 
**updated_at** | **datetime** |  | 

## Example

```python
from flowhunt.models.am_i_cited_report_schedule_response import AmICitedReportScheduleResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedReportScheduleResponse from a JSON string
am_i_cited_report_schedule_response_instance = AmICitedReportScheduleResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedReportScheduleResponse.to_json())

# convert the object into a dict
am_i_cited_report_schedule_response_dict = am_i_cited_report_schedule_response_instance.to_dict()
# create an instance of AmICitedReportScheduleResponse from a dict
am_i_cited_report_schedule_response_from_dict = AmICitedReportScheduleResponse.from_dict(am_i_cited_report_schedule_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


