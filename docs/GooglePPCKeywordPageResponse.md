# GooglePPCKeywordPageResponse

A paginated paid-keyword response.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[GooglePPCKeywordResponse]**](GooglePPCKeywordResponse.md) |  | 
**total** | **int** |  | 
**offset** | **int** |  | 
**limit** | **int** |  | 

## Example

```python
from flowhunt.models.google_ppc_keyword_page_response import GooglePPCKeywordPageResponse

# TODO update the JSON string below
json = "{}"
# create an instance of GooglePPCKeywordPageResponse from a JSON string
google_ppc_keyword_page_response_instance = GooglePPCKeywordPageResponse.from_json(json)
# print the JSON string representation of the object
print(GooglePPCKeywordPageResponse.to_json())

# convert the object into a dict
google_ppc_keyword_page_response_dict = google_ppc_keyword_page_response_instance.to_dict()
# create an instance of GooglePPCKeywordPageResponse from a dict
google_ppc_keyword_page_response_from_dict = GooglePPCKeywordPageResponse.from_dict(google_ppc_keyword_page_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


