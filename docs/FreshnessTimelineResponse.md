# FreshnessTimelineResponse

The day-by-day churn timeline for a domain and its competitors.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**own_host** | **str** |  | 
**hosts** | **List[str]** |  | 
**days** | **int** |  | 
**since** | **date** |  | 
**until** | **date** |  | 
**rows** | [**List[FreshnessDaySchema]**](FreshnessDaySchema.md) |  | 

## Example

```python
from flowhunt.models.freshness_timeline_response import FreshnessTimelineResponse

# TODO update the JSON string below
json = "{}"
# create an instance of FreshnessTimelineResponse from a JSON string
freshness_timeline_response_instance = FreshnessTimelineResponse.from_json(json)
# print the JSON string representation of the object
print(FreshnessTimelineResponse.to_json())

# convert the object into a dict
freshness_timeline_response_dict = freshness_timeline_response_instance.to_dict()
# create an instance of FreshnessTimelineResponse from a dict
freshness_timeline_response_from_dict = FreshnessTimelineResponse.from_dict(freshness_timeline_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


