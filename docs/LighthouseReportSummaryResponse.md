# LighthouseReportSummaryResponse

Compact durable history entry for one Lighthouse execution.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**report_id** | **str** |  | 
**domain_id** | **str** |  | 
**strategy** | **str** |  | 
**status** | **str** |  | 
**source** | **str** |  | 
**run_id** | **str** |  | [optional] 
**created_at** | **datetime** |  | 
**updated_at** | **datetime** |  | 
**urls_planned** | **int** |  | 
**urls_completed** | **int** |  | 
**urls_failed** | **int** |  | 
**urls** | **List[str]** |  | 
**measurement** | [**LighthousePageMeasurement**](LighthousePageMeasurement.md) |  | [optional] 
**archived_at** | **datetime** |  | 

## Example

```python
from flowhunt.models.lighthouse_report_summary_response import LighthouseReportSummaryResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LighthouseReportSummaryResponse from a JSON string
lighthouse_report_summary_response_instance = LighthouseReportSummaryResponse.from_json(json)
# print the JSON string representation of the object
print(LighthouseReportSummaryResponse.to_json())

# convert the object into a dict
lighthouse_report_summary_response_dict = lighthouse_report_summary_response_instance.to_dict()
# create an instance of LighthouseReportSummaryResponse from a dict
lighthouse_report_summary_response_from_dict = LighthouseReportSummaryResponse.from_dict(lighthouse_report_summary_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


