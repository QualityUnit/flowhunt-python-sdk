# ImpactMetricSchema

The metric this measurement is for -- enough to label a select option.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**metric_key** | **str** |  | 
**label** | **str** |  | 
**unit** | [**AppDomainAmicitedAnnotationMetricsRegistryMetricUnit**](AppDomainAmicitedAnnotationMetricsRegistryMetricUnit.md) |  | 
**channel** | [**AppDomainAmicitedAnnotationMetricsRegistryMetricChannel**](AppDomainAmicitedAnnotationMetricsRegistryMetricChannel.md) |  | 

## Example

```python
from flowhunt.models.impact_metric_schema import ImpactMetricSchema

# TODO update the JSON string below
json = "{}"
# create an instance of ImpactMetricSchema from a JSON string
impact_metric_schema_instance = ImpactMetricSchema.from_json(json)
# print the JSON string representation of the object
print(ImpactMetricSchema.to_json())

# convert the object into a dict
impact_metric_schema_dict = impact_metric_schema_instance.to_dict()
# create an instance of ImpactMetricSchema from a dict
impact_metric_schema_from_dict = ImpactMetricSchema.from_dict(impact_metric_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


