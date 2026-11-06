# AmICitedSourceDetailPage

One cited page on a host, for the source-detail drawer's Top Pages tab.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** |  | 
**path** | **str** |  | 
**title** | **str** |  | [optional] 
**citations** | **int** |  | 
**engines** | **List[str]** |  | 
**prompt_ids** | **List[str]** |  | [optional] [default to []]
**last** | **datetime** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_source_detail_page import AmICitedSourceDetailPage

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedSourceDetailPage from a JSON string
am_i_cited_source_detail_page_instance = AmICitedSourceDetailPage.from_json(json)
# print the JSON string representation of the object
print(AmICitedSourceDetailPage.to_json())

# convert the object into a dict
am_i_cited_source_detail_page_dict = am_i_cited_source_detail_page_instance.to_dict()
# create an instance of AmICitedSourceDetailPage from a dict
am_i_cited_source_detail_page_from_dict = AmICitedSourceDetailPage.from_dict(am_i_cited_source_detail_page_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


