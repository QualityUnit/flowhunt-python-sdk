# LighthouseReportHistoryResponse

Cursor page of durable Lighthouse report history.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[LighthouseReportSummaryResponse]**](LighthouseReportSummaryResponse.md) |  | 
**next_cursor** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.lighthouse_report_history_response import LighthouseReportHistoryResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LighthouseReportHistoryResponse from a JSON string
lighthouse_report_history_response_instance = LighthouseReportHistoryResponse.from_json(json)
# print the JSON string representation of the object
print(LighthouseReportHistoryResponse.to_json())

# convert the object into a dict
lighthouse_report_history_response_dict = lighthouse_report_history_response_instance.to_dict()
# create an instance of LighthouseReportHistoryResponse from a dict
lighthouse_report_history_response_from_dict = LighthouseReportHistoryResponse.from_dict(lighthouse_report_history_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


