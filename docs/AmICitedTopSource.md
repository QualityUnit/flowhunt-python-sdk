# AmICitedTopSource

A top-cited source domain with its count and period-over-period delta.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain_name** | **str** |  | 
**count** | **int** |  | 
**is_you** | **bool** |  | 
**delta_pct** | **float** |  | [optional] 
**prev_count** | **int** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_top_source import AmICitedTopSource

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedTopSource from a JSON string
am_i_cited_top_source_instance = AmICitedTopSource.from_json(json)
# print the JSON string representation of the object
print(AmICitedTopSource.to_json())

# convert the object into a dict
am_i_cited_top_source_dict = am_i_cited_top_source_instance.to_dict()
# create an instance of AmICitedTopSource from a dict
am_i_cited_top_source_from_dict = AmICitedTopSource.from_dict(am_i_cited_top_source_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


