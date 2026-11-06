# RelationTimelineResponse

One page of the workspace's canonical/alternate edges, newest change first.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**entries** | [**List[RelationTimelineEntrySchema]**](RelationTimelineEntrySchema.md) |  | 
**total** | **int** |  | 
**limit** | **int** |  | 
**offset** | **int** |  | 
**traffic_window_days** | **int** |  | 

## Example

```python
from flowhunt.models.relation_timeline_response import RelationTimelineResponse

# TODO update the JSON string below
json = "{}"
# create an instance of RelationTimelineResponse from a JSON string
relation_timeline_response_instance = RelationTimelineResponse.from_json(json)
# print the JSON string representation of the object
print(RelationTimelineResponse.to_json())

# convert the object into a dict
relation_timeline_response_dict = relation_timeline_response_instance.to_dict()
# create an instance of RelationTimelineResponse from a dict
relation_timeline_response_from_dict = RelationTimelineResponse.from_dict(relation_timeline_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


