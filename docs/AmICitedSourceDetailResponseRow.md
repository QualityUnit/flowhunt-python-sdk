# AmICitedSourceDetailResponseRow

One AI response that cited the host, for the drawer's AI Responses tab.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**prompt_id** | **str** |  | [optional] 
**prompt_content** | **str** |  | [optional] 
**provider** | **str** |  | 
**position** | **int** |  | [optional] 
**url** | **str** |  | [optional] 
**path** | **str** |  | 
**title** | **str** |  | [optional] 
**created_at** | **datetime** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_source_detail_response_row import AmICitedSourceDetailResponseRow

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedSourceDetailResponseRow from a JSON string
am_i_cited_source_detail_response_row_instance = AmICitedSourceDetailResponseRow.from_json(json)
# print the JSON string representation of the object
print(AmICitedSourceDetailResponseRow.to_json())

# convert the object into a dict
am_i_cited_source_detail_response_row_dict = am_i_cited_source_detail_response_row_instance.to_dict()
# create an instance of AmICitedSourceDetailResponseRow from a dict
am_i_cited_source_detail_response_row_from_dict = AmICitedSourceDetailResponseRow.from_dict(am_i_cited_source_detail_response_row_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


