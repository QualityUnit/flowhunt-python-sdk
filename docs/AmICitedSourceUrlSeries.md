# AmICitedSourceUrlSeries

Per-URL citation series over the shared date axis (the most cited pages).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** |  | 
**label** | **str** |  | 
**is_you** | **bool** |  | 
**data** | **List[int]** |  | 

## Example

```python
from flowhunt.models.am_i_cited_source_url_series import AmICitedSourceUrlSeries

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedSourceUrlSeries from a JSON string
am_i_cited_source_url_series_instance = AmICitedSourceUrlSeries.from_json(json)
# print the JSON string representation of the object
print(AmICitedSourceUrlSeries.to_json())

# convert the object into a dict
am_i_cited_source_url_series_dict = am_i_cited_source_url_series_instance.to_dict()
# create an instance of AmICitedSourceUrlSeries from a dict
am_i_cited_source_url_series_from_dict = AmICitedSourceUrlSeries.from_dict(am_i_cited_source_url_series_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


