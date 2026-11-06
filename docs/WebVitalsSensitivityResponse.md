# WebVitalsSensitivityResponse

Persisted exact-URL Web Vitals evidence for one prompt snapshot.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**lcp** | [**WebVitalsSensitivityMetricResponse**](WebVitalsSensitivityMetricResponse.md) |  | 
**inp** | [**WebVitalsSensitivityMetricResponse**](WebVitalsSensitivityMetricResponse.md) |  | 
**cls** | [**WebVitalsSensitivityMetricResponse**](WebVitalsSensitivityMetricResponse.md) |  | 
**fcp** | [**WebVitalsSensitivityMetricResponse**](WebVitalsSensitivityMetricResponse.md) |  | 
**ttfb** | [**WebVitalsSensitivityMetricResponse**](WebVitalsSensitivityMetricResponse.md) |  | 
**top_urls** | **int** |  | 
**source_at** | **datetime** |  | [optional] 
**computed_at** | **datetime** |  | 
**algorithm_version** | **int** |  | 

## Example

```python
from flowhunt.models.web_vitals_sensitivity_response import WebVitalsSensitivityResponse

# TODO update the JSON string below
json = "{}"
# create an instance of WebVitalsSensitivityResponse from a JSON string
web_vitals_sensitivity_response_instance = WebVitalsSensitivityResponse.from_json(json)
# print the JSON string representation of the object
print(WebVitalsSensitivityResponse.to_json())

# convert the object into a dict
web_vitals_sensitivity_response_dict = web_vitals_sensitivity_response_instance.to_dict()
# create an instance of WebVitalsSensitivityResponse from a dict
web_vitals_sensitivity_response_from_dict = WebVitalsSensitivityResponse.from_dict(web_vitals_sensitivity_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


