# AmICitedShareOfSearchSeriesResponse

One platform/channel series ready for the stacked chart.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**points** | [**List[AmICitedShareOfSearchPointResponse]**](AmICitedShareOfSearchPointResponse.md) |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_share_of_search_series_response import AmICitedShareOfSearchSeriesResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedShareOfSearchSeriesResponse from a JSON string
am_i_cited_share_of_search_series_response_instance = AmICitedShareOfSearchSeriesResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedShareOfSearchSeriesResponse.to_json())

# convert the object into a dict
am_i_cited_share_of_search_series_response_dict = am_i_cited_share_of_search_series_response_instance.to_dict()
# create an instance of AmICitedShareOfSearchSeriesResponse from a dict
am_i_cited_share_of_search_series_response_from_dict = AmICitedShareOfSearchSeriesResponse.from_dict(am_i_cited_share_of_search_series_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


