# BingWMTMetricsResponse

Aggregated Bing search metrics for one report period.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**clicks** | **int** |  | 
**impressions** | **int** |  | 
**ctr** | **float** |  | 
**average_position** | **float** |  | 

## Example

```python
from flowhunt.models.bing_wmt_metrics_response import BingWMTMetricsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of BingWMTMetricsResponse from a JSON string
bing_wmt_metrics_response_instance = BingWMTMetricsResponse.from_json(json)
# print the JSON string representation of the object
print(BingWMTMetricsResponse.to_json())

# convert the object into a dict
bing_wmt_metrics_response_dict = bing_wmt_metrics_response_instance.to_dict()
# create an instance of BingWMTMetricsResponse from a dict
bing_wmt_metrics_response_from_dict = BingWMTMetricsResponse.from_dict(bing_wmt_metrics_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


