# RelationTimelineEntrySchema

One canonical/alternate edge and when the audit saw it change.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**source_url** | **str** |  | 
**source_url_key** | **str** |  | 
**target_url** | **str** |  | 
**target_url_key** | **str** |  | 
**relation** | **str** |  | 
**hreflang** | **str** |  | [optional] 
**source** | **str** |  | 
**first_seen** | **date** |  | 
**last_seen** | **date** |  | 
**removed_at** | **date** |  | [optional] 
**existed_at_first_audit** | **bool** |  | 
**changed_on** | **date** |  | [optional] 
**traffic_before** | [**PageTrafficTotalsSchema**](PageTrafficTotalsSchema.md) |  | [optional] 
**traffic_after** | [**PageTrafficTotalsSchema**](PageTrafficTotalsSchema.md) |  | [optional] 
**days_compared** | **int** |  | [optional] 

## Example

```python
from flowhunt.models.relation_timeline_entry_schema import RelationTimelineEntrySchema

# TODO update the JSON string below
json = "{}"
# create an instance of RelationTimelineEntrySchema from a JSON string
relation_timeline_entry_schema_instance = RelationTimelineEntrySchema.from_json(json)
# print the JSON string representation of the object
print(RelationTimelineEntrySchema.to_json())

# convert the object into a dict
relation_timeline_entry_schema_dict = relation_timeline_entry_schema_instance.to_dict()
# create an instance of RelationTimelineEntrySchema from a dict
relation_timeline_entry_schema_from_dict = RelationTimelineEntrySchema.from_dict(relation_timeline_entry_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


