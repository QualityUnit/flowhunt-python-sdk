# AmICitedShareOfSearchPointResponse

One day's traffic for one platform and channel.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_date** | **date** |  | 
**platform** | **str** |  | 
**channel** | **str** |  | 
**impressions** | **int** |  | 
**clicks** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_share_of_search_point_response import AmICitedShareOfSearchPointResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedShareOfSearchPointResponse from a JSON string
am_i_cited_share_of_search_point_response_instance = AmICitedShareOfSearchPointResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedShareOfSearchPointResponse.to_json())

# convert the object into a dict
am_i_cited_share_of_search_point_response_dict = am_i_cited_share_of_search_point_response_instance.to_dict()
# create an instance of AmICitedShareOfSearchPointResponse from a dict
am_i_cited_share_of_search_point_response_from_dict = AmICitedShareOfSearchPointResponse.from_dict(am_i_cited_share_of_search_point_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


