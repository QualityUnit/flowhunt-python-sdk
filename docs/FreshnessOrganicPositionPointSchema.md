# FreshnessOrganicPositionPointSchema

One page as one organic platform ranked it: age against position.  Every point belongs to the tracked domain itself — GSC and Bing only ever report organic performance for the property they are connected to.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** |  | 
**age_days** | **int** |  | 
**band** | **str** |  | 
**position** | **float** |  | 
**provider** | **str** |  | 
**clicks** | **int** |  | 
**checked_days_ago** | **int** |  | [optional] [default to 0]

## Example

```python
from flowhunt.models.freshness_organic_position_point_schema import FreshnessOrganicPositionPointSchema

# TODO update the JSON string below
json = "{}"
# create an instance of FreshnessOrganicPositionPointSchema from a JSON string
freshness_organic_position_point_schema_instance = FreshnessOrganicPositionPointSchema.from_json(json)
# print the JSON string representation of the object
print(FreshnessOrganicPositionPointSchema.to_json())

# convert the object into a dict
freshness_organic_position_point_schema_dict = freshness_organic_position_point_schema_instance.to_dict()
# create an instance of FreshnessOrganicPositionPointSchema from a dict
freshness_organic_position_point_schema_from_dict = FreshnessOrganicPositionPointSchema.from_dict(freshness_organic_position_point_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


