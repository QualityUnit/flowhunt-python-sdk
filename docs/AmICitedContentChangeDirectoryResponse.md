# AmICitedContentChangeDirectoryResponse

One section of the site, and how its content work performed.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**directory** | **str** |  | 
**changes** | **int** |  | 
**hits** | **int** |  | 
**clicks** | **int** |  | 
**impressions** | **int** |  | 
**position** | **float** |  | [optional] 

## Example

```python
from flowhunt.models.am_i_cited_content_change_directory_response import AmICitedContentChangeDirectoryResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedContentChangeDirectoryResponse from a JSON string
am_i_cited_content_change_directory_response_instance = AmICitedContentChangeDirectoryResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedContentChangeDirectoryResponse.to_json())

# convert the object into a dict
am_i_cited_content_change_directory_response_dict = am_i_cited_content_change_directory_response_instance.to_dict()
# create an instance of AmICitedContentChangeDirectoryResponse from a dict
am_i_cited_content_change_directory_response_from_dict = AmICitedContentChangeDirectoryResponse.from_dict(am_i_cited_content_change_directory_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


