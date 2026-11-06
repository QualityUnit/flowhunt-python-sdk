# AmICitedIndexBloatFunnelResponse

The report in four numbers, over the whole candidate set.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**urls_ever_shown** | **int** |  | 
**urls_shown_in_window** | **int** |  | 
**urls_clicked_in_window** | **int** |  | 
**urls_above_click_floor** | **int** |  | 
**bloat_urls** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_index_bloat_funnel_response import AmICitedIndexBloatFunnelResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedIndexBloatFunnelResponse from a JSON string
am_i_cited_index_bloat_funnel_response_instance = AmICitedIndexBloatFunnelResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedIndexBloatFunnelResponse.to_json())

# convert the object into a dict
am_i_cited_index_bloat_funnel_response_dict = am_i_cited_index_bloat_funnel_response_instance.to_dict()
# create an instance of AmICitedIndexBloatFunnelResponse from a dict
am_i_cited_index_bloat_funnel_response_from_dict = AmICitedIndexBloatFunnelResponse.from_dict(am_i_cited_index_bloat_funnel_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


