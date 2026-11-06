# GooglePPCKeywordGraphResponse

Keywords and their search terms as a force-directed graph.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**nodes** | [**List[GooglePPCGraphNodeResponse]**](GooglePPCGraphNodeResponse.md) |  | 
**links** | [**List[GooglePPCGraphLinkResponse]**](GooglePPCGraphLinkResponse.md) |  | 
**truncated** | **bool** |  | 

## Example

```python
from flowhunt.models.google_ppc_keyword_graph_response import GooglePPCKeywordGraphResponse

# TODO update the JSON string below
json = "{}"
# create an instance of GooglePPCKeywordGraphResponse from a JSON string
google_ppc_keyword_graph_response_instance = GooglePPCKeywordGraphResponse.from_json(json)
# print the JSON string representation of the object
print(GooglePPCKeywordGraphResponse.to_json())

# convert the object into a dict
google_ppc_keyword_graph_response_dict = google_ppc_keyword_graph_response_instance.to_dict()
# create an instance of GooglePPCKeywordGraphResponse from a dict
google_ppc_keyword_graph_response_from_dict = GooglePPCKeywordGraphResponse.from_dict(google_ppc_keyword_graph_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


