# AmICitedPromptsStats

Aggregate summary stats across all tracked prompts.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tracked** | **int** |  | 
**cited** | **int** |  | 
**missing** | **int** |  | 
**avg_rank** | **float** |  | [optional] 
**total_runs** | **int** |  | 
**engines** | **int** |  | 
**daily_tracked** | **int** |  | [optional] [default to 0]
**brand_mentions** | **int** |  | [optional] [default to 0]

## Example

```python
from flowhunt.models.am_i_cited_prompts_stats import AmICitedPromptsStats

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedPromptsStats from a JSON string
am_i_cited_prompts_stats_instance = AmICitedPromptsStats.from_json(json)
# print the JSON string representation of the object
print(AmICitedPromptsStats.to_json())

# convert the object into a dict
am_i_cited_prompts_stats_dict = am_i_cited_prompts_stats_instance.to_dict()
# create an instance of AmICitedPromptsStats from a dict
am_i_cited_prompts_stats_from_dict = AmICitedPromptsStats.from_dict(am_i_cited_prompts_stats_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


