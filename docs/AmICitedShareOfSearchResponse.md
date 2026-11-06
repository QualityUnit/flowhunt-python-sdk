# AmICitedShareOfSearchResponse

Platform/channel traffic series and their report metadata.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date_range** | [**AmICitedShareOfSearchDateRangeResponse**](AmICitedShareOfSearchDateRangeResponse.md) |  | 
**comparison_date_range** | [**AmICitedShareOfSearchDateRangeResponse**](AmICitedShareOfSearchDateRangeResponse.md) |  | [optional] 
**platforms** | [**List[AmICitedShareOfSearchPlatformResponse]**](AmICitedShareOfSearchPlatformResponse.md) |  | [optional] 
**items** | [**List[AmICitedShareOfSearchSeriesResponse]**](AmICitedShareOfSearchSeriesResponse.md) |  | [optional] 
**comparison_items** | [**List[AmICitedShareOfSearchSeriesResponse]**](AmICitedShareOfSearchSeriesResponse.md) |  | [optional] 
**total** | **int** |  | 
**currencies** | **List[str]** |  | [optional] 
**mixed_currencies** | **bool** |  | [optional] [default to False]

## Example

```python
from flowhunt.models.am_i_cited_share_of_search_response import AmICitedShareOfSearchResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedShareOfSearchResponse from a JSON string
am_i_cited_share_of_search_response_instance = AmICitedShareOfSearchResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedShareOfSearchResponse.to_json())

# convert the object into a dict
am_i_cited_share_of_search_response_dict = am_i_cited_share_of_search_response_instance.to_dict()
# create an instance of AmICitedShareOfSearchResponse from a dict
am_i_cited_share_of_search_response_from_dict = AmICitedShareOfSearchResponse.from_dict(am_i_cited_share_of_search_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


