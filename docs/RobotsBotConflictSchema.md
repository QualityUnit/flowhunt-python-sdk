# RobotsBotConflictSchema

How many sitemap URLs one crawler is forbidden to fetch.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**bot** | **str** |  | 
**disallowed_count** | **int** |  | [optional] [default to 0]

## Example

```python
from flowhunt.models.robots_bot_conflict_schema import RobotsBotConflictSchema

# TODO update the JSON string below
json = "{}"
# create an instance of RobotsBotConflictSchema from a JSON string
robots_bot_conflict_schema_instance = RobotsBotConflictSchema.from_json(json)
# print the JSON string representation of the object
print(RobotsBotConflictSchema.to_json())

# convert the object into a dict
robots_bot_conflict_schema_dict = robots_bot_conflict_schema_instance.to_dict()
# create an instance of RobotsBotConflictSchema from a dict
robots_bot_conflict_schema_from_dict = RobotsBotConflictSchema.from_dict(robots_bot_conflict_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


