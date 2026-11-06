# ImportantEventImpactResponse

The complete, honest event-impact answer, one entry per requested metric.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**event** | [**ImportantEventSchema**](ImportantEventSchema.md) |  | 
**requested_country_code** | **str** |  | 
**effective_country_code** | **str** |  | 
**geography** | [**ImpactGeography**](ImpactGeography.md) |  | 
**lead_days** | **int** |  | 
**after_days** | **int** |  | 
**metrics** | [**List[MetricImpactSchema]**](MetricImpactSchema.md) |  | 
**confounders** | [**List[ImportantEventSchema]**](ImportantEventSchema.md) |  | 
**method** | **str** |  | 

## Example

```python
from flowhunt.models.important_event_impact_response import ImportantEventImpactResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ImportantEventImpactResponse from a JSON string
important_event_impact_response_instance = ImportantEventImpactResponse.from_json(json)
# print the JSON string representation of the object
print(ImportantEventImpactResponse.to_json())

# convert the object into a dict
important_event_impact_response_dict = important_event_impact_response_instance.to_dict()
# create an instance of ImportantEventImpactResponse from a dict
important_event_impact_response_from_dict = ImportantEventImpactResponse.from_dict(important_event_impact_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


