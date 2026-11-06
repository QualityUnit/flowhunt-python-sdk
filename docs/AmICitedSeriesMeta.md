# AmICitedSeriesMeta

Provider identifier and display label for one chart series.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**provider** | **str** |  | 
**label** | **str** |  | 

## Example

```python
from flowhunt.models.am_i_cited_series_meta import AmICitedSeriesMeta

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedSeriesMeta from a JSON string
am_i_cited_series_meta_instance = AmICitedSeriesMeta.from_json(json)
# print the JSON string representation of the object
print(AmICitedSeriesMeta.to_json())

# convert the object into a dict
am_i_cited_series_meta_dict = am_i_cited_series_meta_instance.to_dict()
# create an instance of AmICitedSeriesMeta from a dict
am_i_cited_series_meta_from_dict = AmICitedSeriesMeta.from_dict(am_i_cited_series_meta_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


