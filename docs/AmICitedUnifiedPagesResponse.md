# AmICitedUnifiedPagesResponse

One paginated page-grain report with explicit currency metadata.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date_range** | [**AmICitedUnifiedPagesDateRangeResponse**](AmICitedUnifiedPagesDateRangeResponse.md) |  | 
**comparison_date_range** | [**AmICitedUnifiedPagesDateRangeResponse**](AmICitedUnifiedPagesDateRangeResponse.md) |  | [optional] 
**platforms** | [**List[AmICitedUnifiedPagesPlatformResponse]**](AmICitedUnifiedPagesPlatformResponse.md) |  | [optional] 
**items** | [**List[AmICitedUnifiedPageResponse]**](AmICitedUnifiedPageResponse.md) |  | [optional] 
**comparison_items** | [**List[AmICitedUnifiedPageResponse]**](AmICitedUnifiedPageResponse.md) |  | [optional] 
**total** | **int** |  | 
**currencies** | **List[str]** |  | [optional] 
**mixed_currencies** | **bool** |  | [optional] [default to False]

## Example

```python
from flowhunt.models.am_i_cited_unified_pages_response import AmICitedUnifiedPagesResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedUnifiedPagesResponse from a JSON string
am_i_cited_unified_pages_response_instance = AmICitedUnifiedPagesResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedUnifiedPagesResponse.to_json())

# convert the object into a dict
am_i_cited_unified_pages_response_dict = am_i_cited_unified_pages_response_instance.to_dict()
# create an instance of AmICitedUnifiedPagesResponse from a dict
am_i_cited_unified_pages_response_from_dict = AmICitedUnifiedPagesResponse.from_dict(am_i_cited_unified_pages_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


