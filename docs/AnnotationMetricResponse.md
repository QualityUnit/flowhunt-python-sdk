# AnnotationMetricResponse

A selectable metric filtered for the domain and requested scope.  Serialized as ``metric_key`` to match the outcome ledger and the expectation builder, which both identify a metric by that name; the registry's own dataclass calls the attribute ``key``, hence the validation alias.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**metric_key** | **str** |  | 
**label** | **str** |  | 
**unit** | [**AppDomainAmicitedAnnotationsEnumsMetricUnit**](AppDomainAmicitedAnnotationsEnumsMetricUnit.md) |  | 
**channel** | [**AppDomainAmicitedAnnotationsEnumsMetricChannel**](AppDomainAmicitedAnnotationsEnumsMetricChannel.md) |  | 
**scope_support** | [**ScopeSupport**](ScopeSupport.md) |  | 
**availability_delay_days** | **int** |  | 
**requires_currency** | **bool** |  | 
**higher_is_better** | **bool** |  | 

## Example

```python
from flowhunt.models.annotation_metric_response import AnnotationMetricResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AnnotationMetricResponse from a JSON string
annotation_metric_response_instance = AnnotationMetricResponse.from_json(json)
# print the JSON string representation of the object
print(AnnotationMetricResponse.to_json())

# convert the object into a dict
annotation_metric_response_dict = annotation_metric_response_instance.to_dict()
# create an instance of AnnotationMetricResponse from a dict
annotation_metric_response_from_dict = AnnotationMetricResponse.from_dict(annotation_metric_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


