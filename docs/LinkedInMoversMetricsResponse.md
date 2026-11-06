# LinkedInMoversMetricsResponse

Carry one campaign group's delivery metrics for one report window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**spend_micros** | **int** |  | 
**impressions** | **int** |  | 
**clicks** | **int** |  | 
**conversions** | **float** |  | 
**ctr** | **float** |  | 
**cpc_micros** | **float** |  | 
**cpa_micros** | **float** |  | 

## Example

```python
from flowhunt.models.linked_in_movers_metrics_response import LinkedInMoversMetricsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LinkedInMoversMetricsResponse from a JSON string
linked_in_movers_metrics_response_instance = LinkedInMoversMetricsResponse.from_json(json)
# print the JSON string representation of the object
print(LinkedInMoversMetricsResponse.to_json())

# convert the object into a dict
linked_in_movers_metrics_response_dict = linked_in_movers_metrics_response_instance.to_dict()
# create an instance of LinkedInMoversMetricsResponse from a dict
linked_in_movers_metrics_response_from_dict = LinkedInMoversMetricsResponse.from_dict(linked_in_movers_metrics_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


