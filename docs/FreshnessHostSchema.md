# FreshnessHostSchema

One host's standing in the leaderboard.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**host** | **str** |  | 
**is_own_domain** | **bool** |  | 
**url_total** | **int** |  | 
**delta_7d** | **int** |  | [optional] 
**delta_30d** | **int** |  | [optional] 
**added_per_day** | **float** |  | [optional] 
**removed_per_day** | **float** |  | [optional] 
**freshness_index** | **float** |  | [optional] 
**freshness_subscores** | **Dict[str, float]** |  | [optional] 
**freshness_confidence** | **float** |  | [optional] [default to 0.0]
**index_version** | **int** |  | [optional] [default to 1]
**lastmod_coverage** | **float** |  | [optional] [default to 0.0]
**lastmod_buckets** | **Dict[str, int]** |  | [optional] 
**sparkline** | **List[int]** |  | [optional] [default to []]
**last_run_day** | **date** |  | [optional] 
**data_age_days** | **int** |  | [optional] [default to 0]
**status** | **str** |  | [optional] [default to 'pending']
**has_data** | **bool** |  | [optional] [default to False]
**suspect_drop** | **bool** |  | [optional] [default to False]
**is_baseline** | **bool** |  | [optional] [default to False]
**truncated** | **bool** |  | [optional] [default to False]
**sitemaps_failed** | **int** |  | [optional] [default to 0]
**fetch_error** | **str** |  | [optional] 
**next_recheck_at** | **datetime** |  | [optional] 
**can_recheck** | **bool** |  | [optional] [default to True]

## Example

```python
from flowhunt.models.freshness_host_schema import FreshnessHostSchema

# TODO update the JSON string below
json = "{}"
# create an instance of FreshnessHostSchema from a JSON string
freshness_host_schema_instance = FreshnessHostSchema.from_json(json)
# print the JSON string representation of the object
print(FreshnessHostSchema.to_json())

# convert the object into a dict
freshness_host_schema_dict = freshness_host_schema_instance.to_dict()
# create an instance of FreshnessHostSchema from a dict
freshness_host_schema_from_dict = FreshnessHostSchema.from_dict(freshness_host_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


