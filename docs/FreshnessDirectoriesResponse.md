# FreshnessDirectoriesResponse

Per-host directory breakdowns for the comparison table.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**own_host** | **str** |  | 
**depth** | **int** |  | [optional] 
**path** | **str** |  | [optional] 
**hosts** | [**List[FreshnessHostDirectoriesSchema]**](FreshnessHostDirectoriesSchema.md) |  | 

## Example

```python
from flowhunt.models.freshness_directories_response import FreshnessDirectoriesResponse

# TODO update the JSON string below
json = "{}"
# create an instance of FreshnessDirectoriesResponse from a JSON string
freshness_directories_response_instance = FreshnessDirectoriesResponse.from_json(json)
# print the JSON string representation of the object
print(FreshnessDirectoriesResponse.to_json())

# convert the object into a dict
freshness_directories_response_dict = freshness_directories_response_instance.to_dict()
# create an instance of FreshnessDirectoriesResponse from a dict
freshness_directories_response_from_dict = FreshnessDirectoriesResponse.from_dict(freshness_directories_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


