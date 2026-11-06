# FreshnessDaySchema

One host's row for one calendar day.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**host** | **str** |  | 
**day** | **date** |  | 
**url_total** | **int** |  | 
**added_count** | **int** |  | [optional] 
**removed_count** | **int** |  | [optional] 
**unchanged_count** | **int** |  | [optional] 
**lastmod_changed_count** | **int** |  | [optional] 
**lastmod_coverage** | **float** |  | [optional] [default to 0.0]
**median_lastmod_age_days** | **float** |  | [optional] 
**stale_share_365d** | **float** |  | [optional] 
**status** | **str** |  | [optional] [default to 'ok']
**is_baseline** | **bool** |  | [optional] [default to False]
**truncated** | **bool** |  | [optional] [default to False]
**suspect_drop** | **bool** |  | [optional] [default to False]
**fetch_error** | **str** |  | [optional] 
**freshness_index** | **float** |  | [optional] 
**freshness_confidence** | **float** |  | [optional] [default to 0.0]

## Example

```python
from flowhunt.models.freshness_day_schema import FreshnessDaySchema

# TODO update the JSON string below
json = "{}"
# create an instance of FreshnessDaySchema from a JSON string
freshness_day_schema_instance = FreshnessDaySchema.from_json(json)
# print the JSON string representation of the object
print(FreshnessDaySchema.to_json())

# convert the object into a dict
freshness_day_schema_dict = freshness_day_schema_instance.to_dict()
# create an instance of FreshnessDaySchema from a dict
freshness_day_schema_from_dict = FreshnessDaySchema.from_dict(freshness_day_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


