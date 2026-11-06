# LinkPlacementSchema

One shop resource carrying links written by a rule.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**platform** | **str** |  | 
**resource_type** | **str** |  | 
**external_resource_id** | **str** |  | 
**resource_url** | **str** |  | [optional] 
**resource_title** | **str** |  | [optional] 
**links_written** | **int** |  | [optional] [default to 0]
**rule_ids** | **List[str]** |  | [optional] 
**last_applied_at** | **datetime** |  | [optional] 
**last_removed_at** | **datetime** |  | [optional] 
**last_error** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.link_placement_schema import LinkPlacementSchema

# TODO update the JSON string below
json = "{}"
# create an instance of LinkPlacementSchema from a JSON string
link_placement_schema_instance = LinkPlacementSchema.from_json(json)
# print the JSON string representation of the object
print(LinkPlacementSchema.to_json())

# convert the object into a dict
link_placement_schema_dict = link_placement_schema_instance.to_dict()
# create an instance of LinkPlacementSchema from a dict
link_placement_schema_from_dict = LinkPlacementSchema.from_dict(link_placement_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


