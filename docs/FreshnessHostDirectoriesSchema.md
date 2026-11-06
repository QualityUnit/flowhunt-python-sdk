# FreshnessHostDirectoriesSchema

One host's directory breakdown at the requested depth.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**host** | **str** |  | 
**is_own_domain** | **bool** |  | 
**directories** | [**List[FreshnessDirectorySchema]**](FreshnessDirectorySchema.md) |  | 

## Example

```python
from flowhunt.models.freshness_host_directories_schema import FreshnessHostDirectoriesSchema

# TODO update the JSON string below
json = "{}"
# create an instance of FreshnessHostDirectoriesSchema from a JSON string
freshness_host_directories_schema_instance = FreshnessHostDirectoriesSchema.from_json(json)
# print the JSON string representation of the object
print(FreshnessHostDirectoriesSchema.to_json())

# convert the object into a dict
freshness_host_directories_schema_dict = freshness_host_directories_schema_instance.to_dict()
# create an instance of FreshnessHostDirectoriesSchema from a dict
freshness_host_directories_schema_from_dict = FreshnessHostDirectoriesSchema.from_dict(freshness_host_directories_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


