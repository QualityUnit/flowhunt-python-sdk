# EventsInsight


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**start_date** | **date** |  | 
**end_date** | **date** |  | 
**report** | **str** |  | 
**points** | [**List[TrafficPoint]**](TrafficPoint.md) |  | 
**events** | [**List[EventImpact]**](EventImpact.md) |  | 
**window_hours** | **int** |  | 

## Example

```python
from flowhunt.models.events_insight import EventsInsight

# TODO update the JSON string below
json = "{}"
# create an instance of EventsInsight from a JSON string
events_insight_instance = EventsInsight.from_json(json)
# print the JSON string representation of the object
print(EventsInsight.to_json())

# convert the object into a dict
events_insight_dict = events_insight_instance.to_dict()
# create an instance of EventsInsight from a dict
events_insight_from_dict = EventsInsight.from_dict(events_insight_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


