# AmICitedCitedPageChangesResponse

Content changes on one prompt's cited competitor pages in a window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ready** | **bool** |  | 
**watched_urls** | **int** |  | 
**changes** | [**List[AmICitedCitedPageChange]**](AmICitedCitedPageChange.md) |  | 

## Example

```python
from flowhunt.models.am_i_cited_cited_page_changes_response import AmICitedCitedPageChangesResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AmICitedCitedPageChangesResponse from a JSON string
am_i_cited_cited_page_changes_response_instance = AmICitedCitedPageChangesResponse.from_json(json)
# print the JSON string representation of the object
print(AmICitedCitedPageChangesResponse.to_json())

# convert the object into a dict
am_i_cited_cited_page_changes_response_dict = am_i_cited_cited_page_changes_response_instance.to_dict()
# create an instance of AmICitedCitedPageChangesResponse from a dict
am_i_cited_cited_page_changes_response_from_dict = AmICitedCitedPageChangesResponse.from_dict(am_i_cited_cited_page_changes_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


