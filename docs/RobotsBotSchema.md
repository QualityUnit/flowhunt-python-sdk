# RobotsBotSchema

Whether one crawler may fetch the site root per robots.txt.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**allowed** | **bool** |  | 

## Example

```python
from flowhunt.models.robots_bot_schema import RobotsBotSchema

# TODO update the JSON string below
json = "{}"
# create an instance of RobotsBotSchema from a JSON string
robots_bot_schema_instance = RobotsBotSchema.from_json(json)
# print the JSON string representation of the object
print(RobotsBotSchema.to_json())

# convert the object into a dict
robots_bot_schema_dict = robots_bot_schema_instance.to_dict()
# create an instance of RobotsBotSchema from a dict
robots_bot_schema_from_dict = RobotsBotSchema.from_dict(robots_bot_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


