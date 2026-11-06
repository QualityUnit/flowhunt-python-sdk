# RecentCheckSchema

One row of the recent-checks feed.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**checked_at** | **datetime** |  | 
**status** | **str** |  | 
**status_code** | **int** |  | [optional] 
**response_time_ms** | **int** |  | [optional] 
**response_bytes** | **int** |  | [optional] 
**error** | **str** |  | [optional] 
**in_maintenance** | **bool** |  | [optional] [default to False]
**response_headers** | **Dict[str, str]** |  | [optional] 
**body_excerpt** | **str** |  | [optional] 
**step_results** | **List[Dict[str, object]]** |  | [optional] 

## Example

```python
from flowhunt.models.recent_check_schema import RecentCheckSchema

# TODO update the JSON string below
json = "{}"
# create an instance of RecentCheckSchema from a JSON string
recent_check_schema_instance = RecentCheckSchema.from_json(json)
# print the JSON string representation of the object
print(RecentCheckSchema.to_json())

# convert the object into a dict
recent_check_schema_dict = recent_check_schema_instance.to_dict()
# create an instance of RecentCheckSchema from a dict
recent_check_schema_from_dict = RecentCheckSchema.from_dict(recent_check_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


