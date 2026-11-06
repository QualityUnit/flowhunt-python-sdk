# ImportantEventImpactMetricsResponse

The metrics this domain can measure impact for.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**metrics** | [**List[ImpactMetricSchema]**](ImpactMetricSchema.md) |  | 

## Example

```python
from flowhunt.models.important_event_impact_metrics_response import ImportantEventImpactMetricsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ImportantEventImpactMetricsResponse from a JSON string
important_event_impact_metrics_response_instance = ImportantEventImpactMetricsResponse.from_json(json)
# print the JSON string representation of the object
print(ImportantEventImpactMetricsResponse.to_json())

# convert the object into a dict
important_event_impact_metrics_response_dict = important_event_impact_metrics_response_instance.to_dict()
# create an instance of ImportantEventImpactMetricsResponse from a dict
important_event_impact_metrics_response_from_dict = ImportantEventImpactMetricsResponse.from_dict(important_event_impact_metrics_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


