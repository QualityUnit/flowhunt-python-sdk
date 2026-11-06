# AmICitedSourceUrlsResponse

One page of the Sources URL table.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**urls** | [**List[AmICitedSourceUrlRow]**](AmICitedSourceUrlRow.md) |  | 
**total** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_source_urls_response import AmICitedSourceUrlsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedSourceUrlsResponse from a JSON string
am_i_cited_source_urls_response_instance = AmICitedSourceUrlsResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedSourceUrlsResponse.to_json())

# convert the object into a dict
am_i_cited_source_urls_response_dict = am_i_cited_source_urls_response_instance.to_dict()
# create an instance of AmICitedSourceUrlsResponse from a dict
am_i_cited_source_urls_response_from_dict = AmICitedSourceUrlsResponse.from_dict(am_i_cited_source_urls_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


