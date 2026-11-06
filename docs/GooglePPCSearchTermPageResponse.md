# GooglePPCSearchTermPageResponse

A paginated paid search-term response.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[GooglePPCSearchTermResponse]**](GooglePPCSearchTermResponse.md) |  | 
**total** | **int** |  | 
**offset** | **int** |  | 
**limit** | **int** |  | 

## Example

```python
from flowhunt.models.google_ppc_search_term_page_response import GooglePPCSearchTermPageResponse

# TODO update the JSON string below
json = "{}"
# create an instance of GooglePPCSearchTermPageResponse from a JSON string
google_ppc_search_term_page_response_instance = GooglePPCSearchTermPageResponse.from_json(json)
# print the JSON string representation of the object
print(GooglePPCSearchTermPageResponse.to_json())

# convert the object into a dict
google_ppc_search_term_page_response_dict = google_ppc_search_term_page_response_instance.to_dict()
# create an instance of GooglePPCSearchTermPageResponse from a dict
google_ppc_search_term_page_response_from_dict = GooglePPCSearchTermPageResponse.from_dict(google_ppc_search_term_page_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


