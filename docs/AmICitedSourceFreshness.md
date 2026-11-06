# AmICitedSourceFreshness

How recently a cited page says it was last modified (#7206).  ``signal`` records *which* claim this came from — ``json_ld``, ``meta``, ``time_element``, ``microdata``, ``sitemap``, ``published`` or ``http_header``, in that order of trustworthiness — because they are not equally reliable and the UI badges the weak ones.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**modified_at** | **str** |  | [optional] 
**signal** | **str** |  | [optional] 
**age_days** | **int** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_source_freshness import AmICitedSourceFreshness

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedSourceFreshness from a JSON string
am_i_cited_source_freshness_instance = AmICitedSourceFreshness.from_json(json)
# print the JSON string representation of the object
print(AmICitedSourceFreshness.to_json())

# convert the object into a dict
am_i_cited_source_freshness_dict = am_i_cited_source_freshness_instance.to_dict()
# create an instance of AmICitedSourceFreshness from a dict
am_i_cited_source_freshness_from_dict = AmICitedSourceFreshness.from_dict(am_i_cited_source_freshness_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


