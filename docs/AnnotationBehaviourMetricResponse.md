# AnnotationBehaviourMetricResponse

One Microsoft Clarity metric before and after the change.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**metric_key** | **str** |  | 
**label** | **str** |  | 
**unit** | **str** | count, ratio (0-1) or milliseconds | 
**higher_is_better** | **bool** |  | 
**baseline** | **str** |  | [optional] 
**post** | **str** |  | [optional] 
**delta_percent** | **str** |  | [optional] 
**net_delta_percent** | **str** | The change less the rest of the domain&#39;s change over the same days; absent for a domain-wide annotation | [optional] 
**daily** | [**List[AnnotationBehaviourDailyResponse]**](AnnotationBehaviourDailyResponse.md) |  | 

## Example

```python
from flowhunt.models.annotation_behaviour_metric_response import AnnotationBehaviourMetricResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AnnotationBehaviourMetricResponse from a JSON string
annotation_behaviour_metric_response_instance = AnnotationBehaviourMetricResponse.from_json(json)
# print the JSON string representation of the object
print(AnnotationBehaviourMetricResponse.to_json())

# convert the object into a dict
annotation_behaviour_metric_response_dict = annotation_behaviour_metric_response_instance.to_dict()
# create an instance of AnnotationBehaviourMetricResponse from a dict
annotation_behaviour_metric_response_from_dict = AnnotationBehaviourMetricResponse.from_dict(annotation_behaviour_metric_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


