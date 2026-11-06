# AmICitedSourceDetailResponse

Response payload for the Sources drill-down drawer (one host).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **str** |  | 
**domain_id** | **str** |  | 
**domain_name** | **str** |  | 
**host** | **str** |  | 
**is_you** | **bool** |  | 
**citations** | **int** |  | 
**urls** | **int** |  | 
**pages** | [**List[AmICitedSourceDetailPage]**](AmICitedSourceDetailPage.md) |  | 
**responses** | [**List[AmICitedSourceDetailResponseRow]**](AmICitedSourceDetailResponseRow.md) |  | 
**prompt_ids** | **List[str]** |  | [optional] [default to []]

## Example

```python
from flowhunt.models.am_i_cited_source_detail_response import AmICitedSourceDetailResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedSourceDetailResponse from a JSON string
am_i_cited_source_detail_response_instance = AmICitedSourceDetailResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedSourceDetailResponse.to_json())

# convert the object into a dict
am_i_cited_source_detail_response_dict = am_i_cited_source_detail_response_instance.to_dict()
# create an instance of AmICitedSourceDetailResponse from a dict
am_i_cited_source_detail_response_from_dict = AmICitedSourceDetailResponse.from_dict(am_i_cited_source_detail_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


