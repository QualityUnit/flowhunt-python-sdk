# CoreWebVitalsOverviewResponse

Serialize the latest nullable p75 values and their CrUX coverage.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**availability** | [**MetricAvailability**](MetricAvailability.md) |  | 
**passes** | **bool** |  | [optional] 
**fetched_at** | **datetime** |  | [optional] 
**lcp_p75_ms** | **int** |  | [optional] 
**inp_p75_ms** | **int** |  | [optional] 
**cls_p75** | **float** |  | [optional] 
**fcp_p75_ms** | **int** |  | [optional] 
**ttfb_p75_ms** | **int** |  | [optional] 
**coverage** | **str** |  | [optional] 
**lcp_distribution** | **List[object]** |  | [optional] 
**inp_distribution** | **List[object]** |  | [optional] 
**cls_distribution** | **List[object]** |  | [optional] 
**fcp_distribution** | **List[object]** |  | [optional] 
**ttfb_distribution** | **List[object]** |  | [optional] 

## Example

```python
from flowhunt.models.core_web_vitals_overview_response import CoreWebVitalsOverviewResponse

# TODO update the JSON string below
json = "{}"
# create an instance of CoreWebVitalsOverviewResponse from a JSON string
core_web_vitals_overview_response_instance = CoreWebVitalsOverviewResponse.from_json(json)
# print the JSON string representation of the object
print(CoreWebVitalsOverviewResponse.to_json())

# convert the object into a dict
core_web_vitals_overview_response_dict = core_web_vitals_overview_response_instance.to_dict()
# create an instance of CoreWebVitalsOverviewResponse from a dict
core_web_vitals_overview_response_from_dict = CoreWebVitalsOverviewResponse.from_dict(core_web_vitals_overview_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


