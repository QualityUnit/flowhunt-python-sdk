# LighthouseReportResponse

A scoped Lighthouse report job and its partial or archived results.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**report_id** | **str** |  | 
**domain_id** | **str** |  | 
**source** | **str** |  | 
**run_id** | **str** |  | [optional] 
**strategy** | **str** |  | 
**status** | **str** |  | 
**created_at** | **datetime** |  | 
**updated_at** | **datetime** |  | 
**expires_at** | **datetime** |  | 
**urls_available** | **int** |  | 
**directories_available** | **int** |  | 
**directories_sampled** | **int** |  | 
**urls_planned** | **int** |  | 
**urls_completed** | **int** |  | 
**urls_failed** | **int** |  | 
**error** | **str** |  | [optional] 
**archived_at** | **datetime** |  | [optional] 
**archive_error** | **str** |  | [optional] 
**pages** | [**List[LighthousePageReport]**](LighthousePageReport.md) |  | 

## Example

```python
from flowhunt.models.lighthouse_report_response import LighthouseReportResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LighthouseReportResponse from a JSON string
lighthouse_report_response_instance = LighthouseReportResponse.from_json(json)
# print the JSON string representation of the object
print(LighthouseReportResponse.to_json())

# convert the object into a dict
lighthouse_report_response_dict = lighthouse_report_response_instance.to_dict()
# create an instance of LighthouseReportResponse from a dict
lighthouse_report_response_from_dict = LighthouseReportResponse.from_dict(lighthouse_report_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


