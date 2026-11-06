# WebVitalsSensitivityMetricResponse

One metric's score and evidence from the selected result set.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**score** | **int** |  | [optional] 
**known_urls** | **int** |  | 
**good_urls** | **int** |  | 

## Example

```python
from flowhunt.models.web_vitals_sensitivity_metric_response import WebVitalsSensitivityMetricResponse

# TODO update the JSON string below
json = "{}"
# create an instance of WebVitalsSensitivityMetricResponse from a JSON string
web_vitals_sensitivity_metric_response_instance = WebVitalsSensitivityMetricResponse.from_json(json)
# print the JSON string representation of the object
print(WebVitalsSensitivityMetricResponse.to_json())

# convert the object into a dict
web_vitals_sensitivity_metric_response_dict = web_vitals_sensitivity_metric_response_instance.to_dict()
# create an instance of WebVitalsSensitivityMetricResponse from a dict
web_vitals_sensitivity_metric_response_from_dict = WebVitalsSensitivityMetricResponse.from_dict(web_vitals_sensitivity_metric_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


