# AmICitedSourceProviderSeries

Per-provider citation series over the shared date axis.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**provider** | **str** |  | 
**label** | **str** |  | 
**data** | **List[int]** |  | 

## Example

```python
from flowhunt.models.am_i_cited_source_provider_series import AmICitedSourceProviderSeries

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedSourceProviderSeries from a JSON string
am_i_cited_source_provider_series_instance = AmICitedSourceProviderSeries.from_json(json)
# print the JSON string representation of the object
print(AmICitedSourceProviderSeries.to_json())

# convert the object into a dict
am_i_cited_source_provider_series_dict = am_i_cited_source_provider_series_instance.to_dict()
# create an instance of AmICitedSourceProviderSeries from a dict
am_i_cited_source_provider_series_from_dict = AmICitedSourceProviderSeries.from_dict(am_i_cited_source_provider_series_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


