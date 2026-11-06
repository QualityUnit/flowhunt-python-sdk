# FreshnessDirectorySchema

URL counts for one path prefix of one host.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**path** | **str** |  | 
**depth** | **int** |  | 
**url_count** | **int** |  | 
**added** | **int** |  | [optional] [default to 0]
**removed** | **int** |  | [optional] [default to 0]
**median_lastmod_age_days** | **float** |  | [optional] 
**freshness_index** | **float** |  | [optional] 
**dated_url_count** | **int** |  | [optional] [default to 0]
**fresh_url_count** | **int** |  | [optional] [default to 0]
**fresh_share** | **float** |  | [optional] 

## Example

```python
from flowhunt.models.freshness_directory_schema import FreshnessDirectorySchema

# TODO update the JSON string below
json = "{}"
# create an instance of FreshnessDirectorySchema from a JSON string
freshness_directory_schema_instance = FreshnessDirectorySchema.from_json(json)
# print the JSON string representation of the object
print(FreshnessDirectorySchema.to_json())

# convert the object into a dict
freshness_directory_schema_dict = freshness_directory_schema_instance.to_dict()
# create an instance of FreshnessDirectorySchema from a dict
freshness_directory_schema_from_dict = FreshnessDirectorySchema.from_dict(freshness_directory_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


