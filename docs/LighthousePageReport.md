# LighthousePageReport

Normalized PageSpeed result for one sampled URL.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** |  | 
**directory** | **str** |  | 
**status** | **str** |  | [optional] [default to 'queued']
**error** | **str** |  | [optional] 
**fetched_at** | **datetime** |  | [optional] 
**lighthouse_version** | **str** |  | [optional] 
**final_url** | **str** |  | [optional] 
**categories** | [**LighthouseCategoryScores**](LighthouseCategoryScores.md) |  | [optional] 
**metrics** | [**LighthouseMetrics**](LighthouseMetrics.md) |  | [optional] 
**field_data** | [**LighthouseFieldData**](LighthouseFieldData.md) |  | [optional] 
**resources** | [**LighthouseResources**](LighthouseResources.md) |  | [optional] 
**audits** | [**List[LighthouseAudit]**](LighthouseAudit.md) |  | [optional] 

## Example

```python
from flowhunt.models.lighthouse_page_report import LighthousePageReport

# TODO update the JSON string below
json = "{}"
# create an instance of LighthousePageReport from a JSON string
lighthouse_page_report_instance = LighthousePageReport.from_json(json)
# print the JSON string representation of the object
print(LighthousePageReport.to_json())

# convert the object into a dict
lighthouse_page_report_dict = lighthouse_page_report_instance.to_dict()
# create an instance of LighthousePageReport from a dict
lighthouse_page_report_from_dict = LighthousePageReport.from_dict(lighthouse_page_report_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


