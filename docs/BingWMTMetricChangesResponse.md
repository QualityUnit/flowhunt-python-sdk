# BingWMTMetricChangesResponse

Current-versus-comparison Bing metric changes.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**clicks** | **float** |  | 
**impressions** | **float** |  | 
**ctr** | **float** |  | 
**average_position** | **float** |  | 

## Example

```python
from flowhunt.models.bing_wmt_metric_changes_response import BingWMTMetricChangesResponse

# TODO update the JSON string below
json = "{}"
# create an instance of BingWMTMetricChangesResponse from a JSON string
bing_wmt_metric_changes_response_instance = BingWMTMetricChangesResponse.from_json(json)
# print the JSON string representation of the object
print(BingWMTMetricChangesResponse.to_json())

# convert the object into a dict
bing_wmt_metric_changes_response_dict = bing_wmt_metric_changes_response_instance.to_dict()
# create an instance of BingWMTMetricChangesResponse from a dict
bing_wmt_metric_changes_response_from_dict = BingWMTMetricChangesResponse.from_dict(bing_wmt_metric_changes_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


