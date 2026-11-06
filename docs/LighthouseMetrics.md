# LighthouseMetrics

Lab timing metrics reported by Lighthouse; INP is deliberately absent.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**fcp_ms** | **float** |  | [optional] 
**lcp_ms** | **float** |  | [optional] 
**tbt_ms** | **float** |  | [optional] 
**cls** | **float** |  | [optional] 
**speed_index_ms** | **float** |  | [optional] 
**tti_ms** | **float** |  | [optional] 

## Example

```python
from flowhunt.models.lighthouse_metrics import LighthouseMetrics

# TODO update the JSON string below
json = "{}"
# create an instance of LighthouseMetrics from a JSON string
lighthouse_metrics_instance = LighthouseMetrics.from_json(json)
# print the JSON string representation of the object
print(LighthouseMetrics.to_json())

# convert the object into a dict
lighthouse_metrics_dict = lighthouse_metrics_instance.to_dict()
# create an instance of LighthouseMetrics from a dict
lighthouse_metrics_from_dict = LighthouseMetrics.from_dict(lighthouse_metrics_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


