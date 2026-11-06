# ImportantEventImpactBatchResponse

Every event in one window, measured for one metric, in one pass.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**metric** | [**ImpactMetricSchema**](ImpactMetricSchema.md) |  | 
**items** | [**List[BatchImpactItemSchema]**](BatchImpactItemSchema.md) |  | 

## Example

```python
from flowhunt.models.important_event_impact_batch_response import ImportantEventImpactBatchResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ImportantEventImpactBatchResponse from a JSON string
important_event_impact_batch_response_instance = ImportantEventImpactBatchResponse.from_json(json)
# print the JSON string representation of the object
print(ImportantEventImpactBatchResponse.to_json())

# convert the object into a dict
important_event_impact_batch_response_dict = important_event_impact_batch_response_instance.to_dict()
# create an instance of ImportantEventImpactBatchResponse from a dict
important_event_impact_batch_response_from_dict = ImportantEventImpactBatchResponse.from_dict(important_event_impact_batch_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


