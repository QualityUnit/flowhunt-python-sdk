# FreshnessPositionPointSchema

One cited URL as one engine placed it: page age against citation rank.  One dot per (URL, engine), because the same page is routinely cited first by one engine and tenth by another.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** |  | 
**host** | **str** |  | 
**age_days** | **int** |  | 
**band** | **str** |  | 
**position** | **int** |  | 
**citations** | **int** |  | 
**provider** | **str** |  | 
**is_own_domain** | **bool** |  | 
**checked_days_ago** | **int** |  | [optional] [default to 0]

## Example

```python
from flowhunt.models.freshness_position_point_schema import FreshnessPositionPointSchema

# TODO update the JSON string below
json = "{}"
# create an instance of FreshnessPositionPointSchema from a JSON string
freshness_position_point_schema_instance = FreshnessPositionPointSchema.from_json(json)
# print the JSON string representation of the object
print(FreshnessPositionPointSchema.to_json())

# convert the object into a dict
freshness_position_point_schema_dict = freshness_position_point_schema_instance.to_dict()
# create an instance of FreshnessPositionPointSchema from a dict
freshness_position_point_schema_from_dict = FreshnessPositionPointSchema.from_dict(freshness_position_point_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


