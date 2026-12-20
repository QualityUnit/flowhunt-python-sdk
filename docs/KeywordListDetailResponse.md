# KeywordListDetailResponse

A saved list with its keywords.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**list_id** | **str** |  | 
**name** | **str** |  | 
**country** | **str** |  | 
**language** | **str** |  | 
**is_shared** | **bool** |  | 
**is_starred** | **bool** |  | 
**keyword_count** | **int** |  | 
**is_owner** | **bool** |  | 
**created_at** | **str** |  | 
**updated_at** | **str** |  | 
**rows** | [**List[KeywordResearchRow]**](KeywordResearchRow.md) |  | 

## Example

```python
from flowhunt.models.keyword_list_detail_response import KeywordListDetailResponse

# TODO update the JSON string below
json = "{}"
# create an instance of KeywordListDetailResponse from a JSON string
keyword_list_detail_response_instance = KeywordListDetailResponse.from_json(json)
# print the JSON string representation of the object
print(KeywordListDetailResponse.to_json())

# convert the object into a dict
keyword_list_detail_response_dict = keyword_list_detail_response_instance.to_dict()
# create an instance of KeywordListDetailResponse from a dict
keyword_list_detail_response_from_dict = KeywordListDetailResponse.from_dict(keyword_list_detail_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


