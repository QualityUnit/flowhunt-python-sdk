# GSCAdvancedReportResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**points** | [**List[GSCAdvancedPointResponse]**](GSCAdvancedPointResponse.md) |  | 
**pages** | [**List[GSCAdvancedPageResponse]**](GSCAdvancedPageResponse.md) |  | 
**available_from** | **str** |  | [optional] 
**first_incomplete_hour** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.gsc_advanced_report_response import GSCAdvancedReportResponse

# TODO update the JSON string below
json = "{}"
# create an instance of GSCAdvancedReportResponse from a JSON string
gsc_advanced_report_response_instance = GSCAdvancedReportResponse.from_json(json)
# print the JSON string representation of the object
print(GSCAdvancedReportResponse.to_json())

# convert the object into a dict
gsc_advanced_report_response_dict = gsc_advanced_report_response_instance.to_dict()
# create an instance of GSCAdvancedReportResponse from a dict
gsc_advanced_report_response_from_dict = GSCAdvancedReportResponse.from_dict(gsc_advanced_report_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


