# GooglePPCGraphLinkResponse

A keyword and one search term it matched.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**source** | **str** |  | 
**target** | **str** |  | 
**cost_micros** | **int** |  | 

## Example

```python
from flowhunt.models.google_ppc_graph_link_response import GooglePPCGraphLinkResponse

# TODO update the JSON string below
json = "{}"
# create an instance of GooglePPCGraphLinkResponse from a JSON string
google_ppc_graph_link_response_instance = GooglePPCGraphLinkResponse.from_json(json)
# print the JSON string representation of the object
print(GooglePPCGraphLinkResponse.to_json())

# convert the object into a dict
google_ppc_graph_link_response_dict = google_ppc_graph_link_response_instance.to_dict()
# create an instance of GooglePPCGraphLinkResponse from a dict
google_ppc_graph_link_response_from_dict = GooglePPCGraphLinkResponse.from_dict(google_ppc_graph_link_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


