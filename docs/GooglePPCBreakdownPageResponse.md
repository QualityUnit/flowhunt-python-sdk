# GooglePPCBreakdownPageResponse

A paginated country or device rollup, shaped like the other paid pages.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[GooglePPCBreakdownRowResponse]**](GooglePPCBreakdownRowResponse.md) |  | 
**total** | **int** |  | 
**offset** | **int** |  | 
**limit** | **int** |  | 

## Example

```python
from flowhunt.models.google_ppc_breakdown_page_response import GooglePPCBreakdownPageResponse

# TODO update the JSON string below
json = "{}"
# create an instance of GooglePPCBreakdownPageResponse from a JSON string
google_ppc_breakdown_page_response_instance = GooglePPCBreakdownPageResponse.from_json(json)
# print the JSON string representation of the object
print(GooglePPCBreakdownPageResponse.to_json())

# convert the object into a dict
google_ppc_breakdown_page_response_dict = google_ppc_breakdown_page_response_instance.to_dict()
# create an instance of GooglePPCBreakdownPageResponse from a dict
google_ppc_breakdown_page_response_from_dict = GooglePPCBreakdownPageResponse.from_dict(google_ppc_breakdown_page_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


