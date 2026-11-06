# AmICitedSourcesStats

Aggregate summary stats for the sources metrics view.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**citations** | **int** |  | 
**domains** | **int** |  | 
**urls** | **int** |  | 
**your_pages** | **int** |  | 
**external** | **int** |  | 
**new_this_week** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_sources_stats import AmICitedSourcesStats

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedSourcesStats from a JSON string
am_i_cited_sources_stats_instance = AmICitedSourcesStats.from_json(json)
# print the JSON string representation of the object
print(AmICitedSourcesStats.to_json())

# convert the object into a dict
am_i_cited_sources_stats_dict = am_i_cited_sources_stats_instance.to_dict()
# create an instance of AmICitedSourcesStats from a dict
am_i_cited_sources_stats_from_dict = AmICitedSourcesStats.from_dict(am_i_cited_sources_stats_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


