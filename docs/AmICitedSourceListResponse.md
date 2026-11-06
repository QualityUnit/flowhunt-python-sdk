# AmICitedSourceListResponse

Response payload for a paginated list of AmICited sources.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**sources** | [**List[AmICitedSourceResponse]**](AmICitedSourceResponse.md) |  | 
**total** | **int** |  | 

## Example

```python
from flowhunt.models.am_i_cited_source_list_response import AmICitedSourceListResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedSourceListResponse from a JSON string
am_i_cited_source_list_response_instance = AmICitedSourceListResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedSourceListResponse.to_json())

# convert the object into a dict
am_i_cited_source_list_response_dict = am_i_cited_source_list_response_instance.to_dict()
# create an instance of AmICitedSourceListResponse from a dict
am_i_cited_source_list_response_from_dict = AmICitedSourceListResponse.from_dict(am_i_cited_source_list_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


