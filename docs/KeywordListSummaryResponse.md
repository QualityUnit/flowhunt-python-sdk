# KeywordListSummaryResponse

A saved list with UTC timestamps.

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

## Example

```python
from flowhunt.models.keyword_list_summary_response import KeywordListSummaryResponse

# TODO update the JSON string below
json = "{}"
# create an instance of KeywordListSummaryResponse from a JSON string
keyword_list_summary_response_instance = KeywordListSummaryResponse.from_json(json)
# print the JSON string representation of the object
print(KeywordListSummaryResponse.to_json())

# convert the object into a dict
keyword_list_summary_response_dict = keyword_list_summary_response_instance.to_dict()
# create an instance of KeywordListSummaryResponse from a dict
keyword_list_summary_response_from_dict = KeywordListSummaryResponse.from_dict(keyword_list_summary_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


