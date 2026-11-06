# LighthouseReportRequest

One URL or a representative sample from one completed audit run.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**strategy** | **str** |  | [optional] [default to 'mobile']
**url** | **str** |  | [optional] 
**run_id** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.lighthouse_report_request import LighthouseReportRequest

# TODO update the JSON string below
json = "{}"
# create an instance of LighthouseReportRequest from a JSON string
lighthouse_report_request_instance = LighthouseReportRequest.from_json(json)
# print the JSON string representation of the object
print(LighthouseReportRequest.to_json())

# convert the object into a dict
lighthouse_report_request_dict = lighthouse_report_request_instance.to_dict()
# create an instance of LighthouseReportRequest from a dict
lighthouse_report_request_from_dict = LighthouseReportRequest.from_dict(lighthouse_report_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


