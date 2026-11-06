# AmICitedReportHealthResponse

Explicitly state whether affected figures may be presented.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **str** |  | 
**figures_available** | **bool** |  | 
**failed_check_names** | **List[str]** |  | 
**stale_check_names** | **List[str]** |  | [optional] [default to []]
**detail** | **str** |  | 
**healthy_start** | **date** |  | [optional] 
**healthy_end** | **date** |  | [optional] 
**score** | **int** |  | [optional] 
**score_by_day** | [**List[AmICitedHealthScoreDayResponse]**](AmICitedHealthScoreDayResponse.md) |  | [optional] [default to []]

## Example

```python
from flowhunt.models.am_i_cited_report_health_response import AmICitedReportHealthResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedReportHealthResponse from a JSON string
am_i_cited_report_health_response_instance = AmICitedReportHealthResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedReportHealthResponse.to_json())

# convert the object into a dict
am_i_cited_report_health_response_dict = am_i_cited_report_health_response_instance.to_dict()
# create an instance of AmICitedReportHealthResponse from a dict
am_i_cited_report_health_response_from_dict = AmICitedReportHealthResponse.from_dict(am_i_cited_report_health_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


