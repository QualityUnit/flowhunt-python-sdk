# CruxHomepageMetrics

P75 Core Web Vitals metrics for a homepage/origin from CrUX data.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**lcp_p75_ms** | **int** |  | [optional] 
**inp_p75_ms** | **int** |  | [optional] 
**cls_p75** | **float** |  | [optional] 
**fcp_p75_ms** | **int** |  | [optional] 
**ttfb_p75_ms** | **int** |  | [optional] 
**lcp_softnav_p75_ms** | **int** |  | [optional] 
**inp_softnav_p75_ms** | **int** |  | [optional] 
**cls_softnav_p75** | **float** |  | [optional] 

## Example

```python
from flowhunt.models.crux_homepage_metrics import CruxHomepageMetrics

# TODO update the JSON string below
json = "{}"
# create an instance of CruxHomepageMetrics from a JSON string
crux_homepage_metrics_instance = CruxHomepageMetrics.from_json(json)
# print the JSON string representation of the object
print(CruxHomepageMetrics.to_json())

# convert the object into a dict
crux_homepage_metrics_dict = crux_homepage_metrics_instance.to_dict()
# create an instance of CruxHomepageMetrics from a dict
crux_homepage_metrics_from_dict = CruxHomepageMetrics.from_dict(crux_homepage_metrics_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


