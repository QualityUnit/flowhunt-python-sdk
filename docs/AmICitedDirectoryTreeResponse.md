# AmICitedDirectoryTreeResponse

One level of a domain's directory tree.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date_range** | [**AmICitedDirectoryDateRangeResponse**](AmICitedDirectoryDateRangeResponse.md) |  | 
**comparison_date_range** | [**AmICitedDirectoryDateRangeResponse**](AmICitedDirectoryDateRangeResponse.md) |  | [optional] 
**items** | [**List[AmICitedDirectoryNodeResponse]**](AmICitedDirectoryNodeResponse.md) |  | [optional] 
**total** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_directory_tree_response import AmICitedDirectoryTreeResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedDirectoryTreeResponse from a JSON string
am_i_cited_directory_tree_response_instance = AmICitedDirectoryTreeResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedDirectoryTreeResponse.to_json())

# convert the object into a dict
am_i_cited_directory_tree_response_dict = am_i_cited_directory_tree_response_instance.to_dict()
# create an instance of AmICitedDirectoryTreeResponse from a dict
am_i_cited_directory_tree_response_from_dict = AmICitedDirectoryTreeResponse.from_dict(am_i_cited_directory_tree_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


