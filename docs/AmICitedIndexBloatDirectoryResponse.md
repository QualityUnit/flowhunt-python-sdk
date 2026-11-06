# AmICitedIndexBloatDirectoryResponse

One section of the site, and how much of it is earning.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**directory** | **str** |  | 
**bloat_urls** | **int** |  | 
**total_urls** | **int** |  | 
**shown_urls** | **int** |  | [optional] [default to 0]
**clicked_urls** | **int** |  | [optional] [default to 0]

## Example

```python
from flowhunt.models.am_i_cited_index_bloat_directory_response import AmICitedIndexBloatDirectoryResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedIndexBloatDirectoryResponse from a JSON string
am_i_cited_index_bloat_directory_response_instance = AmICitedIndexBloatDirectoryResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedIndexBloatDirectoryResponse.to_json())

# convert the object into a dict
am_i_cited_index_bloat_directory_response_dict = am_i_cited_index_bloat_directory_response_instance.to_dict()
# create an instance of AmICitedIndexBloatDirectoryResponse from a dict
am_i_cited_index_bloat_directory_response_from_dict = AmICitedIndexBloatDirectoryResponse.from_dict(am_i_cited_index_bloat_directory_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


